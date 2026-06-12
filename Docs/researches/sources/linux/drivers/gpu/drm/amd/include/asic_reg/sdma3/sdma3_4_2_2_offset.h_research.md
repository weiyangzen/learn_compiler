# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma3/sdma3_4_2_2_offset.h

## Purpose
This header is the SDMA3 4.2.2 register-offset map for AMD GPU SDMA instance 3. It defines symbolic `mmSDMA3_*` offsets relative to the `sdma3_sdma3dec` address block, whose comment records base address `0x79000`, so driver code can refer to named hardware registers instead of raw MMIO offsets.

The file is declarative rather than executable: it contributes preprocessor constants that are consumed by AMDGPU register access code and paired register field-mask headers.

## Important APIs/Data Structures
- Include guard: `_sdma3_4_2_2_OFFSET_HEADER`.
- Register offset macros: each `mmSDMA3_*` macro maps a register name to a hexadecimal register offset.
- Base-index macros: each register has a matching `*_BASE_IDX` macro, and all values in this file are `1`, identifying the register base table/index used by AMDGPU MMIO helpers.
- Global SDMA control/status register families include microcode access, VM context control, virtualization controls, power and clock controls, status registers, UTCL1/XNACK handling, EDC/error logging, physical address capture, atomic controls, performance counters, and GPU IOV violation logs.
- Queue/context register windows are repeated for `GFX`, `PAGE`, and `RLC0` through `RLC7`. These windows define ring-buffer, indirect-buffer, doorbell, context status, watermark, preemption, write-pointer polling, AQL, minor pointer update, and mid-command data/control registers.

## Control Flow
There is no runtime control flow in this header. Its compile-time flow is simple: the include guard admits the declarations once, then a flat sequence of `#define` directives exposes the SDMA3 register map.

At runtime, consuming code uses these constants as inputs to register read/write helpers. A typical SDMA queue setup path would program ring-buffer base and pointer registers, configure indirect-buffer registers, set doorbell and poll addresses, then observe status or context-status registers. This file supplies the offsets for those operations but does not implement the sequencing.

## Dependencies
- The header has no `#include` dependencies and defines no C types or functions.
- It depends on the AMD GPU hardware register naming convention where `mm` prefixes identify memory-mapped registers and `_BASE_IDX` selects an MMIO base index.
- It is expected to be used with companion bitfield definitions, especially the same-generation SDMA shift/mask header, which supplies field-level masks for the registers named here.
- It depends on generated ASIC register-map accuracy: driver correctness follows the hardware specification encoded by these numeric offsets.

## Integration Points
- Integrated by AMDGPU SDMA implementation code that needs SDMA3 4.2.2 register addresses for firmware loading, queue initialization, VM/UTCL1 behavior, power management, error handling, virtualization, and diagnostics.
- The `GFX`, `PAGE`, and `RLC*` register windows align with SDMA queues/contexts. Their regular spacing lets driver code select the correct symbolic register for a queue class without embedding raw offsets.
- The `_BASE_IDX` constants connect these offsets to AMDGPU register access macros that combine a base index with the register offset before issuing MMIO reads or writes.
- The global block starts at offset `0x0000`, queue windows begin at `GFX` `0x0080`, `PAGE` `0x00d8`, and continue through `RLC7` ending near `0x03e1`, which defines the local SDMA3 register aperture covered by this header.

## Risks
- Any incorrect offset silently targets the wrong hardware register, which can break firmware loading, queue execution, memory translation, or preemption without producing a C compile error.
- The repeated queue windows are highly regular but not identical in all details, so consumers should use the named macros instead of deriving offsets by hand.
- This header gives offsets only; using an offset without the matching shift/mask definitions can corrupt unrelated register fields.
- The file is hardware-generation specific. Reusing these definitions for a different SDMA generation or instance risks mismatched register programming.
- Since all `_BASE_IDX` values are fixed at `1`, a future register-base layout change would require regenerating or auditing the whole file rather than patching isolated consumers.

## Test/Build Signals
- Build coverage comes from compiling AMDGPU code paths that include this header and reference its `mmSDMA3_*` macros.
- Functional signals are hardware-facing: successful SDMA firmware access, queue creation, ring/IB execution, doorbell handling, VM fault behavior, preemption, and error/status reporting on ASICs that use SDMA3 4.2.2.
- Static review can check that each register offset macro has a corresponding `_BASE_IDX` macro; this file contains 507 register offsets and 507 matching base-index macros.
- There are no standalone unit tests implied by this header because it has no executable logic.
