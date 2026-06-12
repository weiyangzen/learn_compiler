# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn35/dcn35_dccg.h

## Purpose
This header defines DCN 3.5 DCCG register and field tables and declares the public DCN 3.5 DCCG functions. It extends DCN 3.14 with DPP clock control, additional gate-disable registers, global fine-grain clock-gating replication, SYMCLK enable registers, and PSP symbol-clock control.

## Important APIs and Data Structures
- `DCCG_REG_LIST_DCN35()` extends `DCCG_REG_LIST_DCN314()` with `DPPCLK_CTRL`, `DCCG_GATE_DISABLE_CNTL4/5/6`, `DCCG_GLOBAL_FGCG_REP_CNTL`, `SYMCLK[A-E]_CLOCK_ENABLE`, and `SYMCLK_PSP_CNTL`.
- `DCCG_MASK_SH_LIST_DCN35(mask_sh)` defines fields for DPPCLK enable/root gates, PHY symbol clocks using `*_EN` and `*_SRC_SEL`, DP/HDMI stream clocks, DSC enable and DTO parameters, SYMCLK32 controls, OTG pixel controls, DTBCLK_P gates, SYMCLK FE/BE source and enable fields, root clock gate controls, DISPCLK frequency-change controls, and FIFO error-detection controls.
- Public prototypes include `dccg35_create()`, init, DIO FIFO resync, DPP DTO update, global FGC control, root gate disable control, DP stream root gating, DPP root control, SYMCLK32 SE disable, DSC clock control, and SYMCLK SE control.

## Control Flow
As a header, it controls compile-time register-map construction. The implementation's switch-heavy hardware programming depends on every referenced field being present in the generated `dccg_shift` and `dccg_mask` tables.

## Dependencies
It includes `dcn314/dcn314_dccg.h`, inheriting DCN 3.14 register definitions, types, and DCN 3.1 declarations. It depends on generated register headers for the newer DCN 3.5 gate, DPP, SYMCLK, DSC, and DISPCLK fields.

## Integration Points
DCN 3.5 resource code uses this header to build DCCG register tables passed into `dccg35_create()`. DCN 4.2 includes or reuses DCN 3.5 public functions and fields, making this header part of a wider variant inheritance chain.

## Risks
The field list is long and has duplicated entries for several fields, increasing copy-paste drift risk. Some prototypes are declared without matching definitions in the listed C file, such as `dccg35_set_hdmistreamclk_root_clock_gating()`, so external references would require another file or fail to link. Inverted gate-disable field semantics make naming errors costly.

## Test and Build Signals
The primary signal is successful DCN 3.5 compilation with generated register definitions. Runtime validation should cover DPP root gating, DP stream root gating, SYMCLK FE/BE routing, SYMCLK32 routing, DSC enable/disable, FIFO error detection fields, and global fine-grain clock-gating controls.
