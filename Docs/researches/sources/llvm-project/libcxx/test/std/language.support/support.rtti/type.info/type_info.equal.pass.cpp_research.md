# Research: sources/llvm-project/libcxx/test/std/language.support/support.rtti/type.info/type_info.equal.pass.cpp

## Purpose
This runtime conformance test covers RTTI and `<typeinfo>` language support. The in-file synopsis focuses on: bool operator==(const type_info& rhs) const noexcept; // constexpr since C++23; Test when storing typeid() in a const ref; Test when using `typeid()` directly.

## Important APIs/Data Structures
Includes `<typeinfo>`, `<cassert>`, `"test_macros.h"`. Important local declarations include `struct Base `; `struct Derived : Base `; `struct Foo { };`; `struct Bar { };`; `int main(int, char**) `; `static_assert(test());`. The central APIs are `std::bad_cast`, `std::bad_typeid`, `std::type_info`, `typeid`, comparison/equality, `before`, `name`, and `hash_code` where used.

## Control Flow
The control flow enters `main` and runs a linear sequence of conformance checks, uses helper test functions or overload probes to keep individual cases isolated, uses 9 runtime `assert` checks, uses 1 `static_assert` checks. There is no persistent state beyond local objects and standard facet state variables created for the individual checks.

## Dependencies
Depends on standard headers `<typeinfo>`, `<cassert>`; local libc++ test support headers `"test_macros.h"`; lit directives `UNSUPPORTED: no-rtti`.

## Integration Points
Integrates with ABI/runtime RTTI support and libc++ exception/typeinfo headers, so failures may indicate either library declaration issues or runtime typeinfo behavior differences.

## Risks
Lit directives are part of the expected behavior; changing them can alter platform coverage; rtti-disabled configurations intentionally skip this coverage.

## Test/Build Signals
Expected as a runtime conformance test in the libc++ lit suite. A successful signal is compilation plus clean execution with all `assert` checks passing. Relevant in-file directives: `UNSUPPORTED: no-rtti`.
