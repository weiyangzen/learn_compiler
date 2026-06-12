# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_2_offset.h

## Purpose

This generated AMDGPU register header publishes the SDMA 4.4.2 register offsets for the `aid_sdma_insts_sdma0_sdmadec` address block, whose documented base address is `0x4980`. It is a data-only C preprocessor contract: the file defines symbolic register offsets and matching base-index constants for driver code that programs or inspects the SDMA engine.

The header contains no executable C logic. Its value is the stable mapping between SDMA register names and their hardware offsets for this ASIC generation.

## Important APIs/Data Structures

- Include guard: `_sdma_4_4_2_OFFSET_HEADER`.
- Core SDMA register macros such as `regSDMA_UCODE_ADDR`, `regSDMA_UCODE_DATA`, `regSDMA_VM_CNTL`, `regSDMA_STATUS_REG`, `regSDMA_CNTL`, and `regSDMA_GB_ADDR_CONFIG` define the main engine, firmware, VM, status, power, error, performance counter, UTCL1, virtualization, and scratch-register offsets.
- Queue/context register groups define repeated ring-buffer and indirect-buffer programming surfaces:
  - `regSDMA_GFX_*` for the graphics SDMA queue.
  - `regSDMA_PAGE_*` for the page SDMA queue.
  - `regSDMA_RLC0_*` through `regSDMA_RLC7_*` for eight RLC queue contexts.
- Each register offset has a companion `*_BASE_IDX` macro. In this file every companion value is `0`, selecting base-table entry 0 for the consumer register-access helpers.
- The file has 541 register offset macros and 541 matching `_BASE_IDX` macros, ending with `regSDMA_RLC7_MIDCMD_CNTL` at offset `0x03e3`.

## Control Flow

There is no runtime control flow in this header. The logical flow follows the hardware register layout:

1. The file starts with global SDMA engine registers from microcode loading, VM context, virtualization, status, power, error reporting, performance counters, UTCL1, RAS, clock control, and global control/address configuration.
2. The `GFX` queue block begins at `regSDMA_GFX_RB_CNTL` (`0x0080`) and describes ring-buffer base/read/write pointers, write-pointer polling, indirect-buffer controls, doorbell registers, context status, preemption, AQL, minor pointer update, and mid-command save/restore registers.
3. The `PAGE` queue block begins at `regSDMA_PAGE_RB_CNTL` (`0x00d8`) and mirrors the same queue-control pattern for paging work.
4. The `RLC0` through `RLC7` blocks repeat the same ring-buffer, indirect-buffer, doorbell, status, context-save, preemption, AQL, minor pointer update, and mid-command register pattern across eight RLC contexts.

The repeated groups are offset tables, not loops. Any iteration over queues is implemented by consumer code that selects the correct macro set or generated register table.

## Dependencies

This file depends only on the C preprocessor. It includes no Linux headers and declares no functions, types, or enums.

Consumers normally pair this offset header with the matching SDMA 4.4.2 shift/mask header so a register offset such as `regSDMA_GFX_RB_CNTL` can be combined with the bitfield masks for that register. It is also expected to be included by AMDGPU SDMA initialization, queue management, reset, power, debug, and error-handling code for the corresponding ASIC family.

## Integration Points

- AMDGPU register read/write helpers consume the `reg...` offset macros and the `*_BASE_IDX` values to address the correct MMIO register aperture.
- Firmware loading and validation paths use the microcode-related offsets, including `regSDMA_UCODE_ADDR`, `regSDMA_UCODE_DATA`, and `regSDMA_UCODE_CHECKSUM`.
- VM and memory-management setup integrates through `regSDMA_VM_CNTL`, context registers, UTCL1 status/invalidation registers, physical-address registers, and `regSDMA_GB_ADDR_CONFIG`.
- Queue bring-up integrates through the `GFX`, `PAGE`, and `RLC*` ring-buffer/IB/doorbell/status/preemption register groups.
- Diagnostics and reliability code can use status, error-log, EDC, RAS, UE error, GPU IOV violation, scratch RAM, and performance-counter offsets.
- Power and clock management code can use `regSDMA_POWER_GATING`, PGFSM registers, idle/power control registers, ULV control, clock status, and clock control offsets.

## Risks

- The constants are generated hardware data. An incorrect offset or base index will compile cleanly but may read or write the wrong SDMA register at runtime.
- The file has many repeated queue groups with similar names. A consumer can accidentally mix `GFX`, `PAGE`, or `RLCn` macros and still build, producing queue programming bugs that are hard to detect statically.
- All `_BASE_IDX` values are `0`; if the surrounding base-address table changes for this ASIC, stale constants would silently target the wrong MMIO aperture.
- Register semantics are not described here. Consumers must rely on the matching shift/mask header and hardware programming sequences for valid field values, ordering, reset timing, and doorbell behavior.
- Because this is an ASIC-specific header, reusing these offsets for a different SDMA generation risks subtle hardware breakage even when register names look compatible.

## Test/Build Signals

- Normal kernel builds validate syntax, include-guard behavior, and only the macro names referenced by compiled AMDGPU code.
- There are no direct unit tests or runtime assertions in this header.
- Practical validation comes from AMDGPU SDMA probe, firmware loading, ring initialization, command submission, VM paging, reset, suspend/resume, SR-IOV, RAS/error-injection, and performance-counter test coverage on SDMA 4.4.2 hardware.
- Static review can compare the one-to-one pairing of register macros and `_BASE_IDX` macros, and can compare this offset header against the matching shift/mask file and AMD register-generation inputs.
