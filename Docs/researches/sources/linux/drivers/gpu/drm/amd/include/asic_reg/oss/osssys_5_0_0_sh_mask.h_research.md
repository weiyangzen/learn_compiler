# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_5_0_0_sh_mask.h

## Purpose

This generated AMDGPU register header defines bitfield shift and mask constants for OSSSYS 5.0.0 registers in the `osssys_osssysdec` address block. It is the field-layout companion to an offset header for the same ASIC generation: offset macros identify which register to access, while this file describes how to pack and extract the fields inside each 32-bit register value.

The file is data-only. It contains no functions, structs, runtime state, or direct hardware access.

## Important APIs/Data Structures

- The public API is a large C preprocessor macro namespace. Each hardware field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro.
- `IH_VMID_*_LUT` and `IH_VMID_*_LUT_MM` groups expose 16-bit PASID fields for VMID-to-PASID lookup tables.
- `IH_COOKIE_0` through `IH_COOKIE_7` define the interrupt cookie layout: client ID, source ID, ring ID, VM ID, VMID type, timestamp pieces, PASID source/data, and 128 bits of context ID payload.
- `IH_RB_*`, `IH_RB_*_RING1`, and `IH_RB_*_RING2` describe interrupt-handler ring buffer controls, base addresses, read/write pointers, writeback addresses, doorbell read pointers, overflow flags, memory-client attributes, and interrupt enable fields.
- `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, `IH_VERSION`, `IH_PERFMON_CNTL`, and performance counter result groups expose global IH configuration, status, idle/full/overflow diagnostics, version fields, and two performance counters.
- `IH_DSM_MATCH_*`, `IH_INT_DROP_*`, `IH_LIMIT_INT_RATE_CNTL`, and flood-status groups define filtering, interrupt dropping, rate limiting, and interrupt storm/flood diagnostic fields.
- SR-IOV and virtualization-oriented groups include `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, VF ring status registers, GPU IOV violation logs, client credit/error status, and function/VF selectors.
- `SEM_*` groups cover the semaphore/SEM side of OSSSYS: request input payloads, clock and memory-power controls, UTC/UTCL2 configuration, MCIF credits, performance counters, mailbox state, client configuration, atomic-operation LUTs, response address registers, CID remapping, EDC control, and MMHUB control.

## Control Flow

There is no executable control flow. Preprocessing is limited to the include guard `_osssys_5_0_0_SH_MASK_HEADER`.

The logical organization follows the hardware register map. The file starts with VMID lookup and cookie format registers, then IH ring-buffer and status/control registers, then SEM control/status/mailbox registers, then virtualization, remap, drop-filter, response-address, and workaround/control registers. Consumers provide all sequencing, such as configuring ring buffers before enabling IH interrupts, clearing overflow status after handling it, programming mailbox/client configuration before SEM use, or polling idle/switch-ready bits during reset and power transitions.

## Dependencies

This header has no `#include` dependency and relies only on the C preprocessor. It depends on AMD ASIC register-header conventions:

- Register fields are named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants assume 32-bit MMIO register values; full-width payload fields use masks such as `0xFFFFFFFFL`.
- Callers normally pair this file with an OSSSYS 5.0.0 offset header, and with AMDGPU register helpers that implement read/modify/write, polling, and write-one-to-clear behavior where required.

## Integration Points

- IH setup and interrupt delivery code uses the ring-buffer fields for base address, size, read/write pointer handling, writeback, doorbell read-pointer enablement, GPU timestamp enablement, overflow handling, and interrupt enablement.
- Interrupt parsing and debug code uses cookie fields and last-interrupt info fields to decode client/source/ring/VM/PASID/context metadata from hardware-reported interrupt vectors.
- SR-IOV and virtual function management integrates through active function ID, virtual reset request, VF ring status, VF overflow/full/drain status, IOV violation logs, and PF/VF selector fields.
- Interrupt moderation and filtering paths integrate through DSM match, interrupt drop, rate-limit, flood-control, storm-client, MSI storm, and client-credit registers.
- SEM/UTC integration uses the SEM mailbox, UTC credit/configuration, UTCL2 transaction enable LUT, MCIF configuration, atomic LUT, response-address, CID-remap, and status fields to coordinate semaphore requests across GPU clients.
- Power and clock management code touches `IH_CLK_CTRL`, `IH_MEM_POWER_CTRL`, `SEM_CLK_CTRL`, `SEM_MEM_POWER_CTRL`, and related soft override and delay fields.

## Risks

- The header is macro-only and has no type safety. A field macro can be accidentally applied to the wrong register or wrong ASIC generation and still compile.
- It is easy to confuse hardware mask fields with generated `_MASK` macro suffixes. For example, registers named `IH_INT_DROP_MATCH_MASK*` produce macro names ending in `_MASK_MASK`, which are correct but visually error-prone.
- Several fields represent side-effectful hardware controls, such as clear bits, overflow clear bits, virtual reset requests, mailbox clear fields, and clock/power overrides. This header does not document write semantics or required ordering.
- Ring 0, ring 1, and ring 2 macros are intentionally repetitive. Mixing `IH_RB_*`, `IH_RB_*_RING1`, and `IH_RB_*_RING2` can silently direct configuration to the wrong interrupt ring.
- Version mismatch is a high-impact risk. OSSSYS 5.0.0 field layouts must be paired with the matching hardware and offset map; using them with OSSSYS 6.0.0 offsets can pack or test the wrong bits.
- Full-width payload fields and reserved fields are exposed as raw masks. Consumers must avoid writing reserved bits unless the hardware programming sequence explicitly requires it.

## Test/Build Signals

- Build coverage confirms include-guard syntax and validates macro spellings only for fields that are referenced by compiled AMDGPU code.
- Static checks can verify that every field has a shift/mask pair, that masks align with shifts, and that repeated ring or VF status groups remain structurally consistent.
- Header consistency checks should pair this shift/mask file with the matching OSSSYS 5.0.0 offset map and detect accidental cross-generation use.
- Runtime validation is hardware-facing: IH initialization, interrupt delivery, ring writeback/doorbell handling, overflow/flood/drop behavior, SR-IOV VF status/reset flows, SEM mailbox operation, and clock/power transitions on OSSSYS 5.0.0 hardware.
