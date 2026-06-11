# Research: sources/llvm-project/llvm/lib/SandboxIR/Context.cpp

Source group: `group-006378-b99d0466a99f`
Grouped report: `Docs/researches/groups/group-006378-b99d0466a99f_research.md`

## `sources/llvm-project/llvm/lib/SandboxIR/Context.cpp`
- Purpose: central interning/cache layer that maps `llvm::Value` and `llvm::Module` objects to SandboxIR wrappers, plus factory entry points for creating SandboxIR instructions, blocks, functions, and modules.
- Important symbols: `detachLLVMValue`, `detach`, `registerValue`, `getOrCreateValueInternal`, `getOrCreateArgument`, `getOrCreateConstant`, `createBasicBlock`, `createFunction`, `createModule`, callback registration/unregistration APIs.
- Dependencies: includes SandboxIR `Function`, `Instruction`, `Module`; uses LLVM RTTI (`dyn_cast`, `cast`) and a large opcode/value-ID dispatcher to choose concrete wrapper subclasses.
- Integration role: this file is the root of object identity, lazy materialization, module population, and instruction lifecycle callbacks; every other SandboxIR wrapper assumes `Context` owns canonical wrapper instances.
- Risks: the huge switch tables must stay synchronized with LLVM opcode/value additions or wrappers fall back to `OpaqueInst` / generic `Constant`; `BasicBlock` creation is intentionally special-cased and can return `nullptr` if misused; `clear()` currently drops all cached objects, including globals/constants, despite the TODO noting that this is suboptimal.
- Study notes: `registerValue()` is where newly created instructions trigger tracking and create callbacks; `createFunction()` explicitly replaces an existing declaration wrapper by detaching it before building the full body.
