# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/operations/contains/nonnull.cc

## Purpose
Compile-only diagnostic test ensuring `contains` overloads are annotated so null pointer arguments trigger `-Wnonnull` warnings.

## Important APIs/Data Structures
- `basic_string::contains` overloads for string, string_view, character, and C-string inputs
- Compiler warning annotations for null pointer misuse

## Control Flow
- The function issues three compile-only `contains(nullptr)` calls under `-Wnonnull`; expected diagnostics are encoded in dg-warning annotations, so no runtime harness is used.

## Dependencies
- DejaGnu directives embedded in comments control language mode, target requirements, or expected diagnostics/assembly scans

## Integration Points
- Acts as a front-end smoke test for newer `contains` overloads layered on top of the library’s search/find machinery and compiler attributes.

## Risks
- The warning-based `nonnull` case depends on compiler attribute propagation, not runtime code, so false negatives can come from frontend changes.

## Test/Build Signals
- DejaGnu mode/target signals: dg-options "-Wnonnull -O0 -Wno-unused-result"; dg-do compile { target c++23; dg-warning "\\\[-Wnonnull"; dg-warning "\\\[-Wnonnull"; dg-warning "\\\[-Wnonnull"
- Expected compiler warnings are part of the acceptance criteria
- Successful compilation is the primary signal; there is no runtime verification body
