# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXCV.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCVXCV.td`
This file defines CORE-V (`cv`) RISC-V extension builtins.

Important symbols/configuration:
- `class RISCVXCVBuiltin` prefixes spellings as `__builtin_riscv_cv_<NAME>`.
- All visible builtins are under `xcvalu` and marked `[NoThrow, Const]`.
- Exposed operations include signed/unsigned comparisons, sign/zero extension helpers, clipping, and add/sub with narrow/rounded variants (`addN`, `addRN`, `subN`, `subRN`, etc.).

Dependencies/integration role:
- Included by `BuiltinsRISCV.td`.
- Provides a compact vendor-extension surface without its own extra includes or custom checking.

Risks:
- Overload families are close in name and differ only by signedness or rounding suffixes, so prototype drift is plausible.
- All results use plain C integer types; if backend semantics depend on saturation or narrowing details, those constraints are not visible here.

Study notes:
- This is a straightforward extension file: one class, one feature block, one family of ALU helpers.
- Easier to reason about than the Andes file because there are no mixed feature namespaces.
