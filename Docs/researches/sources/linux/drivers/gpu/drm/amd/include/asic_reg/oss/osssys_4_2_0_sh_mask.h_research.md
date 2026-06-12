# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_sh_mask.h

## Purpose

This header is a generated-style register field definition catalog for the AMD OSSSYS 4.2.0 block, specifically the `osssys_osssysdec` address block. It does not implement executable logic. Instead, it provides C preprocessor constants that describe bit shifts and masks for interrupt handler (IH) and semaphore (SEM) registers used by AMDGPU low-level register programming.

The file is intended to be included with a matching register-offset header for the same IP generation, so driver code can address a register and then compose, extract, or test its fields without hard-coded numeric bit positions.

## Important APIs/Data Structures

The file exposes macros, not functions or structs. Its important public surface is the repeated field macro pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the bit index where a field begins.
- `<REGISTER>__<FIELD>_MASK`: the already-positioned bit mask for that field.

There are 1,125 `#define` entries in the file: 562 shift definitions and 572 mask definitions, plus the include-guard define. Major register groups include:

- `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and `_MM` variants, each mapping a 16-bit `PASID`.
- `IH_COOKIE_0` through `IH_COOKIE_7`, describing interrupt cookie fields such as client ID, source ID, ring ID, VM ID, timestamps, PASID source, and context ID slices.
- IH ring buffer programming registers: `IH_RB_CNTL`, `IH_RB_BASE`, `IH_RB_BASE_HI`, `IH_RB_RPTR`, `IH_RB_WPTR`, writeback-address registers, doorbell read pointers, and ring1/ring2 variants.
- IH control/status/performance registers: `IH_VERSION`, `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`, `IH_PERFMON_CNTL`, and performance counter result fields.
- Filtering and throttling registers: `IH_DSM_MATCH_*`, `IH_LIMIT_INT_RATE_CNTL`, `IH_INT_FLOOD_*`, `IH_STORM_CLIENT_LIST_CNTL`, and `IH_INT_DROP_*`.
- Virtualization and SR-IOV status/configuration registers: `IH_VF_RB_STATUS*`, `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP_*`, and IOV violation logs.
- SEM control/status/configuration registers: `SEM_CLK_CTRL`, `SEM_UTC_*`, `SEM_MCIF_CONFIG`, `SEM_STATUS`, `SEM_MAILBOX*`, `SEM_CHICKEN_BITS*`, `SEM_RESP_*`, `SEM_CID_REMAP_*`, `SEM_ATOMIC_OP_LUT`, `SEM_EDC_CONFIG`, and `SEM_MMHUB_CNTL`.

The constants are designed for use with common register helpers that clear masked bits and OR in shifted values, or with test helpers that mask and shift register values read from hardware.

## Control Flow

There is no runtime control flow in this header. The only compile-time flow is the include guard `_osssys_4_2_0_SH_MASK_HEADER`, which prevents duplicate macro definitions when the header is included multiple times.

Logical control flow occurs in consumers:

1. Include the matching offset header and this shift/mask header.
2. Select a register offset such as the IH ring control register.
3. Build a register value by shifting a field value by `__SHIFT` and constraining it with `_MASK`.
4. Write the value through AMDGPU MMIO/SMN register access helpers.
5. Read status or log registers and decode fields using the same masks and shifts.

The header itself is purely declarative.

## Dependencies

This file has no `#include` directives and no dependency on C types. Its dependencies are implicit:

- It depends on the hardware register contract for OSSSYS 4.2.0 remaining identical to the constants encoded here.
- It is normally paired with an OSSSYS 4.2.0 offset header that defines `reg...` addresses for the same register names.
- It depends on driver-side bitfield helper conventions that understand already-shifted masks and separate shift constants.

The macros use `L`-suffixed hexadecimal constants, so consumers should be careful about integer width and signedness when combining them with 32-bit register values.

## Integration Points

The integration surface is the AMDGPU ASIC register include tree under `drivers/gpu/drm/amd/include/asic_reg/oss`. Consumers are expected to include this header from IP-version-specific driver code that programs the OSS interrupt handler and semaphore blocks.

The macro naming convention aligns with AMD register header conventions:

- Offset headers provide `regIH_*` or `regSEM_*` register addresses.
- Shift/mask headers provide `<register>__<field>` bit layout.
- Driver code uses both to initialize IH ring buffers, configure doorbells, manage writeback pointers, detect overflow/full conditions, configure virtualization mapping, and inspect SEM mailbox or memory-interface status.

Particularly important integration areas are interrupt ring setup (`IH_RB_*`), interrupt storm/drop handling (`IH_INT_FLOOD_*`, `IH_INT_DROP_*`), VF/PF state (`IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `SEM_ACTIVE_FCN_ID`, `SEM_VIRT_RESET_REQ`), and mailbox/response routing for SEM clients.

## Risks

The primary risk is silent hardware misprogramming if any macro is paired with an offset header from a different OSSSYS generation. The file is versioned as 4.2.0, while nearby headers may have similar register names but different fields, missing rings, or changed offsets.

Other risks:

- Reserved fields are defined with masks in several registers. Consumers should avoid writing reserved bits unless the hardware programming guide requires a specific value.
- Some names are easy to confuse because they describe masks of match masks, for example `IH_INT_DROP_MATCH_MASK0__CLIENT_ID_MATCH_MASK_MASK`.
- Ring buffer fields use aligned offsets and address slices, such as `IH_RB_RPTR__OFFSET__SHIFT` at bit 2 and masks ending in `...FFFCL`; consumers must preserve alignment.
- Status and clear bits may have write-one-to-clear semantics in hardware, but this header does not encode access type or side effects.
- Wide logical values are split across multiple 32-bit registers, such as timestamps and context IDs; consumers must combine them in the correct order.

## Test/Build Signals

There are no direct unit tests for this header in the file itself. Build confidence comes from compile-time inclusion by AMDGPU driver sources: missing, renamed, or duplicate macros would surface as C preprocessor/compiler errors in IP code that references them.

Useful validation signals for this file are:

- A kernel or AMDGPU subset build that includes the relevant OSSSYS 4.2.0 IP path.
- Static checks that the include guard is unique and that all macro names follow the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` convention.
- Cross-checking register fields against the matching generated offset header and hardware register specification before changing any numeric value.
- Runtime smoke tests on matching hardware that exercise interrupt delivery, ring pointer writeback, overflow handling, SR-IOV paths, and SEM mailbox/status behavior.
