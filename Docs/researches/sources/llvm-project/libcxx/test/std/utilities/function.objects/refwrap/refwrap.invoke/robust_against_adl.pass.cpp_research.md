# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/refwrap/refwrap.invoke/robust_against_adl.pass.cpp

## Purpose
Tests `robust_against_adl` behavior in the `std::reference_wrapper` test area, covering reference binding, invocation, helper factories, comparison, or type traits as indicated by the path.
Source synopsis/comment signals: `<functional>`; `#include <functional>`; `template<class T> struct Holder { T t; };`; `typedef Holder<Incomplete> *Ptr;`.

## Important APIs/Data Structures
- Standard/library surface: `std::reference_wrapper`, `std::ref`.
- Local helper types: `Incomplete`, `T`, `Holder`.
- Local helper functions/templates: `no_args`, `one_arg`, `two_args`, `three_args`, `one_arg_void`, `main`.

## Control Flow
The file is a runtime conformance test. It defines/uses entry points or helper functions such as `no_args`, `one_arg`, `two_args`, `three_args`, `one_arg_void`, `main`.

## Dependencies
standard headers `<functional>`; libc++ test support headers `test_macros.h`.

## Integration Points
Integrates with the `<functional>` reference-wrapper suite, including factory helpers, invocation through `INVOKE`, comparison overloads, and trait aliases.

## Risks
Incomplete-type scenarios risk accidental instantiation, ADL, or trait evaluation too early. Reference binding must avoid creating dangling wrappers from temporaries while still accepting valid lvalue and wrapper inputs.

## Test/Build Signals
lit treats this as a compile-and-run pass test.
