# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/refwrap/refwrap.invoke/invoke.incomplete.compile.fail.cpp

## Purpose
Tests `invoke.incomplete` behavior in the `std::reference_wrapper` test area, covering reference binding, invocation, helper factories, comparison, or type traits as indicated by the path.
Source synopsis/comment signals: `<functional>`; `reference_wrapper`; `template <class... ArgTypes>`; `operator()(ArgTypes&&... args) const;`; `#include <functional>`.

## Important APIs/Data Structures
- Standard/library surface: `std::reference_wrapper`, `std::ref`.
- Local helper types: `Foo`.
- Local helper functions/templates: `test`, `main`.

## Control Flow
The file is a negative compile/verify test. It defines/uses entry points or helper functions such as `test`, `main`. Lit annotations gate this flow: `UNSUPPORTED: c++03, c++11, c++14, c++17`.

## Dependencies
standard headers `<functional>`.

## Integration Points
Integrates with the `<functional>` reference-wrapper suite, including factory helpers, invocation through `INVOKE`, comparison overloads, and trait aliases.

## Risks
Diagnostic text and overload-resolution failure modes can be brittle when implementation constraints are refactored. Language-mode gates are part of the contract; running under the wrong dialect can invert the intended pass/fail result. Incomplete-type scenarios risk accidental instantiation, ADL, or trait evaluation too early. Reference binding must avoid creating dangling wrappers from temporaries while still accepting valid lvalue and wrapper inputs.

## Test/Build Signals
lit expects compilation to fail. annotations: `UNSUPPORTED: c++03, c++11, c++14, c++17`.
