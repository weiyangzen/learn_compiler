# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_cgm_regs.h

## Purpose
This auto-generated header defines the three-register `ROT0_QM_CGM` block. From the naming, it is a compact queue-manager clock-gating or clock-management control/status interface.

## Important APIs/data structures
The file exports only:
- `mmROT0_QM_CGM_CFG`
- `mmROT0_QM_CGM_STS`
- `mmROT0_QM_CGM_CFG1`

There are no structs, enums, or field masks.

## Control flow
No control flow exists in the header. The likely usage pattern is:
1. Write `CFG` or `CFG1` to set clock-management policy.
2. Read `STS` to confirm resulting state.

## Dependencies
- Closely associated with the main QMAN block in `rot0_qm_regs.h`.
- Depends on external documentation or companion mask definitions for field-level interpretation, which are not included in this file.

## Integration points
- Queue-manager bring-up may touch this block to enable or tune clock gating around the rotator QMAN.
- Debug paths may read `STS` when diagnosing a stalled or idle queue manager.

## Risks
- The header is too terse to explain whether `CFG` controls functional clocks, clock gating, or another CGM concept.
- Without field masks, writes are likely opaque whole-word values in consuming code, which raises the chance of magic-number usage.

## Test/build signals
- Build signal: trivial macro-only header with include guards.
- Runtime signal: any effect would appear as QMAN clock-state changes or altered idle behavior seen through surrounding status registers.
