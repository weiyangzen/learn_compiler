# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/ForwardingReferenceOverloadCheck.cpp

## Purpose
Implements the bugprone check that warns when a constructor template taking a forwarding reference can hide or compete with copy and move constructors. It focuses on overload sets where an unconstrained first forwarding-reference parameter makes ordinary copying or moving surprising.

## Important APIs/Data Structures
Defines local AST matchers `isEnableIf`, `hasDefaultArgument`, and `hasAssociatedConstraints`. The main matcher binds `parm-var`, `type-parm-decl`, and `ctor` so `check` can compare the forwarding constructor template with the surrounding class constructors.

## Control Flow
`registerMatchers` builds a `cxxConstructorDecl` matcher for non-deleted constructors whose first parameter is a non-const rvalue reference to a template type parameter. It suppresses constrained/enable_if cases, then `check` finds copy/move constructors on the parent record, classifies deleted and available overloads, and emits a warning plus notes for the affected copy or move constructor declarations.

## Dependencies
Uses the local header, `ASTContext`, and `ASTMatchFinder`. It relies on Clang AST concepts such as `CXXConstructorDecl`, `FunctionTemplateDecl`, `TemplateTypeParmDecl`, `QualType`, and standard-library naming for `std::enable_if` and `std::enable_if_t`.

## Integration Points
Integrated as an AST matcher based clang-tidy check. It interacts with language support through the header's C++11 gate and with template/SFINAE modeling through checks for enable_if parameters, template defaults, and associated constraints.

## Risks
The largest risk is false positives around custom constraints not expressed as `std::enable_if`, or false negatives when enable_if appears through a spelling the local matcher does not recognize. The copy/move classification is tied to constructor metadata and may miss unusual overload patterns.

## Test/Build Signals
Good tests should cover unconstrained forwarding constructors, deleted and non-deleted copy/move constructors, enable_if in parameters/template defaults/return types, C++20 requires clauses, const rvalue references, and pre-C++11 language gating. Build signals include matcher compilation against Clang AST APIs and diagnostic note stability.
