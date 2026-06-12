# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_1_offset.h

## Purpose

This header is an AMDGPU ASIC register offset map for the graphics core (GC) 9.4.1 register layout. It gives symbolic `mm...` constants for memory-mapped GC registers and matching `..._BASE_IDX` constants so driver code can address the correct hardware registers without embedding numeric offsets directly.

The file is declarative generated-style data. It contains the AMD permissive license block, an include guard, address-block comments, and preprocessor `#define` constants. It has no C functions, no runtime state, and no executable logic.

## Important APIs/Data Structures

The public interface is the macro set of register offsets and base-index values:

- Include guard: `_gc_9_4_1_OFFSET_HEADER`.
- `gc_grbmdec`, base address `0x8000`: GRBM control, power, status, soft reset, interrupt, trap, read/write/IOV error, chip revision, RSMU, UTCL2 invalidation range, fence range, and GRBM scratch registers.
- `gc_cppdec2`, base address `0xc600`: command processor front-end and dispatch EDC counters for CPF, CPG, CPC, and DC state/restore/invocation paths.
- `gc_gdsdec`, `gc_shsdec`, `gc_sqdec`, `gc_tpdec`, `gc_tcdec`, and `gc_ea_gceadec2`: EDC/ECC counter register offsets for GDS, SPI, SQC/SQ, TA/TD, TCP/TCI/TCC/TCA, and GCEA blocks.
- `gc_gfxudec`, base address `0x30000`: generic scratch registers and `mmGRBM_GFX_INDEX`, which selects targeted graphics instances, shader arrays, and shader engines for indexed register access.
- `gc_utcl2_atcl2dec` and `gc_utcl2_vml2pfdec`: ATC L2 cache DSM index/control registers and VML2/UTCL2 ECC index/control registers.
- `gc_rlcpdec`, base address `0x3b000`: RLC EDC counter offsets.

Most `_BASE_IDX` constants are `0`. The `gc_gfxudec` scratch/`GRBM_GFX_INDEX` registers and `gc_rlcpdec` RLC EDC registers use base index `1`, so consumers must not assume a uniform base index across this header.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard that prevents duplicate inclusion.

The logical flow is the register ordering: address-block comments group offsets by hardware decoder, and consumers expand the macros into numeric register identifiers when building register read/write expressions. A typical consumer reads or writes a register named here, then uses the companion shift/mask header to interpret or construct the register value.

## Dependencies

This file has no `#include` directives and does not depend on kernel types or helper macros directly. Its practical dependencies are external:

- AMDGPU register-access helpers must know how to combine `mm...` offsets and `..._BASE_IDX` values with the active SOC/ASIC register aperture.
- The companion GC 9.4.1 shift/mask header is needed to interpret fields in many of the EDC/ECC, GRBM, UTCL2, VML2, and GCEA registers named here.
- Hardware register-generation data is the effective source of truth for the numeric offsets, base-index assignments, and address-block grouping.

## Integration Points

This header integrates with AMDGPU code paths that initialize, query, or diagnose GC 9.4.1 hardware. The strongest integration points are:

- GRBM bring-up and diagnostics, including status polling, soft reset, trap/error handling, clock/power controls, and scratch-register access.
- Graphics-instance targeting through `mmGRBM_GFX_INDEX`, where writes may target a specific instance, shader array, shader engine, or broadcast domain.
- EDC/ECC monitoring for command processor, GDS, shader, texture, cache, GCEA, UTCL2/VML2, and RLC blocks.
- UTCL2 invalidation and cache/ECC indexing flows that need the ATC L2, VML2, walker, and UTCL2 index/control offsets.
- Hardware-health and RAS-style diagnostics that aggregate single-error-corrected and double-error-detected counters across GC subblocks.

Because this file supplies addresses only, correct integration requires using the matching GC 9.4.1 field definitions and selecting it only for hardware with the GC 9.4.1 layout.

## Risks

- A wrong offset or base index can redirect MMIO reads or writes to the wrong register, causing incorrect diagnostics, bad reset/power behavior, or unintended hardware programming.
- The file defines many similarly named EDC counter families; copy or generation errors can be subtle, especially where related counters are adjacent but not perfectly contiguous.
- `mmTA_EDC_CNT` appears in two `gc_tpdec` sections with the same value and base index. This is harmless as an identical macro redefinition in generated headers, but it is a maintenance signal that consumers should rely on macro names rather than address-block position.
- Base index values are mixed: most registers use `0`, but `gc_gfxudec` and `gc_rlcpdec` entries use `1`. Shared register code must preserve the per-register base index.
- The offset header does not encode field widths, reset values, side effects, or read/clear semantics; callers need the proper mask/default documentation before modifying registers.

## Test/Build Signals

Useful validation signals are mostly compile and hardware bring-up signals:

- AMDGPU code that includes this header builds with all referenced `mm...` and `..._BASE_IDX` names resolved.
- Static consistency checks can verify that offset macros have matching `_BASE_IDX` macros and that expected companion field macros exist in the GC 9.4.1 shift/mask header.
- Driver initialization on GC 9.4.1 hardware reaches graphics bring-up without invalid MMIO accesses or GRBM status/reset regressions.
- Runtime diagnostics report plausible EDC/ECC counter values for GC subblocks such as CP, GDS, SPI, SQ/SQC, TA/TD, TCP/TCC, GCEA, UTCL2/VML2, and RLC.
- Register-generation validation, if available, should compare these offsets and base indices against the authoritative AMD hardware register database.
