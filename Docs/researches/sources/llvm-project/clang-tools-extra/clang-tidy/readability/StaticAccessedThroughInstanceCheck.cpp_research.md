# Research: sources/llvm-project/clang-tools-extra/clang-tidy/readability/StaticAccessedThroughInstanceCheck.cpp

## Purpose
Implements diagnostics for static members accessed through an object instance instead of the class name.

## Important APIs/Data Structures
Defines matcher `isStatic` for `CXXMethodDecl`. Helper `getNameSpecifierNestingLevel` walks `NestedNameSpecifier` prefixes to cap fix-it verbosity. Option: `NameSpecifierNestingThreshold`.

## Control Flow
`registerMatchers` binds `memberExpr` referencing static methods, static-storage variables, or enum constants. `check` skips macros, derives the base type name with a printing policy, ignores anonymous records and CUDA builtins, diagnoses instance access, and offers a replacement from the base expression to `BaseType::` when nesting threshold and side-effect checks allow it. If the base expression may have side effects, it emits a note with the fix-it.

## Dependencies
Uses AST context, AST matchers, nested name specifiers, printing policy, source ranges, and `llvm::StringRef`.

## Integration Points
Registered as `readability-static-accessed-through-instance`.

## Risks
Removing a base expression with side effects can change behavior, so side-effect detection controls primary fix-it placement. Deep qualified names are suppressed by threshold to avoid noisy replacements.

## Test/Build Signals
Tests should cover static methods, variables, enum constants, pointer and object base expressions, side effects, anonymous records, CUDA builtins, typedef printing, and threshold option.
