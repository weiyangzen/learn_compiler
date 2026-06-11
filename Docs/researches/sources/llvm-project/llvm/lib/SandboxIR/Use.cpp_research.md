# Research: sources/llvm-project/llvm/lib/SandboxIR/Use.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Use.cpp`
- Purpose: wraps `llvm::Use` so SandboxIR can expose operand edits, swaps, and debug printing.
- Important symbols: `Use::get`, `set`, `getOperandNo`, `swap`, debug-only `dumpOS`.
- Dependencies: requires `Context` for value lookup and `Tracker` for reversible `UseSet` / `UseSwap`.
- Integration role: low-level operand handle used by `User`, `Value`, and instruction mutation code.
- Risks: `Use::set()` records tracking but does not invoke `Context::runSetUseCallbacks`; higher-level APIs like `User::setOperand()` and `Value::replaceAllUsesWith()` do, so direct `Use` mutation can bypass callback observers.
- Study notes: debug dumping is useful for inspecting whether a use points at an unmapped def/user inside a partially built context.
