# Research: sources/llvm-project/lldb/test/API/api/multiple-debuggers/Makefile

## Purpose
Build recipe for the `multiple-debuggers` LLDB API test fixture, declaring the small inferior sources and per-test build flags consumed by `Makefile.rules`.

## Important APIs/Data Structures
- Build variables/statements: MAKE_DSYM := NO, ENABLE_THREADS := YES, CXX_SOURCES := multi-process-driver.cpp testprog.cpp, include Makefile.rules.
- `Makefile.rules` supplies the shared LLDB test build logic.

## Control Flow
The makefile declares source files or flags, then delegates compilation/linking to the shared LLDB test make rules.

## Dependencies
- Depends on `Makefile.rules`, the declared local inferior sources, and compiler/linker settings passed by the API test harness.

## Integration Points
- Used by the adjacent Python API test when `self.build()` or the test harness builds an inferior.
- Integrates with top-level `lldb/test/API/CMakeLists.txt` through dotest/lit build settings.

## Risks
- Source variable mismatches cause the inferior not to build.
- Architecture or platform-specific flags may be unsupported on some test hosts.

## Test and Build Signals
- Run the adjacent `Test*.py` through `dotest.py`/`check-lldb-api`; a failure here appears as a fixture build error.
- A direct `make -f Makefile` in the test directory is meaningful only with the LLDB test environment configured.
