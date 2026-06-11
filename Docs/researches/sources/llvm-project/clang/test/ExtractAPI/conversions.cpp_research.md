# Research: sources/llvm-project/clang/test/ExtractAPI/conversions.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/conversions.cpp`
Regression for conversion operators inside a class, including `explicit operator double()`. It checks operator spelling in `declarationFragments`, return-type emission (`int`, `double`), private access by default, and `memberOf` edges from both conversion methods to `Foo`; dependencies are the standard lit split/normalize/diff flow. Risk: subheading/title choices (`operator int`, `double`) are presentation-sensitive and easy to regress.
