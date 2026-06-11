# Research: sources/llvm-project/clang/include/clang/Sema/SemaOpenACC.h

Source group: `group-004811-acc9304ef27c`
Grouped report: `Docs/researches/groups/group-004811-acc9304ef27c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/SemaOpenACC.h`
- Purpose: OpenACC semantic-analysis engine for directives, clauses, loop-form validation, reductions, routine declarations, and construct nesting/state rules.
- Important symbols: `SemaOpenACC`, RAII helpers `LoopInConstructRAII` and `AssociatedStmtRAII`, `ForStmtBeginChecker`, parsed-clause wrapper `OpenACCParsedClause`, construct/loop/cache/reduction tracking structs, and many `ActOn*` directive/statement hooks.
- Dependencies: OpenACC AST clause/stmt types, source locations, `APSInt`, `variant`, `optional`, `DenseMap`, `SmallVector`, and standard Clang declaration/statement ownership wrappers.
- Integration role: this module is highly stateful because OpenACC semantics span parse-time clause collection, nested-loop traversal, end-of-TU checks, and legality rules that depend on surrounding constructs.
- Risks/study notes: the internal state machine is the main story here; collapse/tile depth tracking, cache parsing flags, routine-reference deferral, and loop-clause restrictions all depend on careful RAII restoration and on distinguishing parse-time vs instantiation-time checks.
