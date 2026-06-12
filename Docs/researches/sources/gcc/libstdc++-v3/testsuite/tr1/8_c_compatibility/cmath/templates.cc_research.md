# Research: sources/gcc/libstdc++-v3/testsuite/tr1/8_c_compatibility/cmath/templates.cc

## Purpose
This test checks template forwarding and return-type exposure in the TR1 compatibility layer.

## Important APIs/Data Structures
The exercised operations are `signbit`, `fpclassify`, `isfinite`, `isinf`, `isnan`, `isnormal`, `isgreater`, `isgreaterequal`, `isless`, `islessequal`, `islessgreater`, `isunordered`, which identify the exact TR1/TR2 entry points or member functions under test.

## Control Flow
The source is centered on `test01()`. feature-gated blocks narrow the active body to platforms where the corresponding C99/TR1 facilities are enabled.

## Dependencies
Primary includes are `<tr1/cmath>`. Conditional coverage depends on feature macros such as `_GLIBCXX_USE_C99_MATH`, `_GLIBCXX_USE_C99_FP_MACROS_DYNAMIC`.

## Integration Points
This file is wired into the libstdc++ testsuite through DejaGnu comment directives and the conventional test-driver shape used by surrounding conformance tests. Its integration target is the TR1 compatibility/header layer, making namespace exposure, duplicate declaration control, and forwarding declarations the main points of contact.

## Risks
Because this is compile-only coverage, it can miss runtime bugs such as incorrect state transitions, allocator bookkeeping mistakes, or bad return values. Feature macros can silently compile out the interesting body on some targets, reducing effective coverage in platform-limited builds.

## Test/Build Signals
- Test mode: `compile`.
- DejaGnu directive: `dg-do compile`.
- Feature gating observed: `_GLIBCXX_USE_C99_MATH`, `_GLIBCXX_USE_C99_FP_MACROS_DYNAMIC`.
