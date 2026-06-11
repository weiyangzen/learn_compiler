# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMPredicates.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMPredicates.td`
- Purpose: TableGen predicate catalog for ARM instruction selection, assembly matching, and per-function codegen decisions.
- Important symbols: architecture/version gates (`HasV4T` through `HasV8_7a`), feature gates (`HasNEON`, `HasCrypto`, `HasPACBTI`, `HasBF16`, `HasSB`, `HasCLRBHB`), mode/OS gates (`IsThumb`, `IsARM`, `IsMClass`, `IsWindows`, `IsMachO`), and per-function predicates under `RecomputePerFunction` (`UseMovt*`, `UseFPVMLx`, `SLSBLRMitigation`, endianness, `SignRetAddr`).
- Dependencies: almost every predicate delegates to `ARMSubtarget`, some also use `TM.Options`, `MachineFunction`, `ARMFunctionInfo`, and feature defs such as `FeatureVFP2_SP`, `ModeThumb`, `FeaturePACBTI`.
- Integration role: these names are the glue used by other `.td` files to enable/disable instructions, drive assembler diagnostics via `AssemblerPredicate`, and specialize scheduling/selection on function-local state.
- Risks and study notes: there are intentionally hardcoded predicates (`HasVirtualization : Predicate<"false">`, `UseNegativeImmediates : Predicate<"false">`) whose behavior comes only from assembler predicates or later plumbing; `RecomputePerFunction = 1` matters because some decisions depend on function attributes rather than the global subtarget.
