# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/si_ih.c

## Purpose
`si_ih.c` implements the Southern Islands interrupt handler IP block. It initializes the hardware interrupt ring, decodes 16-byte interrupt vectors, manages read/write pointers, handles overflow recovery, and exposes IH lifecycle callbacks to AMDGPU.

## Important APIs/data structures
- Exports `si_ih_ip_block`, an `AMDGPU_IP_BLOCK_TYPE_IH` block.
- `si_ih_ip_funcs` implements early/software/hardware init, suspend/resume, idle polling, soft reset, and clock/power-gating stubs.
- `si_ih_funcs` provides `get_wptr`, `decode_iv`, and `set_rptr` to the generic AMDGPU interrupt handler.
- Uses `adev->irq.ih` for the hardware ring and `adev->irq.ih_soft` for the software ring.

## Control flow
Early init installs the IH function table. Software init allocates the 64 KiB hardware IH ring and software IH ring, then initializes AMDGPU IRQ handling. Hardware init disables interrupts, programs dummy read, ring base, writeback pointer, ring size, MSI rearm behavior, enables bus mastering, and enables IH. `get_wptr` reads the writeback pointer, detects overflow, advances `rptr` to recover, and toggles overflow-clear. `decode_iv` reads four dwords, extracts legacy client ID, source ID, source data, ring ID, and VMID, then advances the read pointer by 16 bytes.

## Dependencies
The file depends on AMDGPU IRQ/IH core helpers, Linux PCI, SI `sid.h` register definitions, and OSS 1.0 status/reset masks.

## Integration points
`adev->irq.ih_funcs` is consumed by AMDGPU interrupt dispatch. `si_set_ip_blocks` adds this block before GFX/SDMA so interrupts are available for later IPs. SDMA and other legacy interrupt sources produce IVs decoded by this module.

## Risks
Overflow recovery drops old entries by moving `rptr` near `wptr`, so high interrupt rates can lose events. The IV format is SI-specific and assumes 4-dword entries. Soft reset only resets IH if `SRBM_STATUS__IH_BUSY_MASK` is set. MSI handling relies on `RPTR_REARM` and correct writeback pointer programming.

## Test/build signals
Build requires SI IH and OSS register macros. Runtime signals include interrupt ring allocation, enabled IH state, decoded IRQs reaching source handlers, absence of overflow warnings, and successful idle polling or reset recovery.
