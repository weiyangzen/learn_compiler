# Research: sources/llvm-project/clang/test/SemaOpenACC/init-construct-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/init-construct-ast.cpp`
- Purpose: AST regression for `init` constructs and their clauses `if`, `device_num`, and `device_type`.
- Key symbols/config: `NormalFunc` uses function calls for concrete expressions; templated `TemplFunc(T t)` uses dependent `T::value`, dependent `device_num(t)`, and instantiates with `SomeStruct` that provides `operator unsigned`. FileCheck verifies `OpenACCInitConstruct`, clause ordering, dependent-vs-instantiated conversion nodes, and `_Pragma("acc init")`.
- Integration/risk/study notes: This is the main AST contract for non-data OpenACC runtime-control directives. It is especially useful for studying contextual-bool and integer conversion handling outside statement-associated constructs.
