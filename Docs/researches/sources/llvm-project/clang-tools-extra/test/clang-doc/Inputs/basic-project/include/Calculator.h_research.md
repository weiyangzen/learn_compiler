# Research: sources/llvm-project/clang-tools-extra/test/clang-doc/Inputs/basic-project/include/Calculator.h

## Purpose
Basic-project clang-doc fixture defining or implementing Calculator with Doxygen comments or method bodies for project documentation tests.

## Important APIs/Data Structures
C++ declarations/definitions include classes `Calculator` and functions/methods `add, subtract, multiply, divide, mod`.

## Control Flow
Headers declare documented APIs; source files include the corresponding header and provide simple method bodies so clang-doc can merge declarations, definitions, comments, and locations.

## Dependencies
Depends on sibling headers such as `Shape.h`, `Calculator.h`, `Circle.h`, or `Rectangle.h` where included.

## Integration Points
Consumed by clang-doc project tests through the compile database template.

## Risks
Documentation extraction is sensitive to declaration/definition pairing, include paths, and comments moving away from declarations.

## Test/Build Signals
Signal is clang-doc successfully emitting documentation for the basic project without parse or merge errors.
