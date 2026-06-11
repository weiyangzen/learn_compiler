# Research: sources/llvm-project/clang/test/SemaOpenACC/declare-construct.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/declare-construct.cpp`
- Purpose: Exhaustive Sema test for `declare` scope rules, duplicate references, allowed clauses by scope, extern restrictions, operand shape, and modifier legality.
- Key symbols/config: Global, namespace, member, inline/out-of-line method, class template, and function template contexts are all exercised. The file checks “same scope as the directive”, duplicate-reference tracking across clauses, restrictions on `copy`/`copyout`/`present` at namespace scope, `link` requiring global/namespace/extern vars, and large modifier matrices for `copy`, `copyin`, `copyout`, `create`.
- Integration/risk/study notes: This is the semantic specification for `declare` in test form. Notable risks are the documented FIXME scope approximations where implementation uses decl-context instead of full lexical scope, meaning some invalid nested references are currently tolerated.
