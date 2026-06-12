# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/cz_ih.c

## Purpose

`cz_ih.c` implements the Carrizo/VI-generation interrupt handler IP block for AMDGPU. It configures the hardware interrupt ring buffer, decodes interrupt vectors, exposes IH callbacks to the common IRQ layer, and implements the AMDGPU IP-block lifecycle callbacks for early init, software init, hardware init/fini, suspend/resume, idle polling, and soft reset.

The file handles the hardware side of the legacy interrupt vector ring: the GPU writes interrupt vectors into a ring buffer, and the host reads, decodes, and advances the read pointer.

## Important APIs And Data Structures

The externally visible object is:

- `const struct amdgpu_ip_block_version cz_ih_ip_block`

Key internal functions:

- `cz_ih_enable_interrupts` and `cz_ih_disable_interrupts` toggle `IH_CNTL.ENABLE_INTR` and `IH_RB_CNTL.RB_ENABLE`, reset pointers, and update `adev->irq.ih.enabled`.
- `cz_ih_irq_init` programs interrupt control, ring base, ring size, writeback address, MSI-related `RPTR_REARM`, enables PCI bus mastering, and starts interrupts.
- `cz_ih_irq_disable` disables interrupts and delays for acknowledgement.
- `cz_ih_get_wptr` reads the IH write pointer from writeback memory, handles overflow, adjusts `ih->rptr`, and clears overflow status in `IH_RB_CNTL`.
- `cz_ih_decode_iv` reads four dwords from the ring and fills `struct amdgpu_iv_entry`.
- `cz_ih_set_rptr` writes the ring read pointer to `mmIH_RB_RPTR`.
- `cz_ih_early_init`, `cz_ih_sw_init`, `cz_ih_sw_fini`, `cz_ih_hw_init`, `cz_ih_hw_fini`, `cz_ih_suspend`, and `cz_ih_resume` implement the IP lifecycle.
- `cz_ih_is_idle`, `cz_ih_wait_for_idle`, and `cz_ih_soft_reset` use `SRBM_STATUS` and `SRBM_SOFT_RESET` to observe or reset IH hardware.

Important structures include `struct amdgpu_device`, `struct amdgpu_ih_ring`, `struct amdgpu_iv_entry`, `struct amd_ip_funcs`, `struct amdgpu_ih_funcs`, and `struct amdgpu_ip_block_version`.

## Control Flow

During early init, `cz_ih_early_init` adds an IRQ domain with `amdgpu_irq_add_domain` and installs `cz_ih_funcs` into `adev->irq.ih_funcs`. Software init allocates the main IH ring at `64 * 1024`, allocates the software IH ring with `IH_SW_RING_SIZE`, then initializes the common IRQ layer.

Hardware init calls `cz_ih_irq_init`. That function disables interrupts, programs dummy-page and interrupt-control registers, writes the ring GPU base address, computes the hardware ring-size encoding from `adev->irq.ih.ring_size / 4`, enables overflow handling and write-pointer writeback, programs the writeback address, clears hardware pointers, configures `IH_CNTL.MC_VMID`, optionally enables `RPTR_REARM` for MSI, enables PCI bus mastering, and finally enables interrupts.

At interrupt-processing time, the common IRQ code calls `cz_ih_get_wptr`, `cz_ih_decode_iv`, and `cz_ih_set_rptr` through `adev->irq.ih_funcs`. `cz_ih_get_wptr` prefers the writeback pointer, handles hardware-ring overflow for the main ring, and masks the pointer with `ih->ptr_mask`. `cz_ih_decode_iv` reads four little-endian dwords from the current ring position, decodes `src_id`, `src_data[0]`, `ring_id`, `vmid`, and `pasid`, marks `client_id` as `AMDGPU_IRQ_CLIENTID_LEGACY`, and advances `rptr` by 16 bytes.

Suspend and resume delegate to hardware fini/init. Idle polling reads `mmSRBM_STATUS` until `IH_BUSY` clears or `adev->usec_timeout` expires. Soft reset asserts `SOFT_RESET_IH` only if IH is busy, delays, then deasserts the bit.

## Dependencies

The file includes Linux PCI support plus AMDGPU headers `amdgpu.h`, `amdgpu_ih.h`, and `vid.h`. Register definitions and bitfield masks come from `oss/oss_3_0_1_d.h`, `oss/oss_3_0_1_sh_mask.h`, `bif/bif_5_1_d.h`, and `bif/bif_5_1_sh_mask.h`.

It depends on common AMDGPU helpers and macros including `RREG32`, `WREG32`, `REG_SET_FIELD`, `REG_GET_FIELD`, `amdgpu_ih_ring_init`, `amdgpu_irq_init`, `amdgpu_irq_fini_sw`, `amdgpu_irq_add_domain`, `amdgpu_irq_remove_domain`, `lower_32_bits`, `upper_32_bits`, `order_base_2`, and little-endian conversion helpers.

## Integration Points

`cz_ih_ip_block` registers this file as an `AMD_IP_BLOCK_TYPE_IH` block with version 3.0.0. The AMDGPU device initialization sequence calls its `amd_ip_funcs` callbacks during IP discovery and lifecycle transitions.

The common IRQ subsystem integrates through `adev->irq.ih_funcs`, which points to `cz_ih_get_wptr`, `cz_ih_decode_iv`, and `cz_ih_set_rptr`. The ring memory and writeback state are stored in `adev->irq.ih` and `adev->irq.ih_soft`.

Hardware integration occurs through VI/CZ IH registers such as `mmIH_CNTL`, `mmIH_RB_CNTL`, `mmIH_RB_BASE`, `mmIH_RB_RPTR`, `mmIH_RB_WPTR`, writeback address registers, `mmINTERRUPT_CNTL`, `mmINTERRUPT_CNTL2`, and SRBM status/reset registers.

## Risks

Interrupt enable/disable ordering is sensitive. Enabling the ring before the base, size, writeback address, and pointers are initialized can cause lost or corrupt interrupt processing; disabling without clearing pointers can leave stale state for resume.

Overflow recovery deliberately advances `rptr` to `(wptr + 16) & ih->ptr_mask`, which drops overwritten vectors to catch up. This is safer than parsing corrupted data but can lose interrupts under heavy load.

`cz_ih_decode_iv` assumes a 16-byte vector layout and byte-based pointers. Any hardware format change or incorrect ring alignment would decode incorrect source IDs, VMIDs, PASIDs, or source data.

Clockgating and powergating callbacks are TODO stubs returning success. That avoids blocking lifecycle calls but means power-management behavior may be incomplete for this IP block.

## Test And Build Signals

Build signals include successful compilation against the OSS/BIF register headers and matching callback signatures for `struct amd_ip_funcs` and `struct amdgpu_ih_funcs`.

Runtime signals include successful driver probe, IRQ domain creation, IH ring allocation, `cz_ih_irq_init` completion, interrupts arriving through the main ring, correct write-pointer writeback, and clean suspend/resume. Ring overflow warnings from `dev_warn` indicate stress or stalled interrupt processing.

Reset and idle validation should cover `cz_ih_wait_for_idle` timeout behavior, `SOFT_RESET_IH` assertion/deassertion when IH is busy, and recovery from interrupt-ring overflow without persistent IRQ loss.
