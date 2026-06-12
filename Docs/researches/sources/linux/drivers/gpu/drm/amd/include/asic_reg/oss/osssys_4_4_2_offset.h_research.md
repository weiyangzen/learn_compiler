# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_offset.h

## Purpose

This header is a generated-style register offset catalog for the AMD OSSSYS 4.4.2 block. It maps named interrupt handler registers to numeric offsets within the `aid_osssys_osssysdec` address block, whose documented base address is `0x4280`.

The file does not describe register fields. It supplies the address half of register programming, while a corresponding shift/mask header supplies bitfield layout. Driver code combines these offset macros with register-access helpers to read and write OSSSYS IH and limited SEM registers for this IP generation.

## Important APIs/Data Structures

The file exposes C preprocessor constants. There are no functions, structs, enums, or executable statements. Its public macro pattern is:

- `reg<REGISTER>`: register offset within the OSSSYS block.
- `reg<REGISTER>_BASE_IDX`: register base-index selector used by AMDGPU register access macros.

The file defines 116 register-offset macros and 116 matching `BASE_IDX` macros. All listed `BASE_IDX` values are `0`, indicating that these registers are addressed through the same base-index slot in the generated register framework.

Important register families include:

- VMID/PASID lookup tables: `regIH_VMID_0_LUT` through `regIH_VMID_15_LUT` at `0x0000` to `0x000f`, plus `_MM` variants at `0x0010` to `0x001f`.
- Interrupt cookies: `regIH_COOKIE_0` through `regIH_COOKIE_7` at `0x0020` to `0x0027`.
- Ring buffer controls and pointers: `regIH_RB_CNTL`, `regIH_RB_BASE`, `regIH_RB_BASE_HI`, `regIH_RB_RPTR`, `regIH_RB_WPTR`, writeback pointer address registers, doorbell read pointer, and ring1 equivalents.
- IH control/status/performance and filtering registers: `regIH_VERSION`, `regIH_CNTL`, `regIH_CNTL2`, `regIH_STATUS`, `regIH_PERFMON_CNTL`, `regIH_DSM_MATCH_*`, `regIH_LIMIT_INT_RATE_CNTL`, and VF ring status registers.
- Interrupt flood, storm, clock, flag, last-interrupt, credit, violation, MMHUB, and memory-power registers in the `0x00d5` to `0x00f1` range.
- A small SEM mailbox region: `regSEM_MAILBOX`, `regSEM_MAILBOX_CLEAR`, and `regSEM_REGISTER_LAST_PART2`.
- Virtualization/client configuration and drop-match registers in the `0x0180` to `0x019f` range, ending with `regIH_MMHUB_CNTL` and `regIH_REGISTER_LAST_PART1`.

The header also contains MIT-style AMD copyright/license text and an include guard `_osssys_4_4_2_OFFSET_HEADER`.

## Control Flow

There is no runtime control flow. The include guard is the only compile-time guard. In consumer code, the operational flow is:

1. Include this offset header for OSSSYS 4.4.2.
2. Include or otherwise pair it with field macros for the same hardware generation.
3. Pass `regIH_*` or `regSEM_*` and the matching `_BASE_IDX` to AMDGPU register access helpers.
4. Compose or decode register values using separate shift/mask definitions.

Because this file only provides offsets, it cannot independently validate whether a register should be read-only, write-only, clear-on-write, or sequenced with another register.

## Dependencies

The header has no direct `#include` dependencies and requires no C type definitions. Its implicit dependencies are:

- The AMDGPU register access framework that understands `reg...` and `reg..._BASE_IDX` macros.
- The OSSSYS 4.4.2 hardware address map, including the `aid_osssys_osssysdec` base address `0x4280`.
- Matching shift/mask definitions for the same IP generation when software needs to manipulate bitfields.

The register names overlap heavily with other OSSSYS versions, so consumers must select the version-specific include path using ASIC/IP version dispatch rather than mixing headers by similar symbol names.

## Integration Points

This file integrates with low-level AMDGPU interrupt handling and virtualization support. Likely consumers are IP-version-specific OSS/IH code paths that:

- Program IH VMID LUTs and interrupt cookie handling.
- Initialize interrupt ring base addresses, read/write pointers, writeback addresses, and doorbell handling.
- Poll or clear IH status, overflow, flood, storm, and last-interrupt state.
- Configure interrupt matching, rate limiting, drop matching, client credit, and client ID remapping.
- Handle PF/VF active-function state, virtual reset requests, and VF ring status for SR-IOV environments.
- Touch the limited SEM mailbox offsets exposed by this 4.4.2 map.

The `BASE_IDX` macros are part of the integration contract with generated AMD register-access macros: even though every value is currently `0`, consumers should use the named macro rather than inlining the base selector.

## Risks

The highest risk is version skew. A 4.4.2 offset may have the same register name as another OSSSYS generation but point to a different location, or a register may be absent/present only in one generation. Using this header with non-4.4.2 shift/mask definitions can compile while still programming the wrong bits at the wrong offsets.

Other risks:

- The base address appears only as a comment, not a macro; driver register helpers must supply the block base from elsewhere.
- This file omits field definitions and access semantics, so it does not communicate reserved bits, write-one-to-clear behavior, or read side effects.
- The exposed SEM coverage is narrow compared with older broader SEM field catalogs; consumers must not assume every SEM register from another generation is addressable here.
- All `BASE_IDX` values are `0`; future generated headers for other blocks may not share that property, so copy-pasting access code should keep symbolic base-index usage.
- Marker registers such as `regIH_REGISTER_LAST_PART*` and `regSEM_REGISTER_LAST_PART2` look like ordinary offsets but primarily delimit generated register ranges.

## Test/Build Signals

This file has no self-contained tests. The strongest build signal is successful compilation of AMDGPU code paths that include OSSSYS 4.4.2 register definitions and reference these `reg...` symbols.

Useful validation signals are:

- A kernel or AMDGPU subset build for hardware/IP configurations that select OSSSYS 4.4.2.
- Static checks that each `reg...` macro has exactly one matching `reg..._BASE_IDX` macro and that no register names are duplicated.
- Comparison against the generated hardware register source or register specification for the `aid_osssys_osssysdec` block.
- Runtime validation on matching hardware that interrupts are delivered, ring pointers advance, overflow/flood status is readable, virtual-function status is coherent, and register writes land in the expected OSSSYS block.
