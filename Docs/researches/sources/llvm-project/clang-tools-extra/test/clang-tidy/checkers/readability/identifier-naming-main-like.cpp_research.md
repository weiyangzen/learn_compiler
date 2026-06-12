# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/identifier-naming-main-like.cpp

## Purpose
This test validates `IgnoreMainLikeFunctions` for `readability-identifier-naming`. It checks that parameters named like `argc`, `argv`, and `env` are ignored only when the function resembles a valid C or wide main signature.

## Important APIs/Data Structures
The file declares many `mainLike`, `notMain`, `mainLikeTypedef`, `wmainLike`, and member-function forms. It uses typedefs such as `myFunInt`, `myFunChar`, `myFunCharPtr`, and `myFunLong` to test canonical type recognition.

## Control Flow
No functions are defined with meaningful bodies except a constructor. The checker evaluates function names, return types, arity, parameter types, typedef canonicalization, static/member context, access level, and `wmain` character type requirements.

## Dependencies
The test depends on `%check_clang_tidy` and inline options setting `ParameterCase: CamelCase` and `IgnoreMainLikeFunctions: true`.

## Integration Points
It integrates identifier naming with clang's function type model. It also documents which main-like declarations are exempt from parameter naming diagnostics.

## Risks
Main-like detection can be too broad or too narrow. Important edge cases include typedef aliases, wide-character main forms, methods containing the word main, constructors, static members, extra parameters, and wrong pointer depth.

## Test/Build Signals
Expected `CHECK-MESSAGES` lines appear only on non-exempt declarations. Absence of diagnostics on valid main-like signatures is equally important.
