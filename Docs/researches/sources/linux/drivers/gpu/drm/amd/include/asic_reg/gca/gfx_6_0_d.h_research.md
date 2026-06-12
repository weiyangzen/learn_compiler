# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_6_0_d.h

## Purpose

`gfx_6_0_d.h` is a GFX 6.0 AMD GPU register address definition header. It provides preprocessor constants that map symbolic register names to numeric register offsets for the Southern Islands-era graphics core address space. The file is consumed by driver code that needs stable names for graphics, compute, command processor, render backend, shader, memory, and debug registers.

The header contains no executable logic. Its value is in keeping register offsets centralized and readable so C code can use names such as `mmCB_COLOR0_BASE`, `mmCP_ME_CNTL`, `mmSQ_THREAD_TRACE_CTRL`, or `ixSQ_WAVE_STATUS` instead of embedding raw hexadecimal addresses at call sites.

## Important APIs/Data Structures

The public interface is the macro set guarded by `GFX_6_0_D_H`.

- `mm...` macros name memory-mapped register offsets, for example color buffer, depth buffer, command processor, graphics register bus manager, shader processor interface, shader queue, texture, vertex geometry/tessellation, and run-list controller registers.
- `ix...` macros name indexed or indirect register offsets, especially debug and shader wave inspection registers such as `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_EXEC_HI`, and `ixVGT_DEBUG_REG*`.
- The macro families cover major hardware blocks including `CB`, `CP`, `DB`, `GDS`, `GRBM`, `PA`, `RLC`, `SPI`, `SQ`, `TA`, `TCP`, `TCC`, and `VGT`.
- The final block is explicitly marked as manually added from an older `sid.h`, preserving compatibility aliases for selected performance counter, command processor, RLC, and SPI static thread-management registers.

There are no C structs, enums, inline functions, or typed APIs in this file. The data structure is effectively a compile-time symbol table from register names to integer offsets.

## Control Flow

There is no runtime control flow. The only conditional structure is the include guard:

- `#ifndef GFX_6_0_D_H`
- `#define GFX_6_0_D_H`
- register macro definitions
- `#endif`

At build time, the preprocessor expands these constants into whichever driver source includes this header directly or through a higher-level ASIC register include. At runtime, control flow lives in the callers that pass these offsets to register read/write helpers, command packet builders, debug dumping code, interrupt handling, power-management code, or performance counter setup.

## Dependencies

This header has no `#include` dependencies of its own. Its practical dependencies are contractual:

- It must match the GFX 6.0 hardware register map.
- Callers must combine it with the matching bitfield/mask header, commonly the companion `gfx_6_0_sh_mask.h`, when they need field masks or shifts for these register addresses.
- Callers also depend on AMDGPU/DRM register access helpers to interpret `mm...` and `ix...` offsets correctly for direct MMIO, indexed register access, packet programming, or debug access paths.
- Naming and numeric values must remain compatible with generated ASIC register headers for adjacent generations such as GFX 7.x and GFX 8.x, because shared code often selects a generation-specific header at compile time.

## Integration Points

The integration surface is broad but passive. Driver code includes this file to program or inspect GFX 6.0 hardware blocks.

- Graphics pipeline state setup uses color buffer, depth buffer, primitive assembly, shader export, scan converter, and VGT constants.
- Command processor paths use `CP` registers for rings, DMA/indirect buffer state, interrupts, queues, microcode, and status.
- Shader and compute support uses `SQ`, `SPI`, `COMPUTE`, `GDS`, `LDS`, and wave debug constants to configure execution resources or inspect wave state.
- Power, clock, reset, and firmware-related code can use `RLC`, `GRBM`, `CGTT`, `CGTS`, and related constants.
- Performance monitoring and diagnostics use the many `PERFCOUNTER`, `DEBUG`, `THREAD_TRACE`, and manually preserved register definitions.

Because this file exposes plain macros, integration errors usually surface as incorrect register access at the call site rather than as type errors in the header itself.

## Risks

- Incorrect numeric offsets can cause writes to the wrong hardware register, which may hang the GPU, corrupt rendering state, break compute dispatch, or make recovery paths unreliable.
- Renaming a macro is a source-breaking API change for all driver code that includes this generation-specific register map.
- Adding duplicate names with different values, or copying values from a neighboring GPU generation, can create subtle generation-specific regressions.
- The `mm...` versus `ix...` prefix distinction matters. Using an indexed register offset through a direct MMIO helper, or the reverse, can produce invalid reads/writes even when the numeric value looks plausible.
- The manually added legacy block is especially sensitive because it likely exists to preserve compatibility with older code paths or older register naming. Removing it can break less obvious call sites such as debug, perf counter, or power-management paths.
- Since the header has no type checking, build success is not sufficient evidence that the register map is semantically correct.

## Test/Build Signals

Useful build signals are compile-time and integration-oriented:

- A kernel or module build that includes the AMDGPU GFX 6.0 path verifies macro availability and catches missing or renamed symbols.
- Warnings from duplicate macro definitions, if introduced by future edits or include-order changes, would be important because this file is a preprocessor namespace.
- Static searches for key prefixes such as `mmCB_`, `mmCP_`, `mmRLC_`, `mmSPI_`, `mmSQ_`, and `ixSQ_` can validate whether call sites still reference expected definitions.

Runtime validation requires hardware or register-level tests:

- Basic modesetting, ring initialization, command submission, and GPU reset on a GFX 6.0/Southern Islands device exercise the most critical CP, GRBM, RLC, CB, DB, SPI, SQ, and VGT definitions.
- Piglit/DRM rendering tests and compute dispatch tests can catch broken pipeline or shader register programming.
- Perf counter, debugfs, wave inspection, and thread trace paths are relevant for the debug and performance-monitoring constants.

No standalone unit test can fully validate this header because its correctness is defined by the external hardware register specification and by how callers use each offset.
