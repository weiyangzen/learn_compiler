# Research: sources/gcc/libstdc++-v3/testsuite/ext/stdio_filebuf/requirements/explicit_instantiation.cc

## Purpose
- This test exercises `__gnu_cxx::stdio_filebuf<char>` against a C `FILE*` handle or low-level descriptor, focusing on ownership, mode synchronization, and regression behavior for the specific bug number encoded in the filename.

## Important APIs/Data Structures
- `__gnu_cxx::stdio_filebuf`

## Control Flow
- The file is compile- or link-oriented and relies on declarations/instantiations in namespace scope rather than a runtime driver.
- The test usually acquires a `FILE*` or associated buffer, wraps it in the GNU streambuf adaptor, performs stream operations, and then verifies cursor positions, extracted characters, or error/ownership state.

## Dependencies
- Direct headers: `ext/stdio_filebuf.h`, `<testsuite_hooks.h>`, `<testsuite_character.h>`
- Harness directives: `// { dg-do compile }`
- Depends on libstdc++ testsuite assertion macros from `testsuite_hooks.h`.

## Integration Points
- Exercises the GNU streambuf adaptors at the boundary between C stdio handles and C++ iostream buffering.

## Risks
- Behavior depends on subtle interactions between buffering layers, file position tracking, and ownership of the wrapped `FILE*`, so platform-specific stdio differences can surface regressions.

## Test/Build Signals
- Primary mode: `// { dg-do compile }`
