# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineMemOperand.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineMemOperand.h`
- Purpose: models machine-level memory accesses, including aliasing metadata, size/type, alignment, and atomic semantics.
- Important symbols: `MachinePointerInfo` abstracts pointer provenance from either IR `Value*` or `PseudoSourceValue*`, with helpers like `getFixedStack`, `getJumpTable`, `getGOT`, `getStack`; `MachineMemOperand::Flags` encode load/store/volatile/non-temporal/dereferenceable/invariant plus target bits; constructors accept either `LocationSize` or `LLT`; query APIs expose address space, size, align, AA metadata, range metadata, and atomic ordering/scope.
- Dependencies: `MemoryLocation`, `PseudoSourceValue`, `LLT`, LLVM IR metadata/types, atomic ordering, `DataLayout`.
- Integration role: central backend memory-dependence unit used by schedulers, alias analysis, legalization, and MIR printing.
- Risks: `getSize()` returns imprecise `beforeOrAfterPointer()` when `LLT` is invalid, so consumers must not assume precise byte counts; equality ignores atomic ordering fields, which matters if reused as a notion of semantic identity; pointer provenance and offset carry stack/jump-table special cases rather than just raw addresses.
- Study notes: study together with `MachineInstr` memory operand lists and scheduler dependence builders; note the split between base alignment and effective alignment (`getAlign()`).
