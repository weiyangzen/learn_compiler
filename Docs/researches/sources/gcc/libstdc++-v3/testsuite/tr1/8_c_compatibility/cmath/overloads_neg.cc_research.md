# Research: sources/gcc/libstdc++-v3/testsuite/tr1/8_c_compatibility/cmath/overloads_neg.cc

## Purpose
This negative compile test verifies that the additional overload set does not accept unsupported user-defined types.

## Important APIs/Data Structures
Template instantiation or template-signature coverage is driven by `Foo std::tr1::atan2<Foo, Foo>(Foo, Foo)`, `Foo std::tr1::acosh<Foo>(Foo)`, `Foo std::tr1::asinh<Foo>(Foo)`, `Foo std::tr1::atanh<Foo>(Foo)`. The exercised operations are `atan2`, `acosh`, `asinh`, `atanh`, `cbrt`, `copysign`, `erf`, `erfc`, `exp2`, `expm1`, `fdim`, `fma`, which identify the exact TR1/TR2 entry points or member functions under test. Local helper types such as `Foo` shape overload resolution or type identity in this translation unit.

## Control Flow
The file is intentionally a negative compilation test: it builds declarations that should be rejected, and DejaGnu matches 35 `dg-error` expectations instead of executing code.

## Dependencies
Primary includes are `<tr1/cmath>`.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 compatibility/header layer, making namespace exposure, duplicate declaration control, and forwarding declarations the main points of contact.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values. Negative tests are sensitive to diagnostic wording and compiler evolution, so they may need updates even when the semantic restriction is still correct.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile`.
- DejaGnu directive: `dg-require-cmath ""`.
- Regression or standards references: `libstdc++/48933`.
- Negative coverage expects 35 compile-time diagnostic match(es).
