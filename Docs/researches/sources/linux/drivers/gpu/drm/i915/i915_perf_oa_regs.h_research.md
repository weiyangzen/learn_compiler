# Research: sources/linux/drivers/gpu/drm/i915/i915_perf_oa_regs.h

## Purpose
`i915_perf_oa_regs.h` centralizes MMIO register definitions and bit fields for Intel OA/OAR/OAG/OAM performance counter units. It gives `i915_perf.c` named register addresses and masks for programming buffers, controls, status, debug behavior, triggers, and counter registers across platform generations.

## Important APIs/data structures
- Gen7/Gen8 definitions cover `GEN7_OACONTROL`, `GEN8_OACONTROL`, `GEN8_OACTXCONTROL`, `GEN7_OABUFFER`, `GEN8_OABUFFER`, `GEN7_OASTATUS*`, `GEN8_OASTATUS`, `GEN8_OAHEADPTR`, and `GEN8_OATAILPTR`.
- Common buffer sizing macros define OA buffer size encodings from 128K through 16M.
- Gen12 OAR/OAG definitions include OAR control/status registers, OAG head/tail/buffer/context-control/control/debug/status registers, and `GDT_CHICKEN_BITS`.
- Gen12 OAM definitions provide register offsets, masks, `GEN12_OAM_*` address macros parameterized by base, trigger ranges, CEC ranges, and B-counter addressing.
- Bit masks identify enable bits, report format shifts, timer period fields, memory select bits, overflow/lost status bits, and debug options such as disabling context switch reports.

## Control flow
- This header has no executable control flow. Its macros are consumed by `i915_perf.c` when initializing OA register groups, programming buffers and controls, reading status/tail pointers, and validating dynamic metric-register lists.
- Parameterized OAM macros let the caller generate MMIO registers for a selected OAM base address.

## Dependencies
- Includes `i915_reg_defs.h` for `_MMIO`, `REG_BIT`, and register wrapper types.
- Encodes platform-specific hardware knowledge used by the i915 perf OA implementation.

## Integration points
- `i915_perf.c` includes this file and maps these macros into `struct i915_perf_regs` instances for OAG and OAM groups.
- Dynamic OA config validation in `i915_perf.c` uses address ranges that correspond to trigger, report trigger, CEC, and B-counter definitions here.
- Buffer read paths use head/tail masks and status bits to decide how to advance the circular OA buffer and report lost data.

## Risks
- Incorrect offsets or masks can program the wrong MMIO register, corrupt OA capture, or affect unrelated GPU behavior.
- Generation-specific differences are dense; reusing Gen8 masks for Gen12/OAM paths or vice versa can silently break buffer handling.
- Address macros require the caller to pass a valid OAM base. There is no validation in this header.

## Test/build signals
- Build validation catches missing register wrapper dependencies and macro syntax errors.
- Functional validation comes from OA stream open/read tests on Gen7, Gen8-11, Gen12 OAG/OAR, and MTL OAM-capable hardware.
- Error/status tests should verify overflow and report-lost bits result in the expected perf records.
