# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/DSDIRInstructions.td

Source group: `group-006446-b4db90263300`
Grouped report: `Docs/researches/groups/group-006446-b4db90263300_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/DSDIRInstructions.td`
- Purpose: TableGen definitions for LDS/VDS direct-load instructions, with GFX11 `LDSDIR` encoding and GFX12+ `VDSDIR` encoding.
- Encoding classes:
  - `LDSDIRe` defines a 32-bit format with `attrchan`, `attr`, `waitvdst`, and `vdst`,
  - `VDSDIRe` extends that with `waitvsrc` and uses bit 23 for it.
- Helper classes `LDSDIR_getIns` / `VDSDIR_getIns` and `LDSDIR_getAsm` / `VDSDIR_getAsm` switch operand/asm shape based on whether the instruction is “direct” or attribute-based (“param”).
- `DSDIR_Common` centralizes behavior: `LDSDIR = 1`, `mayLoad = 1`, `SchedRW = [WriteLDS]`, uses `[M0, EXEC]`, and emits to `VGPR_32:$vdst`.
- `DSDIR_Pseudo` creates codegen-only pseudos; `DSDIR_Real` turns those into real ISA instructions while copying `SubtargetPredicate`.
- Pseudo op sets are split by generation:
  - GFX11: `LDS_DIRECT_LOAD`, `LDS_PARAM_LOAD`
  - GFX12+ (except 12.50 in the pseudo pattern gate): `DS_DIRECT_LOAD`, `DS_PARAM_LOAD`
- DAG patterns lower `int_amdgcn_lds_direct_load` and `int_amdgcn_lds_param_load` intrinsics directly to these pseudos, with fixed wait arguments in the pattern (`0` and `1` values are visible in the emitted operands).
- Real encodings are emitted by `DSDIR_Real_gfx11` and `DSDIR_Real_gfx12_gfx13`; the latter reuses a generic `multiclass DSDIR_Real<GFXGen Gen, bits<2> op>`.
- `AMDGPUMnemonicAlias` entries map old `lds_*` spellings to new `ds_*` spellings on GFX12+, preserving assembler compatibility across ISA naming changes.
- Risks/study notes:
  - semantics differ subtly by generation because GFX12+ adds `waitvsrc`,
  - the file relies on predeclared `GFX12Gen`/`GFX13Gen` abstractions and operand types like `WaitVDST`, `InterpAttr`, `WaitVMVSrc`,
  - this is a compact file; tracing pseudo -> intrinsic pattern -> real encoding is straightforward and a good entry point for understanding newer AMDGPU instruction-definition style.
