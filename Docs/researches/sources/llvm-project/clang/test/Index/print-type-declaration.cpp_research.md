# Research: sources/llvm-project/clang/test/Index/print-type-declaration.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-type-declaration.cpp`
Purpose: verify `-test-print-type-declaration` for deduced `auto` variables and both regular and scoped enums. The code uses a local `Test` value/copy and defines two enum forms.

Important symbols/configuration: `auto a = Test();`, `auto b = a;`, `enum RegularEnum {};`, `enum class ScopedEnum {};`. Dependencies are type-declaration lookup through deduced types and enum declarations. Risk is modest: deduced `auto` must still resolve back to `Test`.

Study notes: the scoped-enum check also preserves `(scoped)` metadata in addition to `typedeclaration=ScopedEnum`.
