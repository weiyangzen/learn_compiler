# Research: sources/llvm-project/clang/lib/Parse/ParseStmt.cpp

Source group: `group-004956-ae9794cb4149`
Grouped report: `Docs/researches/groups/group-004956-ae9794cb4149_research.md`

## `sources/llvm-project/clang/lib/Parse/ParseStmt.cpp`
- Purpose: main parser implementation for statements, statement-or-declaration disambiguation, compound statements, control flow, SEH/C++ try blocks, and statement-level pragma handling.
- Important symbols/configuration:
  - Top-level flow is `ParseStatement()` -> `ParseStatementOrDeclaration()` -> `ParseStatementOrDeclarationAfterAttributes()`.
  - Attribute handling is deliberately ordered: C++11 attributes first, then GNU/MS/OpenCL/HLSL-specific forms, because statement-vs-declaration parsing depends on order.
  - Statement dispatch is driven by a large token switch covering labels, declarations, expressions, control flow, asm, ObjC, OpenMP/OpenACC, and many `annot_pragma_*` tokens created in `ParsePragma.cpp`.
  - Compound-statement machinery:
    - `ParseCompoundStatement()`, `ParseCompoundStatementBody()`
    - `ParseCompoundStatementLeadingPragmas()` applies file/compound-scope pragma annotations before normal statements.
  - Control-flow parsers include `ParseIfStatement`, `ParseSwitchStatement`, `ParseWhileStatement`, `ParseDoStatement`, `ParseForStatement`, with careful `ParseScope` setup and condition parsing via `ParseParenExprOrCondition`.
  - `ParsePragmaLoopHint()` converts queued pragma-hint annotations into pragma-form attributes attached to the next statement.
  - `ParseFunctionStatementBody()` / `ParseFunctionTryBlock()` connect statement parsing to function bodies and save/restore pragma-related semantic state.
- Dependencies:
  - Tight coupling to `Parser`, `Sema`, `Scope`, OpenMP/OpenACC/ObjC support, typo correction, code completion, and pragma annotation token kinds.
  - Uses RAII helpers extensively for scopes, expression evaluation context, pragma stack state, and delimiter balancing.
- Integration role:
  - This is the parser’s control-center for executable syntax.
  - It is also where many deferred pragma effects become active: some pragmas are rejected in statement position, some are applied at compound-statement start, and loop-hint pragmas are converted into attributes on following statements.
  - The file bridges raw syntax to `Actions.ActOn*` semantic builders for nearly every statement form.
- Risks:
  - Statement/declaration ambiguity is subtle, especially with attributes, `template`, `__extension__`, and C vs C++ scope rules.
  - Pragma handling is split between immediate rejection, immediate semantic application, and deferred “attach to next statement” logic; mistakes here can shift scope or silently drop effects.
  - `for` parsing is particularly complex because it multiplexes classic `for`, C++ range-for, ObjC fast enumeration, and coroutine `for co_await`.
  - Recovery logic is broad and pragmatic; changes can affect downstream diagnostics or AST shape even when parsing still “succeeds”.
  - Misleading-indentation diagnostics depend on source layout, token positions, and directive counts, so they are easy to perturb accidentally.
- Study notes:
  - Read in layers: dispatch, compound-statement handling, then individual statement parsers.
  - For pragma interactions, pair this file with `ParsePragma.cpp`: producer there, consumer here.
  - For scope behavior, track `ParseScope` creation and exit in `if`/`switch`/`while`/`for`; much of Clang’s correctness here is in scope timing rather than token parsing alone.
