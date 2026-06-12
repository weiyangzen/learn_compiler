# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_5_0_0_offset.h

## Purpose

This header defines register offsets and base-index macros for the AMD OSSSYS 5.0.0 register block. It maps named IH and SEM registers to offsets relative to the documented `osssys_osssysdec` address block with base address `0x4280`.

The file is a generated hardware address contract. It does not describe field layouts; companion shift/mask headers provide those. Consumers use the `mm...` offset macros and `..._BASE_IDX` macros to issue register reads and writes through AMDGPU register access helpers.

## Important APIs/Data Structures

The API surface is a flat set of preprocessor constants:

- `mm<REGISTER>` gives the register offset within the OSSSYS 5.0.0 address block.
- `mm<REGISTER>_BASE_IDX` gives the register base index. Every entry in this file uses base index `0`.

Major address ranges include:

- `0x0000` to `0x001f`: IH VMID LUT and multimedia VMID LUT entries for VMID 0 through 15.
- `0x0020` to `0x0027`: `IH_COOKIE_0` through `IH_COOKIE_7`.
- `0x0040` to `0x007f`: early SEM request input registers and part-0 last marker.
- `0x0080` to `0x009f`: IH ring buffer 0, ring 1, and ring 2 control, base, read pointer, write pointer, and doorbell read-pointer offsets.
- `0x00a5` and `0x00c0` onward: IH version, control, status, performance counters, DSM matching, interrupt rate limiting, VF ring status, flood/storm controls, clock control, interrupt flags, last interrupt info, scratch, credit, IOV violation, MMHUB, memory power, and part-2 marker registers.
- `0x0100` to `0x017f`: SEM clock/configuration, UTC/UTCL2, MCIF, performance, mailbox, IOV, outstanding threshold, memory power, and part-2 marker registers.
- `0x0180` to `0x019f`: IH active function, virtual reset, client configuration, client ID remap, MMHUB, interrupt drop matching, and part-1 marker registers.
- `0x01a0` to `0x01bf`: SEM active function, virtual reset, response registers for engines, SEM remap, atomic operation LUT, EDC, MMHUB, and part-1 marker registers.

There are no C data structures. The macros form a register address table for generated or hand-written driver logic.

## Control Flow

There is no runtime control flow. The file only performs preprocessor guarding:

1. If `_osssys_5_0_0_OFFSET_HEADER` is not already defined, define it.
2. Emit register offset and base-index macros.
3. End the include guard.

Runtime control flow is supplied by downstream code that selects register names, passes offsets into read/write helpers, and combines the offsets with matching field masks.

## Dependencies

This header has no `#include` directives and no direct type dependencies. It depends on the OSSSYS 5.0.0 hardware register map and on the AMDGPU register-access convention that `mm` names are offsets, while `BASE_IDX` selects the register base.

Correct use depends on pairing it with the matching OSSSYS 5.0.0 shift/mask header. Pairing this offset file with masks from another hardware revision can compile successfully while programming or decoding the wrong register semantics.

## Integration Points

This file integrates wherever AMDGPU code needs OSSSYS 5.0.0 register addresses:

- IH ring initialization and servicing, including ring 0, ring 1, and ring 2 offsets for control, base, read/write pointers, writeback address registers, and doorbell read pointers.
- Interrupt metadata handling through cookie registers, last interrupt info, interrupt flags, flood/drop status, and rate limiting registers.
- SR-IOV and virtualization support through VF ring status, active function ID, virtual reset request, client configuration, and client ID remap registers.
- Diagnostics and reliability through GPU IOV violation logs, cookie record violation logs, credit status/error, MMHUB error, and scratch/status registers.
- SEM block programming through mailbox, UTC, UTCL2, MCIF, response, remap, atomic operation, EDC, outstanding threshold, and power-control register addresses.

The part marker registers such as `mmIH_REGISTER_LAST_PART0`, `mmIH_REGISTER_LAST_PART1`, `mmIH_REGISTER_LAST_PART2`, and corresponding SEM markers define visible boundaries in the generated address map and help maintain table completeness.

## Risks

The primary risk is using an offset with the wrong ASIC generation. The macro names are similar across OSSSYS versions, and many offsets remain plausible, so mismatches may compile cleanly but access incorrect hardware registers.

Address gaps are meaningful. For example, the map jumps between register families and omits unused or reserved locations. Filling gaps by inference would be unsafe.

The base address comment indicates `0x4280`, but the macros themselves are relative offsets. Driver code must use the expected register helper path rather than treating these values as full byte addresses.

Every `BASE_IDX` is `0` in this file. If later generated maps introduce nonzero base indices, code that assumes a constant base index instead of using the macro would be fragile.

Several offsets address security- and virtualization-relevant registers, including virtual reset, active function ID, VF status, client remapping, IOV violation logging, and SEM response/remap paths. Incorrect offsets in these regions can break isolation, recovery, or interrupt attribution.

## Test/Build Signals

There are no standalone tests for this header. Useful signals include:

- Successful compilation of AMDGPU code paths that include OSSSYS 5.0.0 register definitions.
- No macro redefinition or missing-symbol diagnostics when paired with the matching shift/mask header.
- Runtime validation on matching hardware through IH ring setup, interrupt delivery, VF/PF interrupt routing, SEM mailbox behavior, reset handling, and suspend/resume paths.
- Register dump or trace comparisons against the OSSSYS 5.0.0 hardware specification, especially around ring offsets, virtualization registers, and SEM address ranges.
