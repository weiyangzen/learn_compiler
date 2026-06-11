# Research: sources/llvm-project/clang/include/clang/Basic/Diagnostic.td

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Diagnostic.td`
TableGen schema for defining diagnostics, severity kinds, classes, groups, categories, SFINAE behavior, stable IDs, and compatibility-warning generators. Important abstractions are `Diagnostic`, `Warning`/`Error`/`Remark`/`Note`/`Trap`, group/category metadata, `StableId`/`LegacyStableIds`, and the `CXXCompat` multiclasses that synthesize paired extension/compatibility diagnostics. It includes the component-specific `Diagnostic*Kinds.td` files and drives generation of enums, interfaces, groups, stable IDs, and compatibility tables listed in the `CMakeLists.txt`. Risk is definition integrity: changes to default severity, group attachment, or stable IDs affect user-facing flags, test baselines, serialized identifiers, and tooling compatibility.
