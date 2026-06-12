# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.c

## Purpose
`amdgpu_nbio.c` implements common NBIO/PCIe-BIF RAS initialization and PCIe replay-count helpers. It registers the PCIe BIF RAS block, enables late RAS IRQs when supported, and provides safe wrappers around ASIC/NBIO replay-count callbacks.

## Important APIs/Data Structures
- `amdgpu_nbio_ras_sw_init()` registers the NBIO RAS block and sets `adev->nbio.ras_if`.
- `amdgpu_nbio_get_pcie_replay_count()` calls `adev->nbio.funcs->get_pcie_replay_count()` when present.
- `amdgpu_nbio_is_replay_cnt_supported()` checks SR-IOV mode and required callback availability.
- `amdgpu_nbio_ras_late_init()` performs RAS late init and enables NBIO controller and ATHUB error-event IRQs.

## Control Flow
SW init returns success if no NBIO RAS object is installed. Otherwise it registers the RAS block, fills the common name/block/type fields, and stores the RAS interface pointer. Replay-count support first rejects SR-IOV VF mode and missing ASIC/NBIO callback paths. Late init calls generic RAS late init, then, if the block is supported, gets two IRQ sources; any failure triggers RAS late fini before returning the error.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_ras.h`, NBIO function tables, RAS helpers, SR-IOV detection, and IRQ reference counting.

## Integration Points
RAS initialization uses the SW and late init helpers. PCIe reliability or diagnostics paths use replay-count helpers. IRQ handling integrates through `adev->nbio.ras_controller_irq` and `adev->nbio.ras_err_event_athub_irq`.

## Risks
Late init enables two IRQ sources but a failure after the first `amdgpu_irq_get()` relies on generic RAS late fini rather than explicitly putting the first IRQ in this file. Replay-count support checks both `adev->asic_funcs->get_pcie_replay_count` and `adev->nbio.funcs->get_pcie_replay_count`, so backend consistency matters. `strcpy()` assumes RAS name buffer capacity.

## Test/Build Signals
Runtime signals include PCIe BIF RAS registration errors, IRQ get failures during late init, replay-count support false on VF devices, and nonzero replay count reporting on supported bare-metal devices. Build coverage should catch NBIO callback table changes.
