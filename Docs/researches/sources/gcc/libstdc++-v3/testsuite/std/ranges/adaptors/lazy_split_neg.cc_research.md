# Research: sources/gcc/libstdc++-v3/testsuite/std/ranges/adaptors/lazy_split_neg.cc

## Purpose
- This file is a negative ranges-adaptor test for `lazy_split_neg`. It intentionally instantiates ill-formed pipelines to verify that libstdc++ rejects invalid adaptor usage at compile time with the expected constraints in force.

## Important APIs/Data Structures
- Primary surface area includes `views::lazy_split`, `ranges::views`.
- Local entrypoints `test01, test02` partition the assertions into separate semantic scenarios instead of bundling everything into one monolithic check.

## Control Flow
- `main` dispatches `test01, test02` in source order, with each function building its own inputs and immediately asserting a narrow property of the API under test.
- The important control-flow event is the attempted ill-formed instantiation itself; success means the compiler rejects the expression under the intended constraints.

## Dependencies
- Direct header dependencies are `<algorithm>`, `<ranges>`, `<string_view>`.
- Build gating is encoded directly in DejaGnu directives such as `// { dg-do compile { target c++20 } }`, `// { dg-require-effective-target hosted }`.

## Integration Points
- The test exercises the public `<ranges>` interface rather than internal helpers, so it reflects the exact surface downstream user code compiles against.
- Adaptor cases integrate view composition, iterator category propagation, and borrowed/common/sized concepts, which are the seams where independently correct view pieces often regress when combined.
- Compile-only placement means the file primarily integrates with the compiler front end and constraint system, preserving API viability rather than runtime behavior.

## Risks
- Adaptor regressions often come from subtle concept propagation bugs such as losing `borrowed_range`, `common_range`, `sized_range`, or the right iterator category after composition.
- Compile-only and negative tests do not prove runtime correctness, so they are best viewed as guards for constraints, signatures, and diagnostics rather than complete semantic validation.

## Test/Build Signals
- DejaGnu directives: `// { dg-do compile { target c++20 } }`, `// { dg-require-effective-target hosted }`, `auto v = views::lazy_split(x, std::initializer_list<char>{' ', ' '}); // { dg-error "no match" }`, `auto v1 = views::lazy_split(std::initializer_list<char>{' ', ' '})(x); // { dg-error "deleted|no match" }`, `auto v2 = x | views::lazy_split(std::initializer_list<char>{' ', ' '}); // { dg-error "no match" }`, `// { dg-prune-output "in requirements" }`.
- No standalone `main` is required because the file’s value is primarily compile-time or registration-time coverage.
