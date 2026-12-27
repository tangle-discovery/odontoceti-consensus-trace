# odontoceti-safety-strict: construction notes

Classification: **known reference reproduced** (value 0, no improvement claimed).

## Construction (construction.json)
- Submission format: program `odontoceti-safety-strict`, field `partial-synchrony-bft`,
  instance `odontoceti-safety`, value 0, claims "known", artifact inline with exactly the seven keys the
  checker reads.
- n = 6, f = 1, leaders_per_round = 1, Byzantine validator 5 equivocating in round 1 (twins `b1_0`, `b1_1`),
  plus a round-2 block `b2`. Honest validators 0..4 each create rounds 1..3; validators 0-2 reference
  `b1_0`, validators 3-4 reference `b1_1` first; everyone later receives both twins. All five honest
  validators run `decide`.
- Local run of the frozen checker (sha256 c8656be4...) through the frozen verifier (82c8de24...):
  `evaluate -> 0`, exit 0, record `outputs: [h1_1]` for every honest validator, `conflicts: []`, 75 steps.

## Why no value-1 construction was found
- Random equivocating scheduler (twins, delayed creation, partial delivery, random decide points,
  f = 1 and f = 2, leaders_per_round in {1, 2, 4f+1}, 3-7 rounds): ~24,000 executions, 0 conflicts,
  0 refusals.
- Counting argument under the checker's rules: every direct commit needs 4f+1 supporters, i.e. at least
  3f+1 honest round r+1 blocks; every skip needs at least 3f+1 honest blamers; supporters and blamers
  are disjoint, and 2(3f+1) > 5f, so no two validators can decide one slot commit/skip. A committed
  anchor's causal history always holds at least 4f honest round r+1 blocks (each honest block references
  its author's previous block), so any directly committed leader block has at least 2f+1 supporters in
  that history, and both validators compute the thick link over the same history. The status of a
  decided slot is therefore identical across honest validators; the statement holds at every instance
  this checker can reach, to the best of our search. This is an argument plus sampling, not a proof.
