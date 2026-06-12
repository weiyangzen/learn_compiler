# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/ObjCMemberwiseInitializer.cpp

## Purpose
Implements `ObjCMemberwiseInitializer`, generating an Objective-C initializer declaration and, when in an implementation, a matching method body assigning selected properties/ivars.

## Important APIs/data structures
- `MethodParameter` models initializer selector piece, parameter type, and assignment target.
- `getAllParams` collects unique ivars and properties from an interface.
- `initializerForParams` renders declaration-only or implementation initializer code.
- `ObjCMemberwiseInitializer : public Tweak` stores the interface and optional implementation.

## Control flow
`prepare` requires Objective-C ARC and accepts selected interfaces, implementations, properties, or ivars. It records the owning interface and optional implementation. `paramsForSelection` chooses all parameters for a container, one parameter for a single selected decl, or unique parameters from selected children. `apply` inserts a declaration into the interface above the first non-init instance method, then optionally inserts the implementation body into the implementation and merges edits when interface and implementation share a file.

## Dependencies
Depends on clangd parsed AST/source/insertion-point/tweak utilities, Clang Objective-C declarations, pretty-printing and nullability/type printing, source manager, and tooling replacements.

## Integration points
Registered as an Objective-C refactor tweak. It reuses `InsertionPoint` for method placement and `Effect::fileEdit` to support interface/implementation files separately.

## Risks
Generation is based only on ivars/properties declared in the interface, not categories or class extensions. It requires ARC because assignments do not emit retain/release logic. Duplicate parameter names are deduplicated by name. Dynamic/header-only properties assign through `self.property`, which may have side effects.

## Test/build signals
Tests should cover ARC gating, interface versus implementation selections, selected subsets, ivar underscore trimming, property nullability spelling, empty parameter initializers, insertion before non-init instance methods, and same-file/cross-file edit merging.
