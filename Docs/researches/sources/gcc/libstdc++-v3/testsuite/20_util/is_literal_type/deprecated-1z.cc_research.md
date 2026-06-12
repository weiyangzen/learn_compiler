# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_literal_type/deprecated-1z.cc

## Purpose
This file checks that the deprecated `is_literal_type` interface still works in the targeted language mode while emitting the expected deprecation diagnostics. The purpose is compatibility policing, not behavioral exploration.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_literal_type`, `std::is_literal_type_v`.

## Control Flow
Most of the work happens at translation time through 2 `static_assert` checks. Representative assertions include `static_assert(std::is_literal_type<int>::value); // { dg-warning "is deprecated" }`, `static_assert(std::is_literal_type_v<int>); // { dg-warning "is deprecated" }`. Expected diagnostics are part of the control flow: DejaGNU comments mark the exact expressions that must trigger errors, warnings, or must not produce a follow-on diagnostic.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_literal_type`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- Deprecation tests are brittle to diagnostic wording and warning-policy changes; they verify compatibility behavior more than functional semantics.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- `static_assert(std::is_literal_type<int>::value); // { dg-warning "is deprecated" }`
- `static_assert(std::is_literal_type_v<int>); // { dg-warning "is deprecated" }`
- `// { dg-prune-output "declared here" }`
- Contains 2 visible `static_assert` checks in the source file.
