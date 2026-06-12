# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/easily-swappable-parameters-qualifiermixing.cpp

## Purpose
This test verifies `QualifiersMix: 1` for `bugprone-easily-swappable-parameters`, where cv-qualified variants may be treated as swappable.

## Important APIs/Data Structures
It defines typedefs and aliases around `int`, const-qualified forms, references, templates, and address-space attributed pointer/reference types.

## Control Flow
The file consists of function declarations/definitions whose adjacent parameters differ mainly by cv qualification, references, typedefs, or attributes.

## Dependencies
It uses `%check_clang_tidy` with qualifier mixing enabled and implicit conversions disabled.

## Integration Points
It checks qualifier-erasure/common-type reasoning, typedef-resolution notes, reference binding-kind notes, template parameter handling, and attribute compatibility.

## Risks
Qualifier mixing must avoid conflating materially different pointer or attribute types while still recognizing values that bind the same way.

## Test/Build Signals
Expected diagnostics include "accept and bind the same kind of values" notes and alias-resolution notes for qualified common types.
