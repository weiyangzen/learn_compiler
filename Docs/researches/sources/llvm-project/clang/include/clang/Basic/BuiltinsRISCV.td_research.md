# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCV.td

Source group: `group-004785-621e512bd5de`
Grouped report: `Docs/researches/groups/group-004785-621e512bd5de_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsRISCV.td`
This is the top-level RISC-V builtin TableGen file. It defines the generic `RISCVBuiltin` wrapper, adds core scalar/crypto/hint builtins, and then composes in vendor/extension-specific subfiles.

Important symbols/configuration:
- Includes `clang/Basic/BuiltinsBase.td`.
- `class RISCVBuiltin<string prototype, string features = ""> : TargetBuiltin`
  - Spelling is auto-prefixed as `__builtin_riscv_<NAME>`.
- Uses attribute grouping heavily: `[NoThrow, Const]`, `[CustomTypeChecking]`, `[NoThrow]`.
- Feature strings map directly to ISA extensions: `zbb`, `zbc`, `zbkc`, `zbkx`, `zbkb`, `zknd`, `zkne`, `zknh`, `zksed`, `zksh`, `zihintntl`, `zihintpause`, plus `32bit`/`64bit`.

Dependencies/integration role:
- Central entry point for RISC-V scalar builtins in TableGen form.
- Pulls in extension-specific databases via:
  - `BuiltinsRISCVXCV.td`
  - `BuiltinsRISCVXAndes.td`
  - `BuiltinsRISCVXMIPS.td`
- Visible builtins are mostly scalar bit-manipulation, crypto, and hint instructions.

Risks:
- Feature expressions combine alternatives (`zbc|zbkc`) and XLEN selectors (`32bit`, `64bit`); exposing the wrong overload on the wrong XLEN is the obvious risk.
- `_Constant unsigned int` parameters encode immediate-style operands in prototypes, but operand-range constraints are not visible here.
- `ntl_load` and `ntl_store` are variadic with `CustomTypeChecking`, so correctness depends on out-of-file sema logic.

Study notes:
- This file is small because it delegates vendor/auxiliary extensions to included subfiles.
- The naming is cleanly grouped by ISA extension chapter; it is easy to map against the RISC-V extension taxonomy.
- Good first read for understanding how modern Clang target builtins are expressed in TableGen.
