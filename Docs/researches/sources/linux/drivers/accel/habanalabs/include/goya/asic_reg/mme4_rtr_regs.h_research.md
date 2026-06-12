# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme4_rtr_regs.h

## Purpose
This header is the auto-generated register address map for the `MME4_RTR` block. It supplies symbolic offsets for configuring and inspecting the router attached to MME instance 4, covering both high-bandwidth and low-bandwidth traffic management.

## Important APIs/data structures
The exported interface is a flat macro namespace.

- `mmMME4_RTR_HBW_*`: high-bandwidth arbitration, max-weight, and credit registers.
- `mmMME4_RTR_LBW_*`: low-bandwidth arbitration, max-weight, SRAM credit, and related routing registers.
- `mmMME4_RTR_DBG_*`: debug-path arbitration settings.
- `mmMME4_RTR_SPLIT_COEF_0..9`, `SPLIT_CFG`, `SPLIT_RD_*`, `SPLIT_WR_*`: split/rate control parameters.
- `mmMME4_RTR_HBW_RANGE_MASK_*`, `HBW_RANGE_BASE_*`, `LBW_RANGE_MASK_*`, `LBW_RANGE_BASE_*`: programmable traffic classification tables.
- `mmMME4_RTR_RGLTR*`: regulation/throttling control and result registers.
- `mmMME4_RTR_SCRAMB_EN`, `NON_LIN_SCRAMB`: scramble configuration.

## Control flow
The file encodes no control flow directly. Operationally:

1. Driver bring-up code references these addresses.
2. MMIO writes establish arbitration and bandwidth-sharing policy.
3. Range tables determine how requests are bucketed across HBW and LBW paths.
4. Debug or service code reads hit/result registers to validate configuration effects.

## Dependencies
- Underlying Goya RTL for the `MME4_RTR` instance.
- MMIO access helpers elsewhere in the driver.
- External bitfield definitions or hard-coded values in callers, since no shifts/masks are provided here.

## Integration points
- Used by per-instance routing logic in the HabanaLabs Goya driver.
- Schema-matched with the other MME RTR instance headers, enabling shared programming logic with only the register base changed.
- Semantically adjacent to MME execution and queue-management headers, since router setup affects how MME-generated traffic traverses the SoC fabric.

## Risks
- Address-only headers are easy to misuse if field values are packed incorrectly upstream.
- The repeated instance layout can hide wrong-header bugs during review because the symbol families look nearly identical.
- Auto-generated provenance means the correct fix for spec drift is regeneration, not hand maintenance.
- The emitted `WPLIT` symbol suggests generator quirks that downstream code must tolerate.

## Test/build signals
- Compilation checks naming only.
- Functional signals require hardware execution plus observation of saturation, timeout, and range-hit behavior.
- Structural consistency with the parallel RTR headers indicates the file was generated from a shared template and not hand-edited.
