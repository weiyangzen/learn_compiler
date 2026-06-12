# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h

## Purpose

This generated AMDGPU register header maps SDMA1 4.2.2 register names to offsets within the `sdma1_sdma1dec` block. The block base address is documented as `0x6180`, and the file defines `mmSDMA1_*` offset macros plus paired `mmSDMA1_*_BASE_IDX` macros.

It is the SDMA1 4.2.2 counterpart to older SDMA1 offset headers, carrying a larger queue map and minor register differences while keeping the symbolic `mmSDMA1_*` interface used by AMDGPU code.

## Important APIs/Data Structures

- Include guard: `_sdma1_4_2_2_OFFSET_HEADER`.
- Address macros: `mmSDMA1_UCODE_ADDR`, `mmSDMA1_VM_CNTL`, `mmSDMA1_CNTL`, `mmSDMA1_STATUS_REG`, `mmSDMA1_UTCL1_CNTL`, `mmSDMA1_PERFMON_CNTL`, and the full `mmSDMA1_*` offset set for this version.
- Base-index macros: every register has a paired `mmSDMA1_*_BASE_IDX`, all defined as `0`.
- Public/common register region: offsets `0x0000` through `0x0062` cover microcode, VM, virtualization, context/public register classification, power/clock/control, status, EDC, atomic, UTCL1, error logging, perf counters, IOV logs, ULV, and EA DBIT registers.
- SDMA1 4.2.2-specific difference visible in this file: `mmSDMA1_GPU_IOV_VIOLATION_LOG2` appears at `0x0062`.
- Queue-context regions: GFX, PAGE, and RLC0 through RLC7 are present, each with a repeated ring/IB/context/doorbell/status/mid-command register pattern.

## Control Flow

There is no runtime control flow. The header supports compile-time expansion of symbolic register names into offsets. Register access code combines these macros with the SDMA1 4.2.2 base address and the AMDGPU register access convention.

The file proceeds from common engine registers into queue-context blocks. Compared with the SDMA1 4.0 offset map, this version expands RLC queue coverage beyond RLC0 and RLC1, and the RLC block offsets are not simply the same as the 4.0 offsets.

## Dependencies

This header has no direct includes. It depends on the selected ASIC generation matching SDMA1 4.2.2 and on AMDGPU register access helpers that understand the `mm...` and `..._BASE_IDX` convention.

It should be paired with SDMA1 4.2.2-compatible shift/mask and default metadata where available. Pairing this offset map with SDMA1 4.0 bitfield or default headers should be treated cautiously because same-named registers can have different addresses, available queues, or fields.

## Integration Points

The common register macros integrate with SDMA1 4.2.2 initialization, microcode loading, VM and virtualization handling, power and clock setup, status/error handling, atomic operations, UTCL1 configuration, and performance monitoring.

The expanded queue macros integrate with ring management for GFX, PAGE, and eight RLC queues. Each queue block exposes ring-buffer base/control/read-pointer/write-pointer registers, write-pointer polling, IB registers, doorbells, status/logging, watermarks, context-save addresses, preempt controls, AQL controls, minor pointer update, and mid-command registers.

The `GPU_IOV_VIOLATION_LOG` and `GPU_IOV_VIOLATION_LOG2` offsets are integration points for virtualization/security diagnostics on SDMA1 4.2.2 hardware.

## Risks

- The base address is `0x6180`, not the SDMA1 4.0 base of `0x5180`. Selecting the wrong offset header can direct register access to the wrong block.
- The macro names intentionally overlap with other SDMA1 versions. Including multiple version headers in one translation unit can create redefinition conflicts or silently select the wrong map depending on include ordering.
- RLC queue layout differs from SDMA1 4.0. Code that assumes RLC0 begins at the 4.0 offset or that only RLC0/RLC1 exist will not correctly cover SDMA1 4.2.2.
- The header only defines offsets; it does not validate register field values, access permissions, reserved fields, or queue availability on a specific SKU.

## Test/Build Signals

- Build signal: selected AMDGPU sources for SDMA1 4.2.2 should compile with these macros and without version-header conflicts.
- Static signal: queue-management code should reference the expected GFX, PAGE, and RLC0-RLC7 macros for this ASIC generation.
- Runtime signal: SDMA1 4.2.2 hardware should initialize, load microcode, create rings, handle doorbells, and report IOV/status/error registers from the intended offsets.
- Regression signals include failed ring tests, bad register dumps, VM/SR-IOV failures, and queue bring-up issues caused by using an SDMA1 4.0 map against SDMA1 4.2.2 hardware.
