# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetFrameLowering.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetFrameLowering.h`
- Purpose: abstract target interface for stack frame layout, prologue/epilogue emission, CFA/unwind rules, callee-save handling, and frame-index addressing.
- Important symbols: `TargetFrameLowering`, `StackDirection`, `SpillSlot`, `DwarfFrameBase`, stack alignment/realignment accessors, frame-object ordering hooks, callee-save APIs, `emitPrologue`/`emitEpilogue`, `hasFP`, frame-index reference methods, shrink-wrapping hooks, stack-probe/segmented-stack hooks, CFI fixup hooks, and stack-ID support.
- Dependencies: machine CFG, frame info, optimization remarks, type-size/alignment utilities, register scavenging, target register/instr info, and DWARF/CFI consumers.
- Integration role: this is the main target backend contract for physical stack layout and unwind-visible frame behavior. Nearly every machine function lowering path depends on it, especially PEI, shrink wrapping, statepoints, callee-save spill placement, and stack slot allocation.
- ABI/binary relevance: stack growth direction, entry alignment, local-area offset, callee-saved spill slot rules, frame-index base/offset computation, CFA register/offset, and prologue/epilogue emission are directly reflected in generated code and unwind metadata.
- Risks: many defaults are conservative or generic, but targets overriding one hook often need coherent overrides elsewhere (`hasReservedCallFrame`, `canSimplifyCallFramePseudos`, `getFrameIndexReference*`, CFI hooks, segmented stacks, shrink wrapping). Inconsistency here causes hard-to-debug unwind or stack corruption bugs.
- Study note: start with constructor invariants (`StackDir`, `StackAlignment`, `LocalAreaOffset`), then follow the PEI-facing hooks: callee-save determination, frame finalization callbacks, prologue/epilogue emission, and frame-index reference calculation.
