# Research: sources/llvm-project/libc/test/src/unistd/testdata/CMakeLists.txt

## Purpose
Generates small fixture files used by unistd tests that need existing files in the `testdata` directory.

## Important APIs/Data Structures
CMake `file(GENERATE ...)` produces `lseek.test`, `chdir.test`, and `fchdir.test` with simple contents for runtime fixture use.

## Control Flow
Configuration is declarative: CMake emits three fixture files at generate time. There is no runtime branch logic in this file.

## Dependencies
Depends only on CMake generation semantics and the relative `testdata` output directory expected by sibling unistd tests.

## Integration Points
Integrated by tests that reference `testdata/<name>` at runtime; the file is part of the test fixture generation boundary rather than a compiled target.

## Risks
Fixture names are shared by tests that assume generated files exist under `testdata`; changing them can break runtime path assumptions.

## Test/Build Signals
Build signal is successful CMake generation of the three fixture files. Runtime signal comes from dependent unistd tests finding those files.
