# Research: sources/llvm-project/lldb/test/API/lang/c/shared_lib_stripped_symbols/Makefile

## Purpose
This make fragment describes how to build the fixture for LLDB C language API coverage for shared_lib_stripped_symbols. It supplies compiler, source, library, or rule metadata to LLDB API test build infrastructure. The file has `7` lines and is classified here as a Make build fragment.

## Important APIs and Data Structures
- Make variables/rules: `DYLIB_NAME` = `foo`; `DYLIB_C_SOURCES` = `foo.c`; `C_SOURCES` = `main.c`; `SPLIT_DEBUG_SYMBOLS` = `YES`.
- Included make fragments: `Makefile.rules`.
- Named source/build artifacts: `foo.c`, `main.c`.
- Comments/directives: none found in this file.

## Control Flow
Make evaluation reads variable assignments and conditional directives first, then delegates common compilation and linking behavior to included LLDB make rules. Custom targets or sibling `.mk` includes shape whether the test produces an executable, shared library, stripped artifact, or special compiler-flag variant.

## Dependencies
Depends on LLDB API test make infrastructure, compiler/linker variables provided by the test harness, and every sibling source or helper make fragment named by the assignments.

## Integration Points
Integrated when a Python test in `sources/llvm-project/lldb/test/API/lang/c/shared_lib_stripped_symbols` calls `self.build()` or otherwise requests fixture construction. The resulting artifact names and flags are what later LLDB commands inspect.

## Risks
Risks include unsupported compiler flags, target-specific shared-library behavior, stale source lists, incorrect rule ordering, and make variables that silently change the produced debug information.

## Test and Build Signals
Build signals are source/object variables, CFLAGS/CXXFLAGS/LDFLAGS, dylib or executable target names, custom targets, and the final include/delegation to LLDB `Makefile.rules`.
