# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vdsc_regs.h

## Purpose

`intel_vdsc_regs.h` defines MMIO register addresses and bitfield helpers for Intel display stream splitter, joiner, and DSC picture parameter/rate-control programming. It is the register contract consumed by `intel_vdsc.c`.

## Important APIs/Data Structures

- DSS control registers: `DSS_CTL1`, `DSS_CTL2`, `ICL_PIPE_DSS_CTL1(pipe)`, and `ICL_PIPE_DSS_CTL2(pipe)`.
- Joiner and splitter bits include `JOINER_ENABLE`, `BIG_JOINER_ENABLE`, `PRIMARY_BIG_JOINER_ENABLE`, `ULTRA_JOINER_ENABLE`, `PRIMARY_ULTRA_JOINER_ENABLE`, `UNCOMPRESSED_JOINER_PRIMARY`, and `UNCOMPRESSED_JOINER_SECONDARY`.
- VDSC engine bits include `VDSC0_ENABLE`, `VDSC1_ENABLE`, `VDSC2_ENABLE`, and `SMALL_JOINER_CONFIG_3_ENGINES`.
- PPS register selectors include `DSCA_PPS()`, `DSCC_PPS()`, `ICL_DSC0_PPS()`, `ICL_DSC1_PPS()`, and `BMG_DSC2_PPS()`.
- PPS field macros cover DSC PPS 0-10 and 16-18, including BPC, BPP, picture/slice dimensions, offsets, RC model, native 420/422, and second-line fields.
- Rate-control register families include `*_RC_BUF_THRESH_*` and `*_RC_RANGE_PARAMETERS_*`, with packing shifts `RC_BPG_OFFSET_SHIFT`, `RC_MAX_QP_SHIFT`, and `RC_MIN_QP_SHIFT`.

## Control Flow

There is no executable flow. The macros encode address-selection flow through `_MMIO_PIPE()`, `_MMIO_TRANS*()`, and pipe-relative address helpers. The implementation chooses one or more DSC register instances and then uses these macros to write identical PPS and RC data to each active engine.

## Dependencies

The file depends on `intel_display_reg_defs.h` for MMIO wrappers, register bit helpers, field-prep macros, pipe selection helpers, and display register typing. It assumes pipe numbering compatible with the pipe-B/pipe-C relative register blocks used by ICL-style DSC.

## Integration Points

`intel_vdsc.c` consumes nearly every family in this file to program PPS, RC buffer thresholds, RC range parameters, SU update parameters, and DSS enable bits. Joiner code and state readout depend on the same bit definitions for symmetric write/read behavior.

## Risks

Address macros for pipe DSC subtract `PIPE_B`, so callers must not use them for unsupported pipe A cases unless the platform explicitly provides those registers. PPS indices have a non-linear legacy `DSCA_PPS()`/`DSCC_PPS()` layout for PPS >= 12, while ICL pipe macros use linear offsets. Third-engine `BMG_DSC2_PPS()` support is limited by implementation-side array sizes and warnings. Field masks must match hardware width because values are packed without separate range validation here.

## Test/Build Signals

Build catches missing register helpers or bad macro syntax. Runtime confidence comes from DSC modes that program one, two, and three VDSC engines, read PPS values back consistently, enable small/big/ultra joiner modes, and exercise MTL+ native 420 PPS 17/18 fields and LNL SU parameter registers.
