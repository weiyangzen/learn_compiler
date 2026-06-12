# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_nbio.h

## Purpose
`amdgpu_nbio.h` defines NBIO function contracts, RAS state, HDP flush register masks, and public NBIO helper declarations. NBIO abstracts PCIe/NBIO hardware services such as doorbell ranges, PCIe indirect register access, HDP flush offsets, memory-controller access, ASPM, clockgating, partition mode, replay counts, and RAS interrupts.

## Important APIs/Data Structures
- `struct nbio_hdp_flush_reg` stores per-engine HDP flush reference/mask values.
- `struct amdgpu_nbio_ras` wraps a RAS block and optional no-BIF-ring interrupt handlers/init callbacks.
- `struct amdgpu_nbio_funcs` is a large callback table for PCIe offsets, revision/memory size, doorbell programming, interrupt controls, clock/light-sleep gating, ASPM workarounds, partition modes, replay count, and register remap.
- `struct amdgpu_nbio` stores HDP flush registers, RAS IRQ sources, RAS interface, callback table, and RAS object.
- Public functions cover RAS SW/late init, PCIe replay count, and replay-count support checks.

## Control Flow
The header defines the per-ASIC function table installed during device setup. Common code invokes callbacks for NBIO services and uses the C-file helpers for RAS registration and replay-count gating.

## Dependencies
It assumes AMDGPU device, IRQ, and RAS types are available from includers. The implementation includes `amdgpu.h` and `amdgpu_ras.h`.

## Integration Points
NBIO interacts with SDMA/VPE/VCN/GC/IH doorbell setup, HDP flush operations used by MES and rings, PCIe register access, ASPM/link workarounds, RAS controller IRQs, partitioning, memory sizing, and diagnostics through replay counters.

## Risks
The callback table is broad and sparse; many call sites must check for callback availability. Doorbell range programming must match per-engine doorbell allocation. HDP flush masks must match ring indices. RAS no-BIF-ring handlers are optional and need generation-specific wiring.

## Test/Build Signals
Builds should cover all ASIC NBIO implementations. Runtime tests should validate doorbell apertures, HDP flush, PCIe indirect access, replay count support, RAS IRQ initialization, ASPM programming, clockgating state reporting, and partition-mode queries.
