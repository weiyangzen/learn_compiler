# Research: sources/llvm-project/clang/utils/perf-training/CMakeLists.txt

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/perf-training/CMakeLists.txt`
Top-level CMake orchestration for Clang perf/PGO/CSSPGO/BOLT/order-file training. Important configuration includes `CLANG_PGO_TRAINING_DATA*`, `CLANG_PGO_TRAINING_USE_LLVM_BUILD`, and a matrix of custom targets (`generate-profraw`, `generate-profdata`, `generate-sprofdata`, `generate-dtrace-logs`, `generate-order-file`, `generate-bolt-fdata`) that all route through `perf-helper.py`; integration role is build-system automation around training data generation. Risks/study notes: many code paths are platform/tool-dependent, there is a visible `EXLUDE_FROM_ALL` typo in `llvm_ExternalProject_Add`, and several branches assume external tools like `llvm-profdata`, `llvm-profgen`, `dtrace`, or BOLT are present.
