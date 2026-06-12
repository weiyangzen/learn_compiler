# Research: sources/gcc/libstdc++-v3/testsuite/20_util/optional/make_optional_neg.cc

## Purpose
This file is a negative compilation test for ill-formed `std::make_optional` calls. Its purpose is to make sure invalid programs are rejected with diagnostics instead of silently becoming viable overloads or unsupported library instantiations.

## Important APIs/Data Structures
The central API surface is `std::optional` together with the subfeature under test, such as `std::in_place`, `std::nullopt`, `std::make_optional`, observer members, monadic members, range members, relational operators, or reference-specialized `optional<T&>` support. Locally declared helper types drive the edge cases: `S`, `Cont`, `std`. Key headers shaping the testcase are `initializer_list`, `optional`.

## Control Flow
There is no runtime path. The source intentionally instantiates bad overloads or forbidden specializations and relies on inline `dg-error` annotations to describe the expected failure points. Harness control is encoded with directives such as `// { dg-do compile { target c++17 } }`, `// { dg-prune-output "no type named 'type' in 'struct std::enable_if" }`, `// { dg-prune-output "type/value mismatch at argument 1 in template parameter list" }`.

## Dependencies
Direct header dependencies include `initializer_list`, `optional`.

## Integration Points
These checks integrate with the libstdc++ optional implementation by exercising the public `<optional>` header exactly as users would, making them sensitive to changes in constructors, concepts, comparison constraints, iterator exposure, feature macros, and the optional-reference extension.

## Risks
The main risk area is accidental widening of overload sets or weakened constraints: if the library starts accepting programs that should be ill-formed, this negative test is meant to fail immediately.

## Test/Build Signals
The primary signal is compile failure at the annotated sites (`dg-error` count: 2), with no unexpected successful instantiations. Relevant harness directives include `// { dg-do compile { target c++17 } }`, `// { dg-prune-output "no type named 'type' in 'struct std::enable_if" }`, `// { dg-prune-output "type/value mismatch at argument 1 in template parameter list" }`.
