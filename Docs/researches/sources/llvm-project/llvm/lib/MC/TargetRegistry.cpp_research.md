# Research: sources/llvm-project/llvm/lib/MC/TargetRegistry.cpp

Source group: `group-006363-f96f76374966`
Grouped report: `Docs/researches/groups/group-006363-f96f76374966_research.md`

## `sources/llvm-project/llvm/lib/MC/TargetRegistry.cpp`
Implements target registration and lookup for MC-layer construction. It maintains a global intrusive list rooted at `FirstTarget`, validates feature-string syntax, and dispatches streamer construction by object format.

The most important function is `Target::createMCObjectStreamer`, which selects COFF/MachO/ELF/Wasm/GOFF/XCOFF/SPIRV/DXContainer streamer creation, then optionally attaches an object target streamer and LFI initialization. `lookupTarget` has two entry points: one resolves explicit `ArchName` first and may rewrite the triple arch, the other resolves by `Triple::ArchType` and rejects ambiguity when multiple registered targets match.

Integration role is factory/registry glue used by higher-level tools like assemblers and compilers. Risks/study notes: registration is explicitly not thread-safe, COFF creation asserts Windows/UEFI-only, and target ambiguity is handled as an error rather than priority selection.
