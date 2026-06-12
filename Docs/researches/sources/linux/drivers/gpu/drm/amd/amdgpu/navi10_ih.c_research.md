# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/navi10_ih.c

## Purpose

`navi10_ih.c` implements the Navi10 interrupt handler IP block for AMDGPU. It initializes IH ring register offsets, allocates/software-initializes IH rings, programs hardware ring buffers and doorbells, toggles interrupts, tracks write/read pointers, handles overflow and self-interrupt dispatch, and exposes the Navi10 IH IP block descriptor.

## Important APIs/Data Structures

- `navi10_ih_ip_block` is the exported `struct amdgpu_ip_block_version` for IH major 5.0.0.
- `navi10_ih_ip_funcs` implements the AMD IP lifecycle: early init, software init/fini, hardware init/fini, suspend/resume, idle/reset stubs, clockgating, and powergating.
- `navi10_ih_funcs` provides `struct amdgpu_ih_funcs` callbacks for write-pointer retrieval, IV decoding helpers, timestamp decoding, and read-pointer update.
- `struct amdgpu_ih_ring` instances in `adev->irq` are used for ring0 (`ih`), optional ring1/ring2 (`ih1`, `ih2`), and the software ring (`ih_soft`).
- `struct amdgpu_ih_regs` stores per-ring register offsets and PSP register IDs initialized by `navi10_ih_init_register_offset()`.
- `navi10_ih_self_irq_funcs` schedules ring1/ring2 work based on self-interrupt entries.

## Control Flow

Early init installs IH callbacks and self-IRQ callbacks. Software init registers self IRQ client/source ID 0, chooses bus address versus GPU virtual address for the main IH ring based on APU/PSP firmware loading, initializes ring0 and the software IH ring, configures ring0 doorbell index, disables ring1/ring2 by setting their ring sizes to zero, initializes register offsets, and calls common `amdgpu_irq_init()`.

Hardware init runs `navi10_ih_irq_init()`. It disables interrupts, calls NBIO IH control, optionally enables GPA address space in `IH_CHICKEN` for direct firmware loading with bus-address rings, enables each allocated ring, updates the NBIO doorbell range for ring0, sets PCI bus mastering, enables interrupts, enables forced WPTR update for self interrupts, and marks the software ring enabled.

Ring enabling writes base addresses, configures ring control fields (`MC_SPACE`, overflow handling, ring size, WPTR writeback, snoop/RO/VMID), applies ring-specific fields such as ring0 `RPTR_REARM` and ring1 full-drain, programs via PSP for SR-IOV indirect IH when required, writes ring0 WPTR writeback addresses, resets hardware rptr/wptr to zero, and programs the doorbell rptr register.

Runtime pointer handling uses `navi10_ih_get_wptr()` to prefer writeback memory for ring0 and the software ring, detect overflow, advance `rptr` to a last-not-overwritten vector estimate, and clear overflow bits in hardware. `navi10_ih_set_rptr()` writes the read pointer through a doorbell or register and rearms SR-IOV doorbells if needed.

Hardware fini disables forced self-interrupt WPTR updates, disables all rings, and delays briefly to acknowledge outstanding IRQ state. Suspend and resume reuse hardware fini/init.

## Dependencies

- Includes PCI, AMDGPU core, AMDGPU IH helpers, OSSSYS register offsets/masks, SOC15 common helpers, and `navi10_ih.h`.
- Uses NBIO hooks `adev->nbio.funcs->ih_control()` and `ih_doorbell_range()`.
- Uses PSP register programming for SR-IOV indirect IH register access.
- Uses common AMDGPU helpers: `amdgpu_irq_add_id()`, `amdgpu_ih_ring_init()`, `amdgpu_irq_init()`, `amdgpu_irq_fini_sw()`, `amdgpu_ih_decode_iv_helper()`, `amdgpu_ih_decode_iv_ts_helper()`, `amdgpu_ih_ring_name()`.
- Hardware access uses SOC15 and raw register/doorbell macros (`RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, `WDOORBELL32`).

## Integration Points

- `navi10_ih_ip_block` is consumed by the AMDGPU IP discovery/ASIC initialization table for Navi-family devices.
- The IH funcs installed into `adev->irq.ih_funcs` are used by the common IRQ processing path to read WPTRs, decode interrupt vectors, and update RPTRs.
- Self interrupts from SOC15 IH client ID `SOC15_IH_CLIENTID_IH`, source 0, schedule `adev->irq.ih1_work` or `adev->irq.ih2_work`.
- Doorbell configuration integrates with `adev->doorbell_index.ih` and NBIO doorbell range programming.
- SR-IOV-specific paths use PSP-mediated register writes and doorbell rearming to account for virtual-function restrictions.

## Risks

- Ring1 and ring2 offsets are initialized only if their `ring_size` is nonzero, and software init sets those sizes to zero. Any later enablement must ensure offsets are initialized before use.
- `navi10_ih_wait_for_idle()` is a stub returning `-ETIMEDOUT`, which may be surprising if callers treat it as a real idle wait.
- Overflow recovery intentionally skips to `(wptr + 32) & ptr_mask`, which can lose interrupt vectors while trying to recover parser progress.
- Doorbell rearm loops are bounded by `MAX_REARM_RETRY`; persistent lost writes can still leave interrupts delayed or stuck.
- PSP programming failures in SR-IOV indirect IH paths return `-ETIMEDOUT` and can fail interrupt bring-up.
- Direct firmware-load bus-address behavior depends on correct `IH_CHICKEN` register selection for IP versions 5.0.3, 5.2.0, and 5.2.1.
- Clockgating state reporting treats a zero `mmIH_CLK_CTRL` value as support-active, which is a hardware-specific convention and should not be generalized without checking register semantics.

## Test/Build Signals

- Build coverage requires Navi/SOC15 OSSSYS register headers, AMDGPU IH core, PSP, NBIO, and PCI support.
- Bring-up tests should verify ring0 base programming, WPTR writeback, doorbell RPTR updates, NBIO doorbell range, and interrupt enable/disable transitions.
- SR-IOV tests should cover PSP-mediated IH control writes and `navi10_ih_irq_rearm()` after doorbell writes.
- Stress tests should induce IH overflow and confirm warning logs, pointer advancement, and overflow-clear toggling.
- Suspend/resume tests should validate that hardware fini/init restores IH operation and software ring enablement.
- Clockgating tests should verify `AMD_CG_SUPPORT_IH_CG` behavior through set/get clockgating callbacks.
