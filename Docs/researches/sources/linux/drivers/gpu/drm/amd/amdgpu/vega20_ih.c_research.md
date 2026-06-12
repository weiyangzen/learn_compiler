# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vega20_ih.c

## Purpose

`vega20_ih.c` implements the Vega20 interrupt handler (IH) IP block for AMDGPU. It initializes IH rings, programs OSSSYS interrupt ring registers, manages hardware/software lifecycle hooks, handles read/write pointers and overflow recovery, wires self-interrupt processing for secondary IH rings, and exposes the IH block through `amd_ip_funcs` and `amdgpu_ih_funcs`.

## Important APIs/Data Structures

Key exported objects:

- `vega20_ih_ip_funcs`: the IP block lifecycle table named `"vega20_ih"`.
- `vega20_ih_ip_block`: block descriptor for `AMD_IP_BLOCK_TYPE_IH`, version `4.2.0`.

Important internal functions:

- `vega20_ih_init_register_offset()`: fills `struct amdgpu_ih_regs` offsets for ring0, ring1, and ring2 when their ring sizes are nonzero.
- `vega20_ih_toggle_ring_interrupts()` and `vega20_ih_toggle_interrupts()`: enable/disable one or all IH rings and manage overflow-clear sequencing.
- `vega20_ih_rb_cntl()`: constructs `IH_RB_CNTL` fields such as memory space, overflow behavior, ring size, writeback, snoop, VMID, and memory attributes.
- `vega20_ih_doorbell_rptr()` and `vega20_setup_retry_doorbell()`: build doorbell control values.
- `vega20_ih_enable_ring()`: programs ring base address, control register, write-pointer writeback address, read/write pointer reset, and doorbell read-pointer control.
- `vega20_ih_irq_init()` and `vega20_ih_irq_disable()`: hardware bring-up and shutdown.
- `vega20_ih_get_wptr()` and `vega20_ih_set_rptr()`: IH ring pointer accessors installed in `amdgpu_ih_funcs`.
- `vega20_ih_self_irq()`: schedules worker handling for ring1/ring2 self IRQs based on `entry->ring_id`.
- `vega20_ih_update_clockgating_state()`: programs IH clock-gating override bits.

Primary data structures come from AMDGPU core headers: `struct amdgpu_device`, `struct amdgpu_ih_ring`, `struct amdgpu_ih_regs`, `struct amdgpu_irq_src`, `struct amdgpu_iv_entry`, `struct amd_ip_funcs`, and `struct amdgpu_ip_block_version`.

## Control Flow

Early initialization installs IH function tables:

1. `vega20_ih_early_init()` sets `adev->irq.ih_funcs` to `vega20_ih_funcs`.
2. It also installs `vega20_ih_self_irq_funcs` on `adev->irq.self_irq`.

Software initialization:

1. `vega20_ih_sw_init()` registers the self IRQ source through `amdgpu_irq_add_id()`.
2. It decides whether IH memory should use bus addressing. APU devices with OSSSYS `4.4.2` disable bus-address use.
3. It initializes ring0 (`IH_RING_SIZE`), ring1 (`PAGE_SIZE`), optionally ring2 (`PAGE_SIZE` except OSSSYS `4.4.2` and `4.4.5`), and the software IH ring (`IH_SW_RING_SIZE`).
4. It assigns doorbell indices from `adev->doorbell_index.ih`.
5. It initializes per-ring register offsets and calls `amdgpu_irq_init()`.

Hardware initialization:

1. `vega20_ih_hw_init()` calls `vega20_ih_irq_init()`.
2. `vega20_ih_irq_init()` disables interrupts, runs NBIO IH control setup, applies IP-version-specific `IH_CHICKEN` handling, enables each available ring, resets overflow flags, configures doorbell ranges for non-SR-IOV, enables PCI bus mastering, configures Retry CAM doorbell/control, then enables interrupts.
3. If a software IH ring exists, it is marked enabled.

Runtime pointer handling:

1. `vega20_ih_get_wptr()` reads write pointer writeback memory for ring0 and the software ring when possible.
2. If overflow is reported or the ring lacks writeback, it reads the hardware write-pointer register.
3. On overflow, it advances `ih->rptr` to `(wptr + 32) & ih->ptr_mask`, logs a rate-limited warning, and toggles `WPTR_OVERFLOW_CLEAR`.
4. `vega20_ih_set_rptr()` writes the consumed read pointer either via doorbell/writeback memory or directly to the hardware register. SR-IOV paths rearm lost doorbell writes with `vega20_ih_irq_rearm()`.

