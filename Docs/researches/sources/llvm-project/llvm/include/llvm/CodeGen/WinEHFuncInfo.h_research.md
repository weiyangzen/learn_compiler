# Research: sources/llvm-project/llvm/include/llvm/CodeGen/WinEHFuncInfo.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/WinEHFuncInfo.h`
Purpose: defines the data structures used to describe Windows EH state machines and unwind tables during codegen. Important symbols/configuration: map-entry structs for C++ (`CxxUnwindMapEntry`), SEH (`SEHUnwindMapEntry`), catch handlers (`WinEHHandlerType`, `WinEHTryBlockMapEntry`), CLR (`ClrEHUnwindMapEntry`); aggregate `WinEHFuncInfo` with IR/MBB/state maps and frame indices; plus analysis helpers such as `calculateWinCXXEHStateNumbers`, `calculateSEHStateNumbers`, and AsynchEH helpers. Dependencies include IR EH instructions, `MachineBasicBlock`, `MCSymbol`, `DenseMap`, `PointerUnion`, and `SmallVector`. Integration role: shared state container bridging IR EH structure analysis and Windows-specific unwind metadata emission. Risks/study notes: many members are raw numeric state IDs and sentinel frame indices, so invariants matter more than types here; the union in `WinEHHandlerType::CatchObj` also means phase transitions from IR alloca to frame index must be carefully tracked.
