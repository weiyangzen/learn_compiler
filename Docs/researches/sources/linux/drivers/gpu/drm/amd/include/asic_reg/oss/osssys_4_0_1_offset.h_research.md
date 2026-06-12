# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_0_1_offset.h

## Purpose

`osssys_4_0_1_offset.h` defines register offsets for the AMD OSSSYS 4.0.1 address block named `osssys_osssysdec`, whose documented base address is `0x4280`. It is a generated-style C header used by AMDGPU register access code to address interrupt-handler and semaphore registers for this ASIC register block.

The header is protected by `_osssys_4_0_1_OFFSET_HEADER` and contains 309 `#define` entries. Its macros provide register offsets such as `mmIH_RB_CNTL` and matching base-index constants such as `mmIH_RB_CNTL_BASE_IDX`.

## Important APIs/Data Structures

This file does not define functions, structs, enums, or variables. Its public API is the register-offset macro set.

The exported macro pattern is:

- `mm<REGISTER>`: the register offset within the OSSSYS block.
- `mm<REGISTER>_BASE_IDX`: the base-index selector for register access helpers. Every visible base index in this file is `0`.

The register map is split into two major functional prefixes:

- `IH`: interrupt-handler registers. These include VMID LUTs, multimedia VMID LUTs, cookie registers, ring-buffer controls for rings 0-2, write/read pointers, doorbell read pointers, version/control/status/performance registers, DSM matching registers, interrupt flood/storm tracking, client credit/error logs, virtualization/reset controls, client configuration/remap registers, interrupt drop matching, MMHUB controls, and scratch/log/status registers.
- `SEM`: semaphore registers. These include request inputs, clock/UTC/UTCL2 configuration, MCIF and performance controls, status, mailbox configuration/control, GPU IOV violation logging, virtual-function state, per-client responses, CID remap, atomic operation LUT, EDC/chicken bits, MMHUB controls, and register-last markers.

The file also includes `*_REGISTER_LAST_PART*` markers for register block partition boundaries, which can be useful to generated tools or diagnostics that reason about valid register ranges.

## Control Flow

There is no runtime control flow. This header is included by C sources or other register-definition headers, and the preprocessor substitutes offsets into register access calls.

The typical use pattern is:

1. Select an offset macro such as `mmIH_STATUS`, `mmIH_RB_CNTL_RING1`, or `mmSEM_STATUS`.
2. Select the matching `*_BASE_IDX` macro, normally passed to a low-level register access helper or used by generated code to select the correct register aperture.
3. Combine the offset with an address-space base known to the register access layer and read or write the hardware register.
4. Pair the raw register word with a separate shift/mask header for field-level encoding or decoding.

The order of definitions follows the hardware register address layout rather than an execution path.

## Dependencies

This file has no C include dependencies beyond the preprocessor. It depends semantically on the OSSSYS 4.0.1 register specification, especially the `osssys_osssysdec` address block layout and base address.

Consumers depend on external AMDGPU register I/O helpers to interpret `mm*` offsets and `*_BASE_IDX` values. Field-level interpretation depends on companion `*_sh_mask.h` headers for the same hardware generation or a deliberately compatible generation; this offset file does not provide masks or shifts.

## Integration Points

The primary integration point is register access in AMDGPU OSSSYS 4.0.1 support code. Interrupt initialization and servicing can use offsets such as `mmIH_RB_CNTL`, `mmIH_RB_BASE`, `mmIH_RB_RPTR`, `mmIH_RB_WPTR`, `mmIH_DOORBELL_RPTR`, `mmIH_CNTL`, and `mmIH_STATUS`. Multi-ring interrupt handling uses the ring 1 and ring 2 offset groups.

Virtualization and diagnostic paths use `mmIH_ACTIVE_FCN_ID`, `mmIH_VIRT_RESET_REQ`, `mmIH_CLIENT_CFG*`, `mmIH_CID_REMAP_*`, `mmIH_GPU_IOV_VIOLATION_LOG`, `mmSEM_ACTIVE_FCN_ID`, `mmSEM_VIRT_RESET_REQ`, and `mmSEM_GPU_IOV_VIOLATION_LOG`. Semaphore, mailbox, and client-response code integrates through `mmSEM_*` offsets such as `mmSEM_MAILBOX`, `mmSEM_MAILBOX_CONTROL`, `mmSEM_RESP_*`, and `mmSEM_ATOMIC_OP_LUT`.

## Risks

The main risk is pairing this OSSSYS 4.0.1 offset map with the wrong ASIC generation or wrong shift/mask definitions. Offsets are compact numeric constants, so an incorrect value can still compile while redirecting register I/O to the wrong hardware location.

The base address appears only as a comment; the macros are offsets, not full physical addresses. Code that treats them as absolute addresses would address the wrong location unless the register access layer adds the appropriate base. All `*_BASE_IDX` values are `0` in this file, so any future block split or aperture change would require generator and consumer updates rather than assumptions in handwritten code.

Repeated register groups such as VMID LUTs, ring-buffer rings, cookie registers, and SEM response registers are vulnerable to off-by-one mistakes in handwritten loops or manually selected macro names.

## Test/Build Signals

Build validation should include AMDGPU paths that reference OSSSYS 4.0.1 register names; missing or renamed macros would surface as compile errors. Static validation can check that every `mm<REGISTER>` macro has a matching `mm<REGISTER>_BASE_IDX` macro and that the header remains guarded by `_osssys_4_0_1_OFFSET_HEADER`.

Runtime confidence comes from successful interrupt ring setup, interrupt status reads, doorbell/read-pointer operation, semaphore/mailbox behavior, virtualization reset flows, and diagnostic reads from the log/status registers on hardware that uses this register block. As with other generated register offset headers, direct unit tests are less meaningful than compile coverage plus hardware or register-emulation tests that verify the offsets select the intended registers.
