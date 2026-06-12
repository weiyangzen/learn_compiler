# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_edma0_qm_cgm_regs.h

## Purpose
This header maps the three-register clock/clock-gating management surface for `DCORE0_EDMA0_QM`.

## Important APIs/data structures
- `mmDCORE0_EDMA0_QM_CGM_CFG`
- `mmDCORE0_EDMA0_QM_CGM_STS`
- `mmDCORE0_EDMA0_QM_CGM_CFG1`

## Control flow
The expected use is to program queue-manager clock behavior during initialization or low-power transitions and verify the result through `STS`.

## Dependencies
- No field-level mask header is included in the work item.
- Used by low-level power-management or reset flows around EDMA0 QM.

## Integration points
- Queue-manager bring-up and suspend/resume.
- Debugging inaccessible or clock-gated QM state.

## Risks
- Field semantics are out of scope here, so callers must not infer them from names alone.
- Misprogrammed CGM state can make the main QM bank appear broken.

## Test/build signals
- Build signal: compile-time only.
- Runtime signal: successful subsequent access to `dcore0_edma0_qm_regs.h` state and expected `STS` values.
