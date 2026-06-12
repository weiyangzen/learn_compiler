# Research: sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/stack.version.compile.pass.cpp

## Purpose
This generated compile-pass test validates feature-test macros exposed by `<stack>`. It checks C++23 container adaptor iterator-pair construction and ranges support.

## Important APIs and data structures
The tested macros are `__cpp_lib_adaptor_iterator_pair_constructor` with value `202106L` and `__cpp_lib_containers_ranges` with value `202202L`. These indicate standard container adaptor construction and range integration features.

## Control flow
The file includes `<stack>` and `test_macros.h`, then branches by `TEST_STD_VER`. Branches before C++23 reject both macros. C++23 and C++26-or-later require both macros and validate their values.

## Dependencies
Dependencies are `<stack>`, `test_macros.h`, and generated support-limits metadata. The file has no unsupported annotations or libc++ implementation gates.

## Integration points
This source ties stack adaptor feature detection to the broader container/ranges macro set and `<version>`. It should stay consistent with the related `<queue>` test for shared adaptor features.

## Risks
The main risk is inconsistent macro reporting between container adaptor headers. If `<stack>` advertises range construction before implementation support is complete, feature-detected code can select APIs that fail to compile.

## Test/build signals
Compilation passing confirms absence before C++23 and presence with values `202106L` and `202202L` from C++23 onward.
