# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_d.h

## Purpose

`gfx_7_2_d.h` is a GFX 7.2 AMD GPU register address catalog. It provides preprocessor constants for graphics core hardware registers so the DRM AMD driver can refer to registers by stable symbolic names instead of raw hexadecimal addresses. The file is declaration-only: it has an include guard, license/comment header, and register `#define`s, but no executable C code, inline helpers, structs, enums, or bitfield definitions.

The header covers many graphics pipeline blocks, including color buffer (`CB`), command processor (`CP`, `CPC`, `CPF`, `CPG`), depth buffer (`DB`), graphics register bus manager (`GRBM`), primitive assembly/setup/rasterization (`PA`, `IA`, `VGT`, `WD`), compute dispatch (`COMPUTE`), run-list controller/power management (`RLC`), shader processor/interpolator (`SPI`), shader queue/core (`SQ`, `SQC`), texture/cache blocks (`TA`, `TD`, `TCP`, `TCI`, `TCC`, `TCA`, `TCS`), global data share (`GDS`), clock-gating controls (`CGTT`, `CGTS`), reliability/debug controls (`RAS`, `DIDT`), and per-block performance counters.

## Important APIs/Data Structures

The public surface is the macro namespace itself:

- `mm...` constants name memory-mapped GPU registers. The file contains 2,378 `mm` definitions such as `mmCB_COLOR0_BASE`, `mmCP_RB0_BASE`, `mmDB_DEPTH_CONTROL`, `mmPA_SC_RASTER_CONFIG`, `mmSPI_SHADER_PGM_LO_PS`, `mmSQ_THREAD_TRACE_BASE`, `mmGDS_CONFIG`, and `mmVGT_DRAW_INITIATOR`.
- `ix...` constants name indexed/debug register selectors. The file contains 151 `ix` definitions, including `ixCLIPPER_DEBUG_REG*`, `ixSQ_WAVE_*`, `ixGDS_DEBUG_REG*`, `ixWD_DEBUG_REG*`, `ixIA_DEBUG_REG*`, `ixVGT_DEBUG_REG*`, and `ixDIDT_*`.
- The include guard is `GFX_7_2_D_H`, preventing duplicate macro definitions within a translation unit.

The numeric values are register offsets, not typed objects. Companion headers in this register family normally provide masks/shifts or higher-level register access wrappers; this file only gives the address constants. Several names intentionally alias the same value, for example generic and ring-specific CP names such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`, old and new priority names such as `mmCP_RING0_PRIORITY`/`mmCP_ME0_PIPE0_PRIORITY`, and SQ decode/debug views such as the many `mmSQ_*` instruction formats mapped to `0x237f`.

## Control Flow

There is no runtime control flow in this header. At preprocessing time, including the header makes the register-address macros available to the including C source. Runtime behavior emerges only in users that pass these constants to MMIO, packet-building, debug-index, performance-counter, or register read/write helpers.

The ordering of definitions is still meaningful for human readers and generated-header maintenance. It groups related hardware blocks together and often lists repeated register arrays in address order, such as CB color target slots 0-7, PA viewport and scissor slots 0-15, SPI shader-stage user data slots, GDS VMID ranges 0-15, and performance counter `SELECT`/`LO`/`HI` triples.

## Dependencies

This file has no `#include` dependencies and defines no symbols that require C library or kernel types. Its only compile-time dependency is that consumers must include it in a context where the macro names do not conflict with other GFX-generation register headers.

The constants depend semantically on the GFX 7.2 hardware register map. They are meaningful only when used with the matching ASIC generation and the AMDGPU/Radeon register access infrastructure that knows whether a given register is directly memory-mapped, context register state, shader/compute state, indexed debug state, or performance-monitor state.

## Integration Points

Primary integration points are AMD GPU driver code paths that program or inspect the GFX block:

- Graphics and compute initialization can use CP, HQD/MQD, SPI shader program, SQ, GDS, and COMPUTE register constants while setting up queues, rings, dispatch state, and shader resources.
- Command submission and ring management can use CP ring/base/read-pointer/write-pointer, interrupt, VMID, preemption, IB, DMA, fence, and EOP constants.
- Rendering state setup can use CB, DB, PA, VGT, IA, WD, and SPI constants for color/depth targets, viewport/scissor state, primitive setup, shader stage registers, and stream-out.
- Power, clock, reset, and reliability flows can use GRBM, RLC, CGTT/CGTS, DIDT, RAS, and EDC-related constants.
- Debug and profiling code can use `ix*` debug selectors plus per-block `PERFCOUNTER*_SELECT`, `PERFCOUNTER*_LO`, and `PERFCOUNTER*_HI` registers.

The file is likely included indirectly through ASIC-specific AMD GPU register headers. Its constants are low-level integration glue rather than an API with validation or ownership rules.

## Risks

The main risk is register-map mismatch. Using these GFX 7.2 offsets on a different ASIC revision can write the wrong register, silently fail, or corrupt GPU state. This risk is higher because the header itself carries no runtime guard, feature check, or type information.

Alias macros require care during audits and refactors. Duplicate values may be intentional compatibility names or different hardware views of the same address; deduplicating them mechanically could reduce readability or break code that expects generation-specific naming.

The distinction between `mm` and `ix` constants matters. Treating indexed debug selectors like direct MMIO addresses, or direct register offsets like indexed selectors, would route accesses through the wrong mechanism. Similarly, performance counter registers appear in many block-specific ranges and require the correct block's select/control sequence.

Because the header only defines addresses, it does not describe bit layout, reset values, access restrictions, sequencing requirements, or side effects. Callers must pair these macros with the appropriate mask/shift definitions, hardware documentation, and driver access helpers.

## Test/Build Signals

This header has no standalone tests and cannot be executed by itself. Build coverage comes from compiling AMD GPU driver translation units that include the GFX 7.2 register headers. Useful signals are absence of macro redefinition errors, successful compilation of register accesses using these names, and no missing-symbol regressions in ASIC-specific driver code.

Runtime signals come from GPU bring-up and diagnostics rather than unit tests: successful ring initialization, queue/HQD setup, shader dispatch and draw execution, clean interrupt/EOP handling, valid performance counter reads, working debug register access, and no GPU hangs during reset, clock-gating, or power-management paths that touch these registers.
