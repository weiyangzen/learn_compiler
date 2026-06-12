# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/gcc_personality_test.c

## Purpose
This C source is one half of a disabled test for GCC-style exception personality cleanup behavior. It defines `foo` and `bar`, each with local variables using GCC's `cleanup` attribute, and relies on the C++ helper file to throw an exception through those frames.

## Important APIs/Data Structures
- Extern hooks: `foo_clean`, `bar_clean`, `register_foo_local`, `register_bar_local`, `done_foo`, and `done_bar`.
- `foo` and `bar` create stack locals annotated with `__attribute__((cleanup(...)))`.
- `bar` calls `done_bar`, which is implemented by the helper and throws.

## Control Flow
`foo` registers its local, calls `bar`, and would call `done_foo` if no exception occurred. `bar` registers its own local and calls `done_bar`, which throws in the C++ helper. During unwinding, the cleanup attributes should call `bar_clean` and `foo_clean`.

## Dependencies
Includes are `<stdlib.h>`, `<stdio.h>`. This file must be linked with `gcc_personality_test_helper.cxx` to provide `main`, the cleanup validators, and the throwing function.

## Integration Points
The test targets runtime personality/unwind integration rather than arithmetic builtins. It uses `%clangxx_builtins` in the RUN line because the combined test requires C++ exception handling.

## Risks
The source is marked `UNSUPPORTED: true` with a FIXME saying lit cannot currently build it properly, so it is documentation of intended coverage more than active CI coverage. Mixing C cleanup attributes with C++ exceptions is ABI-sensitive.

## Test/Build Signals
- Lit command(s): `%clangxx_builtins %s %librt -o %t && %run %t`.
- Unsupported marker(s): `true`.
