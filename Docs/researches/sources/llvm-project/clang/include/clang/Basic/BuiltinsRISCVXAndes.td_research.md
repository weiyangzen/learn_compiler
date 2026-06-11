# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXAndes.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXAndes.td`
This subfile defines Andes-specific RISC-V builtins under a separate spelling namespace.

Important symbols/configuration:
- `class RISCVXAndesBuiltin` prefixes spellings as `__builtin_riscv_nds_<NAME>`.
- Two feature areas are visible:
  - `xandesperf` with 32-bit and 64-bit variants of `ffb`, `ffzmism`, `ffmism`, `flmism`
  - `xandesbfhcvt` with bf16/float conversions

Dependencies/integration role:
- Included from `BuiltinsRISCV.td`; it depends on `TargetBuiltin` via the already-included base definitions.
- Extends the generic RISC-V builtin surface with vendor-prefixed Andes intrinsics.

Risks:
- Namespace split from core `__builtin_riscv_` builtins means frontend users need the right spelling family.
- The perf intrinsics differ only by suffix and XLEN; wrong-width exposure would be easy to miss.
- BF16 support is narrow and likely sensitive to backend/type support.

Study notes:
- Small file, easy to audit fully.
- The link in the comment to Andes intrinsic docs indicates this file is likely a direct transcription layer from vendor documentation.
