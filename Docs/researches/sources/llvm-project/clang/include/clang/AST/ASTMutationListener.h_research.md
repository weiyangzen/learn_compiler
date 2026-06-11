# Research: sources/llvm-project/clang/include/clang/AST/ASTMutationListener.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTMutationListener.h`
Purpose: abstract observer interface for post-creation AST mutations such as completed definitions, implicit members, template instantiations, OpenMP markings, added attributes, and numbering side effects. Most methods default to no-op; `DeducedReturnType` is declared but not defined inline here, so implementers can override only what they need. Integration role: this is the notification surface used by AST-building logic to inform downstream consumers about semantic changes after initial node creation. Risks/study notes: the interface is broad and version-sensitive; the comment requiring `MultiplexASTMutationListener` updates is a maintenance hazard if new callbacks are added inconsistently.
