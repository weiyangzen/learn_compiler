# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRTargetMachine.cpp`
Purpose: wires up the AVR `TargetMachine`, default CPU/relocation policy, and backend pass pipeline.
Important symbols/configuration: `getCPU()` maps empty/`generic` to `avr2`; `getEffectiveRelocModel()` defaults to `Reloc::Static`; `AVRPassConfig` enables `EnableLoopTermFold`, adds `createAVRShiftExpandPass()`, `createAVRISelDag()`, `createAVRFrameAnalyzerPass()`, `createAVRExpandPseudoPass()`, and `BranchRelaxationPassID`.
Dependencies: `AVRTargetObjectFile`, `AVRMachineFunctionInfo`, `AVRTTIImpl`, pass registry initializers, TableGen-generated selector.
Integration role: central target registration entrypoint via `LLVMInitializeAVRTarget`; constructs singleton `SubTarget`, object-file lowering, and per-function machine info.
Risks: single stored `SubTarget` means no per-function subtarget variation from attributes here; pass ordering is ABI/codegen sensitive, especially pseudo expansion before emit and branch relaxation last.
Study notes: this is the high-level map for AVR codegen flow from IR passes through SelectionDAG to asm emission.
