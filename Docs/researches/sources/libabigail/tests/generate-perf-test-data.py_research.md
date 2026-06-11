# Research: sources/libabigail/tests/generate-perf-test-data.py

Source group: `group-004746-bc70807ee8e2`
Grouped report: `Docs/researches/groups/group-004746-bc70807ee8e2_research.md`

## `sources/libabigail/tests/generate-perf-test-data.py`
Python 3 generator for synthetic ABIXML used by a quadratic-regression performance test. Important configuration is `OUT_DIR`, `V0_COUNT = 10`, `V1_COUNT = 20000`, and `write_abi()`, which emits only an `abi-corpus` and `elf-function-symbols` list of unreferenced global function symbols. Integration role is producing large diff inputs that stress hash-based set difference and alias lookup paths; risks are filesystem assumptions about the output directory and intentionally large test size impacting CI runtime if counts are increased.
