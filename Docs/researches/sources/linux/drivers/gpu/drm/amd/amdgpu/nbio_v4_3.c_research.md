# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c

## Purpose

This file implements NBIO 4.3 callbacks for HDP remap, revision and memory-size access, doorbells, interrupt-host control, clock-gating/light-sleep state, ASPM/LTR programming, ROM offset access, SR-IOV-specific doorbell no-op behavior, and ATHUB RAS error-event interrupt handling.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v4_3_funcs`: normal NBIO 4.3 operation table.
- `const struct amdgpu_nbio_funcs nbio_v4_3_sriov_funcs`: SR-IOV variant with no-op SDMA/VCN/GC/IH doorbell programming.
- `const struct nbio_hdp_flush_reg nbio_v4_3_hdp_flush_reg`: HDP flush masks.
- `struct amdgpu_nbio_ras nbio_v4_3_ras`: ATHUB error-event interrupt callbacks.
- `nbio_v4_3_program_aspm()` and `nbio_v4_3_program_ltr()`: PCIe 7.4/7.6 ASPM/LTR sequences.

## Control Flow

The normal callback table performs register read-modify-write operations for doorbell ranges, interrupt control, clock-gating, ASPM, and remapping. `init_registers` clears the no-soft-reset strap only for NBIO IP 4.3.0. `program_aspm` returns unless the PCIe IP is 7.4.0 or 7.6.0, then performs the same disable-program-enable sequence used by nearby NBIO generations.

RAS initialization assigns dummy process/set functions to `adev->nbio.ras_err_event_athub_irq`, registers the shared NBIF 7.4 ATHUB source ID, and expects the no-BIF-ring handler to poll status, clear it, and dispatch `amdgpu_ras_global_ras_isr`.

## Dependencies

- Includes `amdgpu.h`, `nbio_v4_3.h`, NBIO 4.3 offsets/masks, NBIF 7.4 IRQ source IDs, and KFD ioctl definitions.
- Uses SOC15 register access and field macros.
- Depends on SR-IOV detection, PCIe IP version checks, KFD HDP remap constants, and RAS global ISR helpers.
- Uses `CONFIG_PCIEASPM` to conditionally compile LTR/ASPM details.

## Integration Points

- Exported through `nbio_v4_3.h` to ASIC setup code.
- Normal and SR-IOV function tables allow the common code to reuse most NBIO behavior while suppressing VF doorbell programming.
- HDP flush offsets and masks feed common flush logic.
- ATHUB RAS interrupt callbacks are wired through `adev->nbio.ras_err_event_athub_irq`.

## Risks

- The SR-IOV function table leaves several doorbell callbacks empty by design; using it outside VF contexts would silently skip hardware programming.
- The source snapshot contains a duplicated mask line in the clock-gating disable expression, which is a build/maintenance risk.
- ASPM is gated on specific PCIe IP versions; missing a compatible version would leave ASPM unprogrammed.
- RAS process callbacks are dummy callbacks because BIF ring delivery is not used; no-BIF-ring polling must remain wired correctly.
- ATHUB status uses `BIF_DOORBELL_INT_CNTL` field names while reading `regBIF_BX0_BIF_DOORBELL_INT_CNTL`, so mask compatibility matters.

## Test/Build Signals

- Build should cover normal and SR-IOV callback tables and all NBIO 4.3 register masks.
- VF tests should verify doorbell programming is intentionally skipped while aperture and HDP remap operations remain safe.
- RAS ATHUB tests should confirm IRQ registration uses `SOC21_IH_CLIENTID_BIF` and the shared NBIF 7.4 source ID.
- ASPM testing should include PCIe IP 7.4.0/7.6.0 and a nonmatching IP to verify the early return.
