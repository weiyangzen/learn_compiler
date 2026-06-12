# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_offset.h

## Purpose

This header defines the register offset map for AMD VCN 4.0.3 hardware blocks. It is a generated-style ASIC register file: it contains no executable code, but provides preprocessor constants that other AMD GPU driver code can use to address UVD/VCN, JPEG, JRBC, JMI, memory, interrupt, clock-gating, power-gating, scheduler, and indirect register spaces consistently.

The file is protected by `_vcn_4_0_3_OFFSET_HEADER` and carries AMD's permissive license notice. Its comments split the register map into address blocks, each with a documented base address, followed by `#define` constants for offsets within that block. Direct MMIO-style entries use `reg...` names and pair each offset with a matching `..._BASE_IDX` selector. Indirect register entries use `ix...` names and do not carry a base-index companion.

## Important APIs/data structures

The public API is the macro namespace itself:

- `regUVD_*`, `regJPEG_*`, `regUVD_JRBC*_*`, `regUVD_JMI*_*`, `regUVD_MMSCH_*`, `regUVD_PGFSM_*`, and related names define direct register offsets.
- Each direct `reg...` offset has a corresponding `reg..._BASE_IDX` macro. In this file those base-index values are either `1` or `0`, with 750 base-index definitions using `1` and 336 using `0`.
- `ixUVD_*` names define indirect-register indices in the `uvdctxind` and `lmi_adp_indirect` blocks.
- The file has 2,367 lines, 1,086 direct register offset macros, 1,086 matching direct-register base-index macros, and 42 indirect `ix...` macros.

The address-block comments are part of the practical data model. The direct blocks are:

- `aid_uvd0_uvddec` at base `0x1fb00`
- `aid_uvd0_ecpudec` at base `0x1fe00`
- `aid_uvd0_uvd_mpcdec` at base `0x1ff30`
- `aid_uvd0_uvd_rbcdec` at base `0x1ff90`
- `aid_uvd0_lmi_adpdec` at base `0x20090`
- `aid_uvd0_uvd_jpeg0_jpegnpdec` at base `0x20f00`
- `aid_uvd0_uvd_jpeg_sclk0_jpegnpsclkdec` at base `0x21000`
- `aid_uvd0_uvd_jrbc0_uvd_jrbc_dec` at base `0x21100`
- `aid_uvd0_uvd_jmi0_uvd_jmi_dec` at base `0x21180`
- `aid_uvd0_uvd_jmi_common_dec` at base `0x21300`
- `aid_uvd0_uvd_jpeg_common_dec` at base `0x21400`
- `aid_uvd0_uvd_jpeg_common_sclk_dec` at base `0x21480`
- `aid_uvd0_uvd_pg_dec` at base `0x1f800`
- `aid_uvd0_mmsch_dec` at base `0x20d00`
- `aid_uvd0_slmi_adpdec` at base `0x21c00`
- `aid_uvd0_vcn_edcc_dec` at base `0x21d20`
- `aid_uvd0_uvd_jrbc1` through `aid_uvd0_uvd_jrbc7` at bases `0x1e000` through `0x1e600`
- `aid_uvd0_uvd_jmi1` through `aid_uvd0_uvd_jmi7` at bases `0x1e080` through `0x1e680`

The indirect blocks are `uvdctxind` and `lmi_adp_indirect`, both documented with base address `0x0`.

## Control flow

There is no runtime control flow. The only compile-time flow is the include guard:

1. If `_vcn_4_0_3_OFFSET_HEADER` is not defined, the header defines it.
2. The preprocessor exposes all offset and base-index macros.
3. The closing `#endif` ends the guarded region.

The effective consumer flow is driven by macro expansion. Driver code includes this file, combines a register offset with its matching base index through the AMD register-access helpers, and the compiler substitutes integer constants for hardware access paths. Indirect `ix...` definitions are intended for indirect-index register access rather than the direct `reg...` base-index path.

## Dependencies

This header has no `#include` directives and no type, enum, function, or structure dependencies. Its dependencies are external and contractual:

- Consumers must know how to interpret AMD register offsets and `BASE_IDX` values.
- Consumers must include the matching bitfield/mask headers when they need field-level definitions; this file only provides offsets and indices.
- Build configuration must select the VCN 4.0.3 register map for compatible hardware. The filename and macro names encode that hardware generation.

## Integration points

The integration boundary is the AMD DRM register-access layer that consumes `reg...` and `..._BASE_IDX` macros. Register names cover several functional areas:

- Top-level UVD/VCN control, clock gating, interrupt enable/status/ack, firmware messaging, ring buffers, status, semaphores, and context IDs.
- ECPU/VCPU control, cache, trap, timer, signature, and scratch registers.
- RBC/JRBC ring-buffer and indirect-buffer controls, including replicated JRBC0 through JRBC7 register windows.
- JMI memory-interface and JPEG memory-control windows, including replicated JMI0 through JMI7 register windows.
- JPEG engine control/status, tiling, command, soft reset, context, and CRC-related registers.
- MMSCH scheduler registers for command, response, queue, database, and doorbell-like coordination.
- Power-gating, SLC/LMI adapter, EDCC, CRC, and memcheck indirect controls.

Because many replicated register windows share the same suffixes with numbered prefixes, maintainers can compare JRBC/JMI instances mechanically. The base-address comments document the physical grouping, while the macro offsets remain the values that C code uses.

## Risks

- Offset drift is high impact. A wrong constant can make the driver read or write the wrong hardware register, causing hangs, bad firmware handshakes, broken decode/encode/JPEG paths, or memory corruption symptoms.
- The `reg...` and `reg..._BASE_IDX` pairs must stay synchronized. Renaming or deleting only one side can break register helper macros at compile time or, worse, select the wrong register aperture at runtime.
- Several logical names intentionally alias the same offset, especially clock-gating groups such as `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL`. A deduplication cleanup could incorrectly remove useful semantic aliases.
- The replicated JRBC/JMI blocks are repetitive and easy to edit inconsistently. Any change should be treated as generated register-data maintenance rather than hand refactoring.
- Indirect `ix...` macros do not have `BASE_IDX` companions. Treating them as direct `reg...` offsets would mix two register access modes.
- The file does not define bit masks, reset values, or access permissions, so users must not infer field layout or writability from these offsets alone.

## Test/build signals

Useful signals for this file are mostly compile-time and integration-level:

- A kernel or AMDGPU build that includes VCN 4.0.3 support should compile without missing-register or missing-`BASE_IDX` macro errors.
- Static checks can verify that each direct `reg...` macro has a matching `reg..._BASE_IDX`; this file currently presents balanced counts of 1,086 direct offsets and 1,086 direct base-index definitions.
- Hardware or driver bring-up tests should exercise VCN firmware load, ring setup, interrupts, decode/encode submission, JPEG paths, power/clock gating, and reset/recovery paths that consume these offsets.
- For indirect registers, validation should cover context-indirect scratch/control access and LMI adapter CRC/memcheck access paths, because they use `ix...` indices rather than direct register macros.
- There are no local unit tests embedded in the file; regressions usually surface as build failures from missing macros or as runtime GPU/VCN failures on matching ASICs.
