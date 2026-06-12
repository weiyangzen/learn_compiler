# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_regs.h

## Purpose
This header defines the register offsets for the DMA router/interconnect block. It describes the programmable control plane that arbitrates DMA traffic and steers it through split policies, address windows, regulator logic, and scrambling controls.

## Important APIs/data structures
The public surface is the `mmDMA_NRTR_*` register set. Major regions are HBW and LBW max-credit registers, directional debug arbitration registers plus per-direction maximum-credit registers, ten split coefficients, split configuration and read/write rate-limit controls, HBW and LBW range-hit/mask/base arrays, `RGLTR` plus read/write results, and the tail `SCRAMB_EN` and `NON_LIN_SCRAMB` controls.

## Control flow
The implied programming sequence is: set credits, program arbitration policy, tune split coefficients and rate-limit values, establish HBW/LBW address windows, optionally trigger regulator reads/writes through `RGLTR`, and enable scrambling if needed. Operational feedback comes from hit indicators and regulator result registers rather than a single top-level status register.

## Dependencies
Field-level programming depends on `dma_nrtr_masks.h`. The block is named in `goya_blocks.h` as `mmDMA_NRTR_BASE` with a `DMA_NRTR_MAX_OFFSET` of `0x608`, which matches the presence of `SCRAMB_EN` at `0x1C0600` and `NON_LIN_SCRAMB` at `0x1C0604`.

## Integration points
This router sits between DMA producers/consumers and the larger on-chip fabric. It therefore integrates logically with DMA QMAN instances, DMA channel engines, the DMA macro’s address-window policy, and higher-level platform aggregation through `goya_regs.h`.

## Risks
The register layout is broad and partly sparse, so software that assumes dense arrays can overrun or misindex groups. The coexistence of debug arbitration, split policy, regulator control, and scrambling in one block means unrelated features can interfere if a driver treats the router as a single-purpose unit. The typo-like `WPLIT` register name must also be preserved exactly in code.

## Test/build signals
Compile-time signals are successful references through `goya_regs.h`. Runtime signals come from `HBW_RANGE_HIT`, `LBW_RANGE_HIT`, regulator result registers, and readback of programmed split/credit settings. Failures here would normally manifest as traffic imbalance, ordering issues, or unexpected address-range routing.
