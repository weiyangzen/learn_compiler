# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_nrtr_masks.h

## Purpose
This header defines bitfield metadata for the DMA network/router block (`DMA_NRTR`). It covers arbitration, credit limits, split-routing policy, address-window matching, regulator controls, and scrambling features.

## Important APIs/data structures
The file exports `DMA_NRTR_*_SHIFT` and `DMA_NRTR_*_MASK` macros. Important structures include HBW/LBW max-credit registers split into write-request, write-response, read-request, and read-response lanes; directional debug arbitration fields for east/west/north/south/local traffic; split coefficients and split configuration flags; HBW and LBW range-hit/mask/base fields; regulator enable/result bits; and `SCRAMB_EN` plus `NON_LIN_SCRAMB`.

## Control flow
These macros support a staged configuration flow. Software composes arbitration priorities and credits, then sets split coefficients and rate-limit parameters, then programs address-range filters, and finally uses regulator/scrambler controls when those modes are required. The file also defines result fields that imply software can trigger regulator tests and read their outcomes back.

## Dependencies
The masks are paired with register offsets from `dma_nrtr_regs.h`. They are included transitively through `goya_regs.h`. Unlike `goya_masks.h`, this file stays at the raw-field level and does not provide combined convenience values.

## Integration points
The DMA router is a fabric-facing companion to the DMA channels and DMA macro block. It integrates with address-window policy in `dma_macro_*`, with queue-managed DMA traffic from `dma_qm_*`, and with the global block map in `goya_blocks.h`, where the router appears as its own section with a 0x608-byte register span.

## Risks
There is significant semantic density in this file: many fields are direction-sensitive and similarly named, which makes wrong-lane programming easy. Split configuration bits such as strong ordering, default mesh selection, and rate-limit enables can materially alter DMA behavior, so a mismatched shift/mask pair could create subtle performance or ordering bugs.

## Test/build signals
Build signals are successful macro expansion in register-value composition code. Runtime signals are exposed by range-hit, regulator result, and readback-capable arbitration or split registers. Because the file is pure metadata, misconfiguration usually appears only when traffic exercises the corresponding router path.
