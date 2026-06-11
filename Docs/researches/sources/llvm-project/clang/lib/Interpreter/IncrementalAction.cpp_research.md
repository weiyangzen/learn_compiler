# Research: sources/llvm-project/clang/lib/Interpreter/IncrementalAction.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Interpreter/IncrementalAction.cpp`
- Purpose: wraps normal frontend actions so Clang objects survive across multiple incremental inputs and exposes module extraction for JIT execution.
- Important symbols/configuration: constructor selects or substitutes frontend actions depending on `ProgramAction`; `CreateASTConsumer` optionally multiplexes an extra consumer and otherwise wraps with `InProcessPrintingASTConsumer`; `ExecuteAction` resets `Sema::CurContext`; `FinalizeAction`/`EndSourceFile` defer real teardown; `GenModule` releases the current CodeGen module and immediately starts a fresh one.
- Dependencies: frontend actions, codegen action/module builder, compiler instance, interpreter, multiplex consumer, and LLVM modules/errors.
- Integration role: this is the lifecycle adapter that makes standard Clang frontend/codegen machinery usable in an incremental REPL/JIT setting.
- Risks/study notes: the cached empty module invariant is critical and enforced with assertions because many CodeGen internals retain references to the first module. The top-level statement printing hook mutates AST statements into value-printing expressions when semicolons are omitted.
