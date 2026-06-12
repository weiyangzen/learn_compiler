# Research: sources/gcc/libstdc++-v3/testsuite/experimental/string_view/literals/values-char8_t.cc

## Purpose
- Focused regression for one `std::experimental::string_view` surface area in the libstdc++ experimental testsuite: literals/values-char8_t.

## Important APIs/Data Structures
- Primary APIs under test: runtime values of `sv` literals under `-fchar8_t`, including embedded-NUL preservation across character widths.
- Named helpers visible in this file: `test01`, `test02`, `main`.
- Direct dependencies included here: `<experimental/string_view>`, `<testsuite_hooks.h>`.

## Control Flow
- Execution is explicit: `main()` calls one or more `test0x` helpers in a fixed order, or the file is compile-only when no `main()` exists.

## Dependencies
- The file directly includes `<experimental/string_view>`, `<testsuite_hooks.h>`.
- `<testsuite_hooks.h>` provides the conventional libstdc++ testsuite `VERIFY` macro used by the non-SIMD files in this subset.
- Embedded DejaGnu directives constrain how the testsuite drives this file: options "-fchar8_t" ; do run { target c++14 .

## Integration Points
- The file integrates one `string_view` API slice with the libstdc++ testsuite driver through DejaGnu directives and direct `VERIFY`/`static_assert` checks.

## Risks
- The main risk is specification drift: this file encodes exact behavior for one narrow API surface, so subtle implementation changes can break it before broader smoke tests notice.

## Test/Build Signals
- Embedded DejaGnu directives show the intended build/run mode: options "-fchar8_t" ; do run { target c++14 .
- The file contains 12 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
