# Research: sources/linux/arch/xtensa/variants/test_kc705_hifi/include/variant/tie.h

## Purpose
This header describes the `test_kc705_hifi` Xtensa variant's TIE and optional-register configuration in C-preprocessor form. It tells the HAL and any generated save-area consumers which coprocessors exist, how large their save areas are, and exactly which registers participate in non-core state preservation.

## Important APIs/Data Structures
- Coprocessor inventory macros: `XCHAL_CP_NUM`, `XCHAL_CP_MASK`, `XCHAL_CP1_*` for `AudioEngineLX`, and `XCHAL_CP7_*` for `XTIOP`.
- Save-area sizing macros: `XCHAL_NCP_SA_SIZE`, `XCHAL_TOTAL_SA_SIZE`, and corresponding alignment values.
- Register-list expansion macros: `XCHAL_NCP_SA_LIST(s)` and `XCHAL_CP1_SA_LIST(s)` drive caller-defined `XCHAL_SA_REG(...)` expansion.
- FLIX instruction-length tables: `XCHAL_OP0_FORMAT_LENGTHS` and `XCHAL_BYTE0_FORMAT_LENGTHS`.

## Control Flow
The file has no executable control flow; its main behavior is macro expansion:
- Callers define `XCHAL_SA_REG` and expand `XCHAL_*_SA_LIST(s)` to generate tables, structs, or debug metadata.
- The non-coprocessor list enumerates optional state such as `threadptr`, MAC16-related special registers, `br`, and `scompare1`.
- The CP1 list enumerates `AudioEngineLX` user registers and 64-bit register files in a precise order that should match assembler save/restore code.
- Empty `XCHAL_CPn_SA_LIST` macros for unassigned coprocessors keep generic iteration logic simple.

## Dependencies
- Intended to pair with `tie-asm.h`, which implements the save/restore mechanics implied by these tables.
- Requires Xtensa HAL consumers to understand the `XCHAL_SA_REG` calling convention.
- Encodes processor-generator output specific to this variant; upstream generic code should treat it as generated data rather than handwritten policy.

## Integration Points
- Used by Xtensa HAL code, debuggers, context-switch support, and any tooling that needs register metadata or state-save sizing.
- `XCHAL_CP1_SA_SIZE` (`184`) and `XCHAL_NCP_SA_SIZE` (`36`) must match the emitted layout in the assembler macros.
- The FLIX length tables feed instruction-decoding helpers that need byte lengths without hardcoding this core's instruction mix.

## Risks
- Any divergence from `tie-asm.h` would create hard-to-debug save/restore corruption.
- Consumers that assume contiguous or standard Xtensa register layouts may mishandle the TIE-specific `aed*` and `u*` regfiles.
- Because these are generated constants, hand edits are high-risk and can desynchronize downstream tooling.

## Test/Build Signals
- Build-time success depends on consumers being able to expand `XCHAL_*_SA_LIST` with a compatible `XCHAL_SA_REG` macro.
- The most meaningful validation signal is consistency with assembler save-area code and any Xtensa HAL table generation that uses these definitions.
- No standalone tests are present in the file; failures would typically surface as compile-time table mismatches or runtime context corruption on this core.
