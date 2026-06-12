# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_offset.h

## Purpose

`osssys_4_2_0_offset.h` is a generated AMDGPU OSSSYS register offset header for the `osssys_osssysdec` address block. The file documents a base address of `0x4280` and defines the per-register offsets used to address IH and SEM registers in the OSSSYS 4.2.0 layout.

It does not describe bitfields. Instead, it provides `mm<REGISTER>` offset macros and `mm<REGISTER>_BASE_IDX` macros. Driver code combines these offset constants with register access helpers and a compatible shift/mask header to read, write, and decode OSSSYS registers.

## Important APIs/Data Structures

This file exposes only preprocessor macros:

- `mm<REGISTER>` is the register offset within the OSSSYS address block.
- `mm<REGISTER>_BASE_IDX` identifies the register base index. Every base index in this file is `0`.

Important offset ranges and register groups include:

- `0x0000` through `0x000f`: `mmIH_VMID_0_LUT` through `mmIH_VMID_15_LUT`.
- `0x0010` through `0x001f`: `mmIH_VMID_0_LUT_MM` through `mmIH_VMID_15_LUT_MM`.
- `0x0020` through `0x0027`: `mmIH_COOKIE_0` through `mmIH_COOKIE_7`.
- `0x0040` through `0x0043`: `mmSEM_REQ_INPUT_0` through `mmSEM_REQ_INPUT_3`.
- `0x0080` through `0x009f`: IH ring 0, ring 1, and ring 2 buffer control, base, read/write pointer, and doorbell offsets.
- `0x00a4` and `0x00a5`: retry CAM acknowledgement and IH version offsets.
- `0x00c0` through `0x00e9`: IH control, status, performance, DSM match, rate limiting, VF ring status, interrupt flood, storm client list, clock control, flags, last interrupt info, scratch, credit/error, IOV violation, cookie violation, MMHUB error, memory power, and retry interrupt CAM control offsets.
- `0x0100` through `0x0110`: SEM clock, UTC, UTCL2, MCIF, performance, status, mailbox, chicken bits, GPU IOV, outstanding threshold, and memory power offsets.
- `0x0180` through `0x019f`: IH active function ID, virtual reset, client configuration, CID remap, chicken, MMHUB, interrupt drop matching, and part boundary offsets.
- `0x01a0` through `0x01bf`: SEM active function ID, virtual reset, response address, CID remap, atomic operation, EDC, chicken bits, MMHUB, and part boundary offsets.

There are no structs, functions, enums, or inline helpers.

## Control Flow

This header has no runtime control flow. The only compile-time control is the include guard `_osssys_4_2_0_OFFSET_HEADER`.

In a runtime register access path, consumers generally:

1. Select an offset such as `mmIH_RB_CNTL` or `mmSEM_MAILBOX`.
2. Pass the offset and its base index to AMDGPU register read/write helpers.
3. Use a separate shift/mask header to construct or decode the value read from that offset.

The order of offsets in this file reflects the hardware register map, not software execution order. Contiguous groups still communicate expected programming relationships, such as writing IH ring base/control registers together or configuring SEM mailbox registers as a block.

## Dependencies

This header is self-contained and depends only on the C preprocessor. Its values are hardware ABI constants for OSSSYS 4.2.0.

Consumers depend on AMDGPU register access infrastructure that understands `mm*` offsets and base indices. Field-level use also depends on a compatible OSSSYS shift/mask header. The file intentionally does not include that companion header, allowing ASIC-specific source files to choose the correct offset and mask combination.

## Integration Points

The offsets integrate with AMDGPU code that programs the OSS interrupt handler and SEM blocks:

- IH initialization uses ring offsets such as `mmIH_RB_CNTL`, `mmIH_RB_BASE`, `mmIH_RB_BASE_HI`, `mmIH_RB_RPTR`, `mmIH_RB_WPTR`, `mmIH_RB_WPTR_ADDR_HI`, `mmIH_RB_WPTR_ADDR_LO`, and ring-specific variants for rings 1 and 2.
- Interrupt decoding and diagnostics use cookie, status, flag, last interrupt info, flood status, credit status, MMHUB error, and violation log offsets.
- Virtualization paths use active function, virtual reset, VF ring status, GPU IOV violation, cookie violation, client configuration, CID remap, and interrupt drop match offsets.
- SEM configuration uses clock, UTC, UTCL2 translation, MCIF, mailbox, response, client remap, atomic operation, EDC, chicken, MMHUB, outstanding threshold, and memory power offsets.
- `*_REGISTER_LAST_PART*` offsets mark generated register-map boundaries and can be useful when auditing block coverage.

## Risks

- Offsets are hardware-facing ABI. A wrong value can make a valid register write target the wrong hardware register.
- This file is specific to OSSSYS 4.2.0. Reusing it for a different generation without verifying compatibility can silently break interrupt or SEM behavior.
- All `_BASE_IDX` values are `0`; if a consumer assumes another base index or hard-codes a different register base, accesses may be redirected incorrectly.
- Some offsets present in this 4.2.0 map, such as `mmIH_DOORBELL_RETRY_CAM`, `mmIH_RETRY_CAM_ACK`, `mmIH_MEM_POWER_CTRL`, `mmIH_RETRY_INT_CAM_CNTL`, `mmSEM_MEM_POWER_CTRL`, `mmSEM_RESP_UVD_1`, and IH interrupt drop match registers, may not exist in older paired field headers. Consumers need a field definition source that matches the target register.
- Register groups include control, status, clear, log, and diagnostic registers. Offset correctness alone does not define read/write side effects, so driver code must follow the hardware programming sequence and field semantics.

## Test/Build Signals

Useful signals for this header are compile and hardware-access oriented:

- ASIC-specific AMDGPU builds should compile without undefined `mm*` or `_BASE_IDX` symbols for OSSSYS 4.2.0 code paths.
- Register access smoke tests can confirm that selected offsets read plausible values, especially `mmIH_VERSION`, IH status/control, SEM status, and scratch or diagnostic registers where safe.
- Interrupt bring-up should validate ring base/control programming, write pointer writeback, doorbell read pointer handling, overflow/flood reporting, and ring 1/ring 2 behavior if enabled.
- Virtualization tests should cover active function ID, virtual reset requests, VF ring statuses, IOV violation logs, and interrupt drop matching.
- SEM tests should cover mailbox routing, response address programming, UTC/UTCL2/MCIF configuration, and SEM error/status reporting on hardware or a simulator matching OSSSYS 4.2.0.
