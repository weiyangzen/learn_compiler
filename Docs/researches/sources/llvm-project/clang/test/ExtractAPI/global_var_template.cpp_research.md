# Research: sources/llvm-project/clang/test/ExtractAPI/global_var_template.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_var_template.cpp`
Checks emission of a global variable template declared with an initializer, while expecting the SGF declaration summary to drop the initializer text. Key assertions are kind `Global Variable Template`, precise ID `c:@Foo`, dependent type `c:t0.0`, and one generic parameter in `swiftGenerics`. Study note: useful for understanding that symbol graphs serialize API shape, not template initializer expressions.