Shutdown and suspend/resume are thin wrappers around IRQ disable/enable. Idle, wait-for-idle, and soft-reset are stubs or placeholders.

## Dependencies

Direct includes:

- Linux PCI support through `<linux/pci.h>`.
- AMDGPU core headers: `amdgpu.h`, `amdgpu_ih.h`, `soc15.h`, `soc15_common.h`, and `vega20_ih.h`.
- OSSSYS register offset/mask headers: `oss/osssys_4_2_0_offset.h` and `oss/osssys_4_2_0_sh_mask.h`.

Important external facilities:

- Register access macros: `RREG32`, `WREG32`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, and `REG_SET_FIELD`/`REG_GET_FIELD`.
- SR-IOV and PSP helpers: `amdgpu_sriov_vf()`, `amdgpu_sriov_reg_indirect_ih()`, and `psp_reg_program()`.
- IP-version checks through `amdgpu_ip_version()` and `IP_VERSION()`.
- IRQ/ring helpers: `amdgpu_irq_add_id()`, `amdgpu_irq_init()`, `amdgpu_irq_fini_sw()`, `amdgpu_ih_ring_init()`, `amdgpu_ih_decode_iv_helper()`, `amdgpu_ih_decode_iv_ts_helper()`, and `amdgpu_ih_ring_name()`.
- NBIO callbacks through `adev->nbio.funcs`.

## Integration Points

This file is the Vega20 IH implementation plugged into the AMDGPU IP block framework. `vega20_ih_ip_block` lets device discovery include the IH block, while `vega20_ih_ip_funcs` gives the common IP framework lifecycle callbacks for early init, software init/fini, hardware init/fini, suspend, resume, clockgating, and powergating.

It integrates with:

- The AMDGPU IRQ core via `adev->irq.ih_funcs`, `adev->irq.self_irq`, and `amdgpu_irq_init()`.
- PSP-mediated register programming for SR-IOV or indirect IH register access.
- NBIO setup for IH control and doorbell aperture/range programming.
- Doorbell infrastructure using `adev->doorbell_index.ih` and per-ring doorbell indices.
- Workqueue handling for secondary IH rings through `adev->irq.ih1_work` and `adev->irq.ih2_work`.
- PCI bus mastering via `pci_set_master()`.

## Risks

- Incorrect ring register offsets or doorbell indices can make interrupts unreadable or write pointers stale.
- Overflow recovery intentionally skips to a later pointer; it can avoid a total stall but may drop interrupt vectors.
- SR-IOV paths rely on PSP register programming and doorbell rearm logic. A PSP failure returns `-ETIMEDOUT` and blocks bring-up or interrupt toggling.
- Ring0 has special handling for `ENABLE_INTR`, write-pointer writeback, and `RPTR_REARM`; applying ring0-only behavior to other rings would be unsafe.
- IP-version-specific branches for OSSSYS `4.2.1`, `4.4.0`, `4.4.2`, `4.4.4`, and `4.4.5` are easy to regress when new ASIC variants are added.
- `vega20_ih_wait_for_idle()` always returns `-ETIMEDOUT`, while `vega20_ih_is_idle()` always returns true, so callers must not treat these as robust hardware status checks.
- Clockgating code writes multiple soft-override fields; incorrect polarity would keep clocks forced on or gate needed clocks.

## Test/Build Signals

- Build signal: this file should compile with the OSSSYS register headers and AMDGPU core declarations that define the register names, masks, PSP register IDs, and lifecycle structures.
- Probe/load signal: IH software init should allocate ring0, ring1, optional ring2, and the software ring; `amdgpu_irq_init()` should succeed.
- Runtime signal: interrupt vectors should arrive and be drained without repeated ring overflow warnings or IRQ timeouts.
- SR-IOV signal: PSP register programming should not log `"PSP program IH_RB_CNTL failed!"`, and doorbell rearm should prevent lost read-pointer updates.
- Suspend/resume signal: `vega20_ih_suspend()` followed by `vega20_ih_resume()` should disable and restore interrupt delivery.
- Clockgating signal: enabling/disabling IH clockgating should update `mmIH_CLK_CTRL` only when `AMD_CG_SUPPORT_IH_CG` is present and should not disrupt interrupt delivery.
