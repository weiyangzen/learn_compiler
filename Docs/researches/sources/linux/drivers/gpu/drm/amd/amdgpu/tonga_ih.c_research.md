# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/tonga_ih.c

## Purpose
`tonga_ih.c` implements the VI/Tonga interrupt handler (IH) IP block. It initializes the GPU-written interrupt ring, handles read/write pointers, decodes interrupt vectors, provides soft-reset hooks, and exports `tonga_ih_ip_block`.

## Important APIs/Data Structures
The exported `tonga_ih_ip_block` points to `tonga_ih_ip_funcs`. The file installs `tonga_ih_funcs` into `adev->irq.ih_funcs`, with `get_wptr`, `decode_iv`, and `set_rptr`. Important routines include `tonga_ih_irq_init()`, `tonga_ih_irq_disable()`, `tonga_ih_get_wptr()`, `tonga_ih_decode_iv()`, `tonga_ih_set_rptr()`, and lifecycle callbacks from early init through soft reset.

## Control Flow
Early init adds the IRQ domain and installs IH callbacks. Software init allocates the hardware IH ring and software IH ring, enables doorbell use, and initializes IRQ software state. Hardware init disables interrupts, programs IH control registers, ring base, writeback pointer address, rptr/wptr, optional doorbell rptr, enables PCI bus mastering, and enables interrupts. Interrupt processing gets the write pointer from writeback memory, handles overflow by advancing `rptr`, decodes 16-byte IV entries, and writes the read pointer through doorbell or MMIO.

## Dependencies
The file depends on AMDGPU IRQ/IH core, PCI helpers, VI OSS/BIF register definitions, doorbell writes, endian helpers, and device fields such as dummy page address, usec timeout, and doorbell index.

## Integration Points
The AMDGPU IP framework calls the lifecycle functions. The generic IRQ processing path uses `adev->irq.ih_funcs`. Soft reset integrates with SRBM status/reset registers. Doorbell setup depends on common ASIC doorbell index initialization.

## Risks
IH ring overflow handling intentionally skips to `(wptr + 16) & ptr_mask`, which may drop vectors while recovering. Doorbell and writeback pointer programming must match ring memory allocation and endian assumptions. `tonga_ih_sw_init()` does not unwind the first ring allocation if the soft ring init fails in this file. Soft reset depends on `SRBM_STATUS__IH_BUSY_MASK` accurately reflecting IH state.

## Test/Build Signals
Build validation requires VI register symbols and AMDGPU IH APIs. Runtime signals include successful IRQ domain creation, IH ring allocation, interrupt enable/disable, valid IV decoding, overflow warnings only under stress, idle wait completion, and suspend/resume restoring IH operation.
