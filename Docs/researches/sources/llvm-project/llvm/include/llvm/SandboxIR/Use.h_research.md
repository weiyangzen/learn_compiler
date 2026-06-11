# Research: sources/llvm-project/llvm/include/llvm/SandboxIR/Use.h

Source group: `group-006230-19dfafd197bb`
Grouped report: `Docs/researches/groups/group-006230-19dfafd197bb_research.md`

## `sources/llvm-project/llvm/include/llvm/SandboxIR/Use.h`
Purpose: SandboxIR representation of a single def-use edge.

Important symbols/configuration: `Use` holds raw `llvm::Use *LLVMUse`, owning `User *Usr`, and `Context *Ctx`; it provides `get`, `set`, `getUser`, `getOperandNo`, and `swap`. Constructors are private and only exposed to trusted friends.

Dependencies: depends on LLVM `Use`, SandboxIR `Value`, `User`, `Context`, and some instruction classes that need raw access.

Integration role: foundational edge object used by operand iterators, user iterators, replacement utilities, and Tracker change objects.

Risks: unlike `llvm::Use`, this object is not uniqued and is passed by value, so identity is “pointer plus user plus context”, not object identity. Because it stores raw pointers, lifetime safety depends on the underlying LLVM use graph and wrapper objects remaining valid.

Study notes: treat it as a lightweight view, not a persistent owning handle.
