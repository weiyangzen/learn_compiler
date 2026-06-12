# Research: sources/gcc/libstdc++-v3/testsuite/27_io/basic_ostream/requirements/explicit_instantiation.cc

## Purpose
This test exercises type and inheritance requirements in libstdc++ and anchors the intent with the file-local note `27.6.2.1 basic_ostream`.

## Important APIs/Data Structures
Key APIs touched: `__gnu_test::pod_char`. Local data structures/types: `basic_ostream`, `basic_ostream`.

## Control Flow
The file is primarily declarative and relies on successful instantiation or inheritance checks as the signal.

## Dependencies
Direct headers: `<ostream>`, `<testsuite_hooks.h>`, `<testsuite_character.h>`. DejaGnu directives shape how the test is built or run: `dg-do compile `. The libstdc++ testsuite harness contributes `VERIFY` via `testsuite_hooks.h`. `testsuite_character.h` supplies non-standard character types used for instantiation coverage.

## Integration Points
Within the `27_io` testsuite, this file adds coverage for `type and inheritance requirements`. It links the public stream facade to lower-level buffer pointers, locale state, or error bits that are observable through the API under test.

## Risks
The test targets a narrow contract slice, so nearby behaviors not asserted here can still regress unnoticed.

## Test/Build Signals
This is a compile-only test.
