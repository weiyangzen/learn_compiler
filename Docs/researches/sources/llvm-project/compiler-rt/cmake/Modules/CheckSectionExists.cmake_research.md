# Research: sources/llvm-project/compiler-rt/cmake/Modules/CheckSectionExists.cmake

## Purpose
This module checks whether compiling a small C source produces an object file containing a requested section. It is used for feature detection that depends on emitted object sections rather than simple compiler success.

## Important APIs/data structures
- Function: `check_section_exists(section output [SOURCE ...] [FLAGS ...])`.
- Uses scratch directory `cmTC_<random>.dir`, generated `CheckSectionExists.c`, CMake's `CMAKE_C_COMPILE_OBJECT`, and `${CMAKE_OBJDUMP} -h`.
- Adds optional flags and global compiler-rt mitigation flags such as `-fno-lto` and no-profile flags when available.

## Control flow
- Parses optional source/flags and writes a default `main` if no source is provided.
- Builds a manual compile command from CMake's C compile template, adding target/sysroot/profile/LTO-related flags.
- Runs the compile command and fails configure with the compiler error if compilation fails.
- Runs objdump on the produced object, searches for the requested section string, sets the output boolean, and removes the scratch directory.

## Dependencies
- Depends on the C compiler, CMake compile-rule placeholders, `CMAKE_OBJDUMP`, and helper `append_list_if` from compiler-rt utilities.
- Depends on compiler-rt configuration variables for LTO/PGO flag suppression.

## Integration points
- Used by compiler-rt configure checks that need to know if a compiler/object format emits a section.
- Keeps the result in caller scope for later conditional flags or source choices.

## Risks
- Manual compile-command construction shares the same quoting/path fragility as other compiler-rt compile-only helpers.
- Section detection is substring-based over objdump output and can produce false positives for unusual names.
- A compile failure is fatal rather than returning false, so callers must pass compilable sources/flags.

## Test/build signals
- Configure signal: output variable is true only when objdump lists the requested section.
- Failure signal: compiler errors are surfaced as fatal CMake messages.
