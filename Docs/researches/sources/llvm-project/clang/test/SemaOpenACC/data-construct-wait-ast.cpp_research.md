# Research: sources/llvm-project/clang/test/SemaOpenACC/data-construct-wait-ast.cpp

Source group: `group-006089-909e50056a57`
Grouped report: `Docs/researches/groups/group-006089-909e50056a57_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/data-construct-wait-ast.cpp`
- Purpose: AST regression for `wait` clauses across `data`, `enter data`, and `exit data`, including `devnum:` and `queues:` forms.
- Key symbols/config: `some_int()`/`some_long()` generate concrete calls; templated `TemplUses(U u)` exercises dependent expressions `U::value` and user-defined conversion on `u`. FileCheck inspects `wait clause` flags, optional null `devnum`, ordered argument ASTs, and repeated wait clauses on a single directive.
- Integration/risk/study notes: This is one of the denser clause-AST tests because wait has several syntactic variants and dependent integer expressions. It is valuable for studying how OpenACC stores optional tags and expression lists in the AST.
