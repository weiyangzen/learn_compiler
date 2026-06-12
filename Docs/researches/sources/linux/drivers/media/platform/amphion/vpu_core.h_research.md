# Research: sources/linux/drivers/media/platform/amphion/vpu_core.h

## Purpose

This header exposes the small public core-management API used by the Amphion driver modules. It declares MMIO helpers, coherent DMA helpers, instance lookup, and core state updates without exposing the implementation details in `vpu_core.c`.

## Important APIs/Data Structures

- `csr_writel()` and `csr_readl()` access per-core control/status registers.
- `vpu_alloc_dma()` and `vpu_free_dma()` manage coherent DMA buffers associated with a VPU core device.
- `vpu_core_find_instance()` resolves a firmware instance index to a referenced `struct vpu_inst`.
- `vpu_core_set_state()` changes the software core state and clears hang tracking on deinit.

## Control Flow

- SoC code uses `csr_writel()`/`csr_readl()` to boot and query cores.
- Encoder/decoder front ends and firmware adapters allocate stream, auxiliary, and memory-resource buffers with `vpu_alloc_dma()` and free them with `vpu_free_dma()`.
- Message dispatch calls `vpu_core_find_instance()` when a firmware event names an instance index.
- Debug and recovery paths use `vpu_core_set_state()` after reset or state transitions.

## Dependencies

- Requires `struct vpu_core`, `struct vpu_inst`, `struct vpu_buffer`, and `enum vpu_core_state` from `vpu.h`.
- Implemented by `vpu_core.c`; consumers include `vpu_imx8q.c`, `vpu_msgs.c`, `vdec.c`, `venc.c`, and `vpu_dbg.c`.

## Integration Points

- `vpu_imx8q.c` uses register helpers for platform boot/power control.
- `vpu_msgs.c` uses instance lookup for firmware event routing.
- Codec front ends use DMA helpers for stream buffers, user-data buffers, frame-store memory, and encoder resources.
- Debugfs writes can update core state after software reset.

## Risks

- `vpu_core_find_instance()` returns a referenced instance; callers must pair it with `vpu_inst_put()` after use.
- DMA buffers must have `length` initialized before allocation and must not be double-freed or used after `vpu_free_dma()` clears fields.
- Register helpers perform raw MMIO offset access and rely on callers to supply valid offsets for the active SoC.

## Test/Build Signals

- Build signal: all users include this header for the core helpers rather than duplicating declarations.
- Runtime signal: firmware boot uses CSR helpers, stream/resource allocation succeeds, and message dispatch finds live instances by id.
- Failure signal: leaked instance refs or DMA buffers show up as stuck close/remove paths or persistent debugfs state.
