# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/names.cc

## Purpose
This compile-only macro-poisoning test verifies that libstdc++ headers do not use a large set of ordinary identifiers that should remain available to user code.

## Important APIs/Data Structures
The main data structure is the poison-macro list covering single-letter names, common template parameter names, and known newlib/mingw clashes. The actual exercised API is the subsequent inclusion of the library header set under those macros.

## Control Flow
The preprocessor defines many macros that make accidental identifier use fail immediately, then the compiler parses the affected headers. Passing means the implementation avoided those names in exposed header code paths.

## Dependencies
Dependencies are the macro list, the included libstdc++ headers, and the dg compile harness with PCH disabled.

## Integration Points
It enforces namespace and identifier hygiene across the public library surface, especially where implementation internals might otherwise capture common user identifiers.

## Risks
This is necessarily incomplete because it only poisons a curated list of names. It can also be sensitive to language version and optional modes such as parallel mode, which is why the file contains many conditional exclusions.

## Test/Build Signals
Compile-only success under the poisoned macro environment is the signal.
