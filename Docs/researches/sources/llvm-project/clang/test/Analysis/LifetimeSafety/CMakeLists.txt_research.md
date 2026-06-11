# Research: sources/llvm-project/clang/test/Analysis/LifetimeSafety/CMakeLists.txt

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/LifetimeSafety/CMakeLists.txt`
Build logic for lifetime-analysis benchmarking. It requires `Python3`, builds a per-build-tree venv, installs `requirements.txt`, and adds `benchmark_lifetime_safety_analysis` that runs `benchmark.py` against `${LLVM_BINARY_DIR}/bin/clang`; Windows/non-Windows python path handling is the key configuration. Integration role is opt-in benchmark orchestration, not normal test execution.
