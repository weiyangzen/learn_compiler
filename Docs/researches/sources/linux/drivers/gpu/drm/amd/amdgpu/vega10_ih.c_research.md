# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega10_ih.c

## Purpose
This file implements Vega10-generation interrupt handler (IH) ring setup and operation for AMDGPU. It initializes hardware register offsets for IH rings, configures ring buffers and doorbells, enables/disables interrupts, exposes IH pointer callbacks, handles self-interrupt dispatch for secondary rings, manages basic clock gating, and registers `vega10_ih_ip_block`.

## Important APIs/Data Structures
Exported data includes `const struct amd_ip_funcs vega10_ih_ip_funcs` and `const struct amdgpu_ip_block_version vega10_ih_ip_block`. Internal callback tables are `vega10_ih_funcs` for `struct amdgpu_ih_funcs` and `vega10_ih_self_irq_funcs` for self IRQ processing. Core structures are `struct amdgpu_ih_ring`, `struct amdgpu_ih_regs`, `struct amdgpu_device`, and `struct amdgpu_irq_src`.

Important helpers include register-offset initialization for `adev->irq.ih`, `ih1`, and `ih2`; `vega10_ih_rb_cntl()` for composing `IH_RB_CNTL`; `vega10_ih_doorbell_rptr()` for rptr doorbell control; `vega10_ih_get_wptr()` for writeback/register wptr reads with overflow recovery; and `vega10_ih_set_rptr()` for doorbell or register rptr updates.

## Control Flow
`early_init` installs IH and self-IRQ callbacks. `sw_init` registers the IH self IRQ source, allocates ring0, optionally allocates ring1/ring2 for non-APUs, assigns doorbell indices, initializes register offsets, allocates the software IH ring, and calls `amdgpu_irq_init`. `hw_init` calls `vega10_ih_irq_init`, which disables interrupts, applies NBIO IH control, applies a Renoir GPA setting when needed, enables each hardware ring, programs the IH doorbell aperture for non-VFs, calls `pci_set_master`, enables interrupts, and marks the software ring enabled.

Ring enable writes base address registers, composes control fields, uses PSP register programming for SR-IOV VFs, initializes wptr/rptr registers, and programs doorbell rptr. Interrupt toggling enables/disables each available ring and resets rptr/wptr when disabling. `get_wptr` prefers writeback for ring0/software ring, detects overflow, advances rptr to the last likely non-overwritten vector, clears overflow in control, and returns masked wptr. `set_rptr` updates writeback memory and doorbell or writes the rptr register; VF mode additionally retries doorbell rearm. Self IRQs schedule `ih1_work` or `ih2_work` based on `entry->ring_id`.

## Dependencies
The implementation depends on PCI, AMDGPU core, AMDGPU IH helpers, SOC15 register macros, OSSSYS 4.0 generated offsets/masks, `soc15_common.h`, PSP register programming for SR-IOV, NBIO IH/doorbell callbacks, DRM work scheduling, and ASIC flags such as `AMD_IS_APU`, `CHIP_RENOIR`, and `AMD_CG_SUPPORT_IH_CG`.

## Integration Points
The AMDGPU IP framework calls `vega10_ih_ip_funcs`. The common interrupt parser calls `adev->irq.ih_funcs`, which is set to `vega10_ih_funcs`. `amdgpu_irq_add_id` routes client `SOC15_IH_CLIENTID_IH` source 0 to the self IRQ handler. Doorbell indices come from `adev->doorbell_index.ih`, and hardware aperture programming goes through NBIO callbacks. SR-IOV mode integrates with PSP-mediated register writes for IH_RB_CNTL.

## Risks
`vega10_ih_sw_init` contains a duplicated `return r;` after software ring initialization, with the second return unreachable. `wait_for_idle` is a TODO that always returns `-ETIMEDOUT`, and `is_idle` always returns true, so lifecycle idle semantics are placeholders. Doorbell rearm loops in VF mode rely on hardware rptr readback changing within `MAX_REARM_RETRY`. Overflow recovery intentionally skips ahead, which preserves progress but can lose interrupt vectors. Register-offset setup depends on ring_size checks; disabled rings must not be accessed later.

## Test/Build Signals
Build signals include generated OSSSYS register symbols, IH field masks, PSP register IDs, and `amdgpu_ih_*` helper linkage. Runtime signals include successful `amdgpu_ih_ring_init`, successful `amdgpu_irq_init`, IH rings enabling without PSP timeout, valid interrupt delivery on ring0, scheduled work for ring1/ring2 self IRQs, clean suspend/resume, and no repeated IH ring overflow warnings.
