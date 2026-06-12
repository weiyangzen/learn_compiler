# Research: sources/linux/arch/xtensa/variants/test_kc705_hifi/include/variant/tie-asm.h

## Purpose
This header supplies Xtensa assembler-side save/restore macros for the `test_kc705_hifi` variant's optional state and TIE coprocessor state. It is generated HAL glue: assembly code can include these macros to preserve non-core registers across exceptions, context switches, or other low-level save-area protocols.

## Important APIs/Data Structures
- `XTHAL_SAS_*` bitmask macros classify state by origin (`OPT` vs `TIE`), compiler visibility (`CC` vs `NOCC`), and ABI role (`CALR`, `CALE`, `GLOB`).
- `xchal_ncp_store` / `xchal_ncp_load` save and restore non-coprocessor state such as `THREADPTR`, `ACCLO`, `ACCHI`, `M0..M3`, `BR`, and `SCOMPARE1`.
- `xchal_cp1_store` / `xchal_cp1_load` alias the `AudioEngineLX` coprocessor save area and serialize user registers (`AE_*`) plus wide register files (`aed0..aed15`, `u0..u3`).
- `XCHAL_NCP_NUM_ATMPS`, `XCHAL_CP1_NUM_ATMPS`, and `XCHAL_SA_NUM_ATMPS` document scratch-register requirements for macro callers.

## Control Flow
The file is declarative but each macro contains conditional assembly flow:
- `xchal_ncp_store/load` starts with `xchal_sa_start`, aligns the save area with `xchal_sa_align`, then conditionally emits register moves based on `select` and `alloc` masks.
- The non-coprocessor path advances `.Lxchal_ofs_` as each state block is emitted or skipped.
- The `AudioEngineLX` path stores a fixed register sequence, stepping the pointer twice with `addi` to cover the full 184-byte save area.
- Unconfigured coprocessors end with empty stub macros so common save/restore code can invoke all CP IDs without variant-specific `#ifdef`s.

## Dependencies
- Assumes assembler support for Xtensa/Tensilica instructions and helper macros such as `xchal_sa_start` and `xchal_sa_align`, defined elsewhere in the Xtensa HAL include stack.
- Depends on the register inventory and save-area sizes described by the paired `tie.h`.
- Uses architecture-specific register names like `THREADPTR`, `AE_OVF_SAR`, `aed*`, and `u*`.

## Integration Points
- Consumed by low-level Xtensa context-switch, exception, or coprocessor-management assembly.
- Must stay consistent with the `XCHAL_CP1_SA_SIZE`, `XCHAL_NCP_SA_SIZE`, and register lists in `sources/linux/arch/xtensa/variants/test_kc705_hifi/include/variant/tie.h`.
- The `select`/`alloc` masking contract lets shared save-area code compose this variant with other save-area producers.

## Risks
- Save-area corruption is easy if callers violate the documented alignment or fail to reserve the full 240-byte total state area.
- The macro logic relies on manual offset bookkeeping through assembler symbols; any mismatch between emitted instructions and offsets would silently corrupt restore state.
- This file is variant-specific and not portable across other Xtensa cores even when they also expose `AudioEngineLX`.

## Test/Build Signals
- There are no runtime tests here; correctness is primarily signaled by successful assembly of code that references these macros.
- Build breakage would likely appear as unknown Xtensa register/instruction names or save-area protocol mismatches in architecture assembly.
- Consistency should be checked against the paired `tie.h` constants, especially CP1 save size `184` and total save size `240`.
