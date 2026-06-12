# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_kdma_kdma_cgm_regs.h

## Purpose
This small header maps the `ARC_FARM_KDMA_KDMA_CGM` register bank, which appears to be the clock-gating or clock-generation management surface for the ARC farm KDMA engine.

## Important APIs/data structures
- `mmARC_FARM_KDMA_KDMA_CGM_CFG`
- `mmARC_FARM_KDMA_KDMA_CGM_STS`
- `mmARC_FARM_KDMA_KDMA_CGM_CFG1`

## Control flow
Likely runtime flow is:
1. Program `CFG` and `CFG1` during power-up or low-power transitions.
2. Poll `STS` to confirm the desired clock-management state.

## Dependencies
- No companion mask header is listed in the work item, so field-level meaning must be derived elsewhere.
- Consumed by low-level power, reset, or bring-up code for the KDMA block.

## Integration points
- Device initialization and suspend/resume code.
- Debugging when KDMA appears inaccessible because the clock domain is gated.

## Risks
- With only three registers and no field definitions in-scope, misuse risk is high if callers guess field meanings.
- CGM state often gates visibility of the larger register bank, so incorrect programming can cascade into false negatives elsewhere.

## Test/build signals
- Build signal: compile-time only.
- Runtime signal: successful access to neighboring KDMA registers after CGM setup is the practical validation.
- Power-management tests should observe expected `STS` transitions.
