# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/replace_copy_if/check_type.cc

## Purpose
Compile-only type-contract check for `replace_copy_if`. The file uses custom iterator wrappers and user-defined types to prove the algorithm accepts the intended predicate/value conversions and returns the expected iterator wrapper type.

## Important APIs/Data Structures
The file-specific wrapper types (`X`, `Y`, `Z`, `pred_obj`, or similar) are the important data structures because they encode exactly which conversions and assignments the algorithm is allowed to use. `input_iterator_wrapper`, `forward_iterator_wrapper`, and `output_iterator_wrapper` make the signature check sensitive to iterator category and returned wrapper type, not just raw pointers.

## Control Flow
There is effectively no runtime path. One or two tiny functions instantiate the algorithm call with wrapper iterators and custom types, and compilation succeeds only if overload resolution, conversions, and return types match the intended contract.

## Dependencies
Direct includes are <algorithm>, <testsuite_iterators.h>. The source also depends on the GCC testsuite harness named by those headers, such as `testsuite_hooks.h` for `VERIFY`, `testsuite_iterators.h` for iterator wrappers, `testsuite_api.h`/`testsuite_character.h` for explicit-instantiation types, or `testsuite_rvalref.h` for move-focused fixtures.

## Integration Points
The file integrates through the standard GCC testsuite harness and its dg directives (`dg-do compile`). Runtime tests report through `VERIFY`, while compile-only cases rely on successful translation or `static_assert`/`#error` behavior.

## Risks
These files validate type relationships at compile time only. They do not check runtime effects, complexity, or whether equivalent raw-pointer instantiations behave correctly.

## Test/Build Signals
dg directives: `dg-do compile`.
