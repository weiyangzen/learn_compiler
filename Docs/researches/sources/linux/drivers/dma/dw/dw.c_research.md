# Research: sources/linux/drivers/dma/dw/dw.c

## Purpose
- Supplies the generic DesignWare AHB DMAC backend hooks that customize the shared core for standard DW DMAC hardware.
- Binds hardware-specific channel initialization, suspend/resume behavior, block-size conversion, burst encoding, and device naming into `do_dma_probe()`.

## Important APIs/Data Structures
- Backend hook implementations include `dw_dma_initialize_chan()`, `dw_dma_suspend_chan()`, `dw_dma_resume_chan()`, `dw_dma_prepare_ctllo()`, `dw_dma_bytes2block()`, and `dw_dma_block2bytes()`.
- Device-level helpers `dw_dma_set_device_name()`, `dw_dma_disable()`, and `dw_dma_enable()` populate top-level `struct dw_dma` operations.
- Public transport-facing entry points are `dw_dma_probe()` and `dw_dma_remove()`.

## Control Flow
- `dw_dma_probe()` allocates `struct dw_dma`, fills its channel and device function pointers for the generic hardware variant, stores it in `chip->dw`, and delegates the rest of initialization to `do_dma_probe()`.
- Channel initialization programs CFG low/high fields based on direction, handshake polarity, peripheral IDs, and protection control.
- Suspend/resume helpers simply set or clear the channel suspend bit, while control-word preparation encodes master selection and maxburst settings for slave directions.
- `dw_dma_remove()` is a thin wrapper around the common `do_dma_remove()` path.

## Dependencies
- Depends on the shared core in `core.c`, private declarations in `internal.h`, and register field macros from `regs.h`.
- Uses platform data (`protctl`, master IDs, burst settings) parsed or supplied by the transport layer.

## Integration Points
- Referenced by the default `dw_dma_chip_pdata` in `internal.h`, making it the standard backend for most DW DMAC platform and PCI devices.
- Provides the hardware-policy layer that the common core calls whenever it needs to initialize channels or compute transfer register values.

## Risks
- Although smaller than the shared core, mistakes in control-word preparation or channel config directly affect all generic DW DMAC transfers.
- The backend assumes simple suspend/resume semantics; hardware variants requiring drain or extra side effects must not reuse it blindly.

## Test/Build Signals
- Build success ensures the backend still matches the function-pointer contract consumed by `core.c`.
- Runtime validation comes from successful probe and basic slave-transfer operation on generic DW DMAC hardware.
