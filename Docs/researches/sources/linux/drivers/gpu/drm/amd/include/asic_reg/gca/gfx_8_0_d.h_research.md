# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h

## Purpose

`gfx_8_0_d.h` is a GFX 8.0 AMD GPU register-address definition header. It does not implement executable behavior; it supplies preprocessor constants that name memory-mapped graphics core registers and indirect register indexes for the AMD DRM driver. The file is protected by `GFX_8_0_D_H` and contains the permissive AMD copyright/license block used by generated ASIC register documentation headers.

The constants form the address contract between driver code and GFX 8.0 hardware blocks. Driver paths that program command processors, render targets, shader stages, caches, performance counters, debug selectors, power gating, virtualization, or reliability/error counters can include this header and use symbolic names instead of raw offsets.

## Important APIs/Data Structures

The header exposes no C functions, structs, enums, or inline helpers. Its API is the macro namespace:

- `mm*` macros define MMIO/register offsets, for example `mmCP_RB0_BASE`, `mmCB_COLOR0_BASE`, `mmDB_DEPTH_CONTROL`, `mmGRBM_STATUS`, `mmSPI_PS_INPUT_CNTL_0`, `mmRLC_CNTL`, and `mmVGT_SHADER_STAGES_EN`.
- `ix*` macros define indirect/debug/indexed register numbers, for example `ixWD_DEBUG_REG0`, `ixIA_DEBUG_REG0`, `ixVGT_DEBUG_REG0`, `ixDIDT_SQ_CTRL0`, and `ixSQ_WAVE_STATUS`.
- Several names intentionally alias the same numeric address, such as `mmCP_RB0_BASE` and `mmCP_RB_BASE`, `mmCP_RB0_CNTL` and `mmCP_RB_CNTL`, `mmRLC_SAFE_MODE` and `mmRLC_SOFT_RESET_GPU`, or `mmGRBM_HYP_CAM_INDEX` and `mmGRBM_CAM_INDEX`. These aliases preserve multiple hardware documentation names for a single register.

The largest register groups are command processor (`CP`, `CPC`, `CPF`, `CPG`), shader/input blocks (`SPI`, `SQ`, `COMPUTE`), primitive/raster blocks (`PA`, `VGT`, `IA`, `WD`), color/depth backends (`CB`, `DB`, `SX`), cache/texture blocks (`TCP`, `TCC`, `TCA`, `TA`, `TD`), global graphics control (`GRBM`, `GB`, `GC`), run-list/power management (`RLC`, `CGTT`, `CGTS`), global data share (`GDS`), reliability (`RAS`, `EDC` counters), performance counters, and debug/indirect register windows.

## Control Flow

There is no runtime control flow. Inclusion only makes macro definitions available to translation units. The only compile-time flow is the include guard:

1. If `GFX_8_0_D_H` is not defined, define it.
2. Define the GFX 8.0 register and indexed-register constants.
3. Close the include guard with `#endif`.

Any control behavior comes from consumers that pass these constants to register read/write helpers, packet builders, debug paths, performance-monitor setup, reset paths, or power-management sequences.

## Dependencies

This header has no `#include` directives and depends only on the C preprocessor. It is normally paired with adjacent ASIC register headers that provide field masks, shifts, or related register variants. In this file, the values are bare numeric offsets; it does not describe bit layout, access width, side effects, reset values, or sequencing rules.

The practical dependency is the hardware register map for AMD GFX 8.0. Consumers must already know which register aperture or access method applies to a given address. Names beginning with `mm` and `ix` are not interchangeable: `mm` values are direct register offsets, while `ix` values are used through an indirect index/data mechanism or debug selector as dictated by the relevant hardware block.

## Integration Points

Expected integration points are AMD GPU driver code that programs or observes GFX 8.0 hardware:

- Ring and queue setup uses CP/HQD/MQD/RB addresses such as `mmCP_RB*_BASE`, `mmCP_HQD_*`, `mmCP_MQD_*`, doorbell controls, write/read pointers, interrupt status, and VMID/preemption registers.
- Graphics pipeline state setup uses CB, DB, PA, SPI, VGT, IA, WD, SX, and COMPUTE state registers for render targets, depth/stencil, shader inputs, viewport/scissor, tessellation, stream-out, and dispatch metadata.
- Reset, clock, power, and run-list management use GRBM, RLC, CGTT, CGTS, DIDT, SMU/RLC response, power-gating, and soft-reset related registers.
- Profiling and diagnostics use repeated `*_PERFCOUNTER*_SELECT`, `*_LO`, `*_HI`, debug index/data, scratch, busy/status, EDC, RAS signature, and thread-trace registers.
- Virtualization and SR-IOV paths use RLC GPU IOV, VMID, HQD, and CP virtualization/status registers.

Because this file only defines addresses, it integrates by being included before code invokes lower-level register access macros or functions from the DRM AMDGPU register access layer.

## Risks

- Numeric address mistakes are high impact: a wrong offset can program the wrong hardware block, corrupt state, hang the GPU, break reset/recovery, or make performance/debug data misleading.
- Aliased macros can hide semantic differences. Even when two names share an address, consumers may need different sequencing, privilege, or interpretation depending on context.
- `mm` and `ix` namespaces must be handled correctly. Treating an indexed register as a direct MMIO register, or the reverse, can produce invalid accesses.
- The header is hardware-generation specific. Reusing these constants for non-GFX 8.0 ASICs risks subtle breakage if register layouts moved between generations.
- The file has no bit-field definitions, so consumers need companion mask/shift headers or hardware docs to avoid writing malformed values.
- Direct register constants used in packetized command streams may require address translation or packet-specific encoding by the caller; this file does not enforce that distinction.

## Test/Build Signals

Build signals are mostly compile-time:

- A translation unit including this header should compile without additional dependencies because the file is self-contained and guarded.
- Consumers should fail at compile time if a register macro is renamed or removed, which helps catch integration drift.
- Duplicate numeric values are not inherently failures because aliases are present by design.

Useful validation signals for changes to this file would include:

- A full AMDGPU build for GFX 8.0-enabled configurations.
- Static checks that generated register headers remain sorted or match the upstream hardware source, if such a generator/checker exists outside this work item.
- Runtime smoke tests on GFX 8.0 hardware or emulation: driver load, ring initialization, command submission, reset/recovery, graphics and compute dispatch, performance counter reads, and debugfs/register dump paths.
- Targeted checks around any edited register family, especially CP queue/ring registers, GRBM/RLC reset and power registers, CB/DB render state, and perf/debug register access.
