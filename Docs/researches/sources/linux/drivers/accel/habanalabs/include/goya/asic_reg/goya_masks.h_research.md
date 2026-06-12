# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/goya_masks.h

## Purpose
This header defines hand-written convenience masks and aliases for the Goya platform. Unlike the auto-generated bitfield files, it packages common enable/stop/reset/idle combinations into reusable macros and exposes a small amount of interrupt-field decoding metadata.

## Important APIs/data structures
Notable macros include `QMAN_DMA_ENABLE`, `QMAN_DMA_FULLY_TRUSTED`, `QMAN_DMA_PARTLY_TRUSTED`, `QMAN_DMA_STOP`, `QMAN_DMA_IS_STOPPED`, `QMAN_DMA_ERR_MSG_EN`, the analogous MME and TPC helpers, reset masks such as `DMA_MME_TPC_RESET` and `RESET_ALL`, CA53 reset-control helpers, HBW/LBW IRQ field masks and shifts, and idle masks for DMA/TPC/MME queue and execution blocks. There are also alias definitions that map repeated instance shifts back to a canonical instance-0 definition.

## Control flow
The file supports higher-level driver control flow: bring blocks up, stop them, arm error reporting, assert/deassert resets, and test whether major execution units are idle. Instead of constructing these values register-field by register-field, driver code can use the bundled masks directly.

## Dependencies
`goya_masks.h` includes `goya_regs.h`, then builds on the underlying auto-generated mask headers it transitively pulls in. In this subset it depends particularly on `dma_qm_0_masks.h`, `dma_macro_masks.h`, `dma_nrtr_masks.h`, `mme1_rtr_masks.h`, and the broader register/mask ecosystem named by `goya_regs.h`.

## Integration points
This file is the glue layer between raw register metadata and higher-level device-management code. It standardizes how DMA QMAN instances are enabled or stopped and provides the platform-wide reset and idle-test vocabulary likely used during bring-up, suspend, reset recovery, and debug collection.

## Risks
Because these are composite masks, they can hide assumptions. For example, the DMA helpers are built from instance-0 bit positions and then reused across instances by aliasing, so any hardware divergence would invalidate that shortcut. Broad reset macros are also inherently risky because they bundle many units into one write value.

## Test/build signals
Strong build signals are that this header compiles only if the underlying generated headers expose the expected shift/mask names. Runtime signals are indirect but important: if these helpers are correct, block bring-up and drain logic should converge cleanly and idle checks should agree with lower-level status registers.
