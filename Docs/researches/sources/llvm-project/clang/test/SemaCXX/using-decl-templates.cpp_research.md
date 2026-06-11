# Research: sources/llvm-project/clang/test/SemaCXX/using-decl-templates.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/using-decl-templates.cpp`
- Purpose: template-heavy using-declaration test suite for inherited members/types, dependent bases, alias templates, and dependent operators.
- Important symbols/config: `A<T>`, `B<T>`, `C<T>`, `D<T>`, `E<T>` patterns; required `typename` on `using A<T>::N`; later cases for alias templates, inherited constructors in invalid bases, nested conversion operators, and dependent statics.
- Dependencies/integration: dependent base lookup, using-decl resolution after instantiation, type-vs-value interpretation, and template alias restrictions.
- Risks/study notes: a key boundary is that bringing in a dependent type via `using` does not automatically make the unqualified name usable as a type everywhere; downstream declarations still need the right dependent-name handling.
