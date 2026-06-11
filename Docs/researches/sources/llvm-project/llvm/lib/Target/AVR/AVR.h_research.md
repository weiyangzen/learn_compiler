# Research: sources/llvm-project/llvm/lib/Target/AVR/AVR.h

Source group: `group-006491-e1e53427ab0b`
Grouped report: `Docs/researches/groups/group-006491-e1e53427ab0b_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVR.h`
Purpose: top-level AVR backend declarations plus small address-space helpers used during codegen/selection.

Important symbols/configuration: pass factory declarations (`createAVRISelDag`, `createAVRExpandPseudoPass`, `createAVRFrameAnalyzerPass`, etc.) and pass initializers. `AVR::AddressSpace` enumerates data/program memory banks. Helpers `isProgramMemoryAddress`, `getAddressSpace`, `isProgramMemoryAccess`, and `getProgramMemoryBank` classify `MemSDNode` accesses.

Dependencies/integration: relies on DAG/codegen IR types (`MemSDNode`, `PointerType`, `CodeGenOptLevel`) and is included by later selector/printer/expansion code shown here.

Risks/study notes: helpers assume `V->getType()` is a pointer and use `cast<PointerType>` plus asserts; misuse will crash in debug builds. Program memory banking is hard-coded to banks `0..5`, so any extension would require coordinated backend updates.
