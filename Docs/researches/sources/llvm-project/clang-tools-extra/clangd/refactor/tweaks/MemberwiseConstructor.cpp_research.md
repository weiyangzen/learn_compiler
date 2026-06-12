# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/tweaks/MemberwiseConstructor.cpp

## Purpose
Implements the `MemberwiseConstructor` tweak, generating an inline C++ constructor that initializes eligible data members.

## Important APIs/data structures
- `class MemberwiseConstructor : public Tweak` stores selected class and field actions.
- `FieldAction` classifies fields as `Fail`, `Skip`, `Move`, `Copy`, or `CopyRef`.
- Type visitor inside `considerField` decides how to pass and initialize each field.
- `buildCode` renders the constructor declaration, initializer list, and body.

## Control flow
`prepare` requires C++11, a named non-union class definition, default-constructible bases, no user constructors beyond special members, and at least one eligible field. It classifies fields by type, skipping in-class initialized/default-constructible noncopyable fields and rejecting unsupported/anonymous fields. `apply` builds constructor text and calls `insertDecl` with anchors preferring after default constructors, before other constructors, or at the top of the public section.

## Dependencies
Depends on clangd AST printing, parsed AST, insertion-point helpers, tweak APIs, Clang C++ record/type visitor/source manager APIs, and tooling replacements.

## Integration points
Registered as a refactor tweak and depends on `InsertionPoint` for class placement/access handling. Generated code may later be moved by `DefineOutline`.

## Risks
Move initialization uses `std::move` but does not insert `<utility>`. Copy/move availability is inferred without full Sema overload resolution in all cases. Parameter names are field names trimmed of underscores and may collide or be empty after trimming. Only bases with default constructors are supported.

## Test/build signals
Tests should cover field type classification, single-field `explicit`, public-section insertion, classes versus structs, existing constructors, base class rejection, in-class initializers, move-only/copy-only/default-only fields, and missing include implications for `std::move`.
