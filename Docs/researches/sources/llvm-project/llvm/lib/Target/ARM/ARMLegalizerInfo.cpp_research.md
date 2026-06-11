# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.cpp

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMLegalizerInfo.cpp`

Purpose: GlobalISel legalizer policy for ARM. It declares which generic operations are legal, need lowering, require libcalls, or use custom legalization, with special handling for VFP availability, Thumb1, hardware divide, ABI, and FP environment operations.

- Important symbols/configuration: constructor builds legalization tables with `getActionDefinitionsBuilder`; `AEABI()` helper selects ABI-specific behavior; VFP-enabled vs soft-float branches; custom/libcall handling for `G_SREM`/`G_UREM`, `G_FCMP`, `G_CONSTANT`, `G_FCONSTANT`, `G_SET_FPMODE`, `G_RESET_FPMODE`; `setFCmpLibcallsAEABI()` and `setFCmpLibcallsGNU()` populate predicate-to-libcall maps.
- Dependencies: `ARMSubtarget`, `ARMCallLowering`, `LegalizerHelper`, `MachineIRBuilder`, LLVM IR types, `RuntimeLibcallUtil`, ARM constants like `ARM::FPStatusBits` and `ARM::FPReservedBits`.
- Integration role: runs before instruction selection, constraining the generic IR into forms the ARM selector and TableGen patterns can consume. It is the policy source for when floating-point uses hardware VFP versus libcalls and how FP compare libcalls are reconstructed into 1-bit results.
- Risks: support is deliberately limited to 32-bit pointers/scalars and modest FP widths; Thumb1 exits early with essentially no support. `G_FCONSTANT` custom legalization bitcasts to integer constants, so later phases must preserve exact bit-pattern semantics. FP compare reconstruction depends on ABI-specific return-value conventions; wrong libcall mapping would silently miscompile predicates.
- Study notes: first read the constructor’s high-level split: Thumb1, integer core ops, load/store, then hard-float vs soft-float. The custom `legalizeCustom()` cases explain why some generic ops remain “legal” but still need nontrivial rewrites.
