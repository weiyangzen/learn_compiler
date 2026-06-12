# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/iceland_ih.c

## Purpose
This file implements the Iceland/VI interrupt handler (IH) IP block. It programs the interrupt ring buffer, decodes interrupt vectors, manages read/write pointers and overflow recovery, initializes AMDGPU IRQ software state, and exposes lifecycle callbacks through an `amdgpu_ip_block_version`.

## Important APIs/Data Structures
The exported descriptor is `iceland_ih_ip_block`, using `iceland_ih_ip_funcs`. The IP table provides early/software/hardware init and fini, suspend/resume, idle/wait, soft reset, and no-op clock/power gating hooks. The `amdgpu_ih_funcs` table supplies `get_wptr`, `decode_iv`, and `set_rptr` and is installed into `adev->irq.ih_funcs`. Core data structures are `struct amdgpu_ih_ring`, `struct amdgpu_iv_entry`, and the `adev->irq` state containing hardware and software IH rings.

## Control Flow
Early init adds an IRQ domain and installs IH decode functions. Software init allocates a 64 KiB hardware IH ring, allocates the software IH ring, and initializes generic AMDGPU IRQ state. Hardware init disables interrupts, configures dummy-page interrupt control, sets the IH ring GPU base, ring size, overflow handling, write-pointer writeback address, read/write pointers, MC VMID, MSI rearm behavior, enables PCI bus mastering, enables the IH ring, and marks the soft ring enabled when present.

During interrupt processing, common AMDGPU IRQ code calls `iceland_ih_get_wptr`, which reads the writeback pointer, handles hardware ring overflow by advancing `rptr` to the last likely non-overwritten vector, clears overflow state, and returns the masked pointer. `iceland_ih_decode_iv` reads four dwords at `rptr`, fills a legacy-client IV entry with source ID, source data, ring ID, VMID, and PASID, then advances `rptr` by 16 bytes. `iceland_ih_set_rptr` writes the consumed pointer back to hardware. Soft reset checks `SRBM_STATUS.IH_BUSY`, toggles `SOFT_RESET_IH`, and waits for settle delays.

## Dependencies
The file depends on AMDGPU core, `amdgpu_ih.h`, PCI helpers, VI/OSS and BIF register headers, SRBM/IH field macros, and generic IRQ domain/ring helpers such as `amdgpu_irq_add_domain`, `amdgpu_ih_ring_init`, and `amdgpu_irq_init`.

## Integration Points
ASIC setup selects `iceland_ih_ip_block` as the IH block. The AMDGPU IRQ dispatcher depends on `adev->irq.ih_funcs` from this file to fetch and decode vectors before routing them to registered interrupt sources such as GMC VM faults. Suspend/resume and device reset use the IP lifecycle callbacks. The software IH ring integrates with interrupt delegation used by other blocks.

## Risks
Pointer units are bytes while the ring array is indexed as dwords; mistakes in shifting or incrementing by 16 bytes can corrupt interrupt parsing. Overflow recovery intentionally skips to `wptr + 16`, which may lose vectors but prevents parsing overwritten entries. Incorrect writeback address programming or MSI rearm handling can stop interrupt delivery. Soft reset must only assert IH reset when the busy bit indicates it is needed.

## Test/Build Signals
Build should resolve OSS/BIF/IH register definitions and IRQ helper symbols. Runtime signals include successful IH ring allocation, interrupts enabled with write-pointer writeback, no persistent IH busy timeouts, correct decoding of VM fault and other legacy IVs, and overflow warnings followed by continued interrupt processing rather than a stuck ring.
