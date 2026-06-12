# Research: sources/linux/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie-asm.h

## Purpose
This header provides assembly macros for saving and restoring the `test_mmuhifi_c3` core's optional state and `AudioEngineLX` TIE coprocessor state. It is the assembler-side counterpart to the variant's register metadata and is meant for low-level context management.

## Important APIs/Data Structures
- Classification macros: `XTHAL_SAS_TIE`, `XTHAL_SAS_OPT`, `XTHAL_SAS_NOCC`, `XTHAL_SAS_CC`, `XTHAL_SAS_CALR`, `XTHAL_SAS_CALE`, `XTHAL_SAS_GLOB`, and `XTHAL_SAS_ALL`.
- `xchal_ncp_store` / `xchal_ncp_load` serialize `BR`, `SCOMPARE1`, and `THREADPTR`.
- `xchal_cp1_store` / `xchal_cp1_load` implement the `AudioEngineLX` save area using `AE_SP24X2S.I`, `AE_SQ56S.I`, `AE_LP24X2.I`, and `AE_LQ56.I` instructions.
- Stub `xchal_cp0..cp7_{store,load}` macros keep generic coprocessor-save call sites uniform.

## Control Flow
The macros embed conditional assembly rather than C control flow:
- `xchal_ncp_store/load` iterates through optional state categories based on the `select` mask and advances `.Lxchal_ofs_` for each emitted block.
- `xchal_cp1_store/load` emits a single contiguous save/restore sequence for four user registers, eight `aep*` registers, and four `aeq*` registers, with pointer adjustment in the middle.
- Empty coprocessor macros terminate unused CP IDs without side effects.

## Dependencies
- Requires Xtensa assembler support, the save-area helper macros (`xchal_sa_start`, `xchal_sa_align`), and the AudioEngine instruction set enabled for this core.
- Must remain aligned with `sources/linux/arch/xtensa/variants/test_mmuhifi_c3/include/variant/tie.h`, especially its 112-byte CP1 save area and 12-byte NCP save area.
- Consumed only by low-level architecture code; ordinary C code should not include it directly.

## Integration Points
- Used by exception handlers, context-switch code, or coprocessor management that needs to preserve BFQ? No; this file is purely Xtensa CPU state handling, unrelated to block code.
- The alias `xchal_cp_AudioEngineLX_store/load` gives higher-level save code a stable logical coprocessor name.
- The scratch-register count macros document the calling convention expected by shared save-area orchestration code.

## Risks
- Pointer alignment and offset accounting are manual and therefore fragile.
- Save/restore order must match the metadata in `tie.h`; otherwise restored state will be scrambled.
- Because the file uses specialized HiFi instructions, assembling it for the wrong core variant would fail or misbehave.

## Test/Build Signals
- Successful assembly of Xtensa low-level code that references these macros is the first validation signal.
- Runtime confidence comes from stable context switching and exception return on hardware that exercises `AudioEngineLX`.
- Cross-checking the emitted save order against `XCHAL_CP1_SA_LIST` in the paired `tie.h` is the main static sanity check available from these sources.
