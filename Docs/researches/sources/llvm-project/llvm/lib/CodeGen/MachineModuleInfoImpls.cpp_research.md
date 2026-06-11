# Research: sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfoImpls.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineModuleInfoImpls.cpp`
- Purpose: object-format-specific `MachineModuleInfoImpl` support plus common stub-sorting helpers.
- Important symbols/configuration: anchor methods for `MachineModuleInfoMachO/ELF/COFF/Wasm`; `MachineModuleInfoImpl::getSortedStubs`; `getSortedExprStubs`; `MachineModuleInfoELF` constructor reading `"ptrauth-sign-personality"` module flag into `HasSignedPersonality`.
- Dependencies: uses `DenseMap`, `MCSymbol`, `MCExpr`, module flags, and `array_pod_sort`.
- Integration role: provides deterministic symbol/expr stub ordering for object emission and lets per-format MMI implementations carry extra state, here including an ELF pointer-authentication-related flag.
- Risks: behavior is intentionally thin; the main subtlety is that sorting clears the backing maps, so callers must treat the returned lists as the transferred state.
- Study notes: this file is small but important for emission determinism and format-specific policy. The ELF constructor shows one concrete way backend module flags feed object-file behavior.
