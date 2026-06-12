# Research: sources/llvm-project/compiler-rt/lib/dfsan/scripts/check_custom_wrappers.sh

## Purpose
This shell script checks consistency between DFSan ABI-list entries marked `custom`, the implemented `__dfsw_` wrappers in `dfsan_custom.cpp`, and the custom-wrapper tests in `compiler-rt/test/dfsan/custom.cpp`.

## Important APIs/Data Structures
The script operates on four derived temporary files: expected custom wrapper names from `done_abilist.txt`, implemented wrapper names from `dfsan_custom.cpp`, tested wrapper names from `custom.cpp`, and a diff/error log. It ignores DFSan label/origin helpers and `__sanitizer_cov_trace*` wrappers because those are handled elsewhere.

## Control Flow
It creates temporary files, installs an `EXIT` trap to remove them, then performs two comparisons. First, ABI-list `fun:...=custom` names are normalized and compared against implemented `__dfsw_...` functions. Second, implemented wrapper names are compared against `test_...();` declarations in the DFSan custom test. Any diff text is appended to an error log; if the log is nonempty, the script prints it and exits 1.

## Dependencies
The script depends on POSIX shell utilities `grep`, `sed`, `sort`, `uniq`, `diff`, `mktemp`, and `rm`. It assumes the relative layout from `lib/dfsan/scripts` to `dfsan_custom.cpp`, `done_abilist.txt`, and the DFSan test directory.

## Integration Points
It is a maintenance guard for the DFSan custom-wrapper contract. ABI-list entries drive compiler behavior, `dfsan_custom.cpp` supplies runtime implementations, and `custom.cpp` should exercise each implemented wrapper.

## Risks
The name extraction uses regular expressions over C++ source, so unusual formatting, macros, overload-like helper names, or multiline declarations can cause false positives or false negatives. The test scan only sees simple `test_...();` call lines, so renamed or parameterized tests may need script updates.

## Test/Build Signals
A clean run produces no output and exits 0. Any missing wrapper, extra wrapper, or missing test appears as a unified diff and exits 1, making it suitable for lit/buildbot validation around DFSan wrapper changes.
