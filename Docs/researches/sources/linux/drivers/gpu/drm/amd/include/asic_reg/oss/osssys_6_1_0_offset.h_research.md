# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_6_1_0_offset.h

## Purpose

This header defines register offsets and base-index selectors for the AMD OSSSYS 6.1.0 register block. It maps symbolic `reg...` names to word offsets under the `osssys_osssysdec` address block, whose comment records a base address of `0x4280`.

The file does not define bit fields. It pairs with OSSSYS 6.1.0 shift/mask headers so driver code can identify both the register address and the fields inside that register.

## Important APIs/Data Structures

The public API is a set of preprocessor constants:

- `reg<REGISTER>` is the register's offset from the OSSSYS block base.
- `reg<REGISTER>_BASE_IDX` selects the register base index used by AMDGPU register access macros. Every base index in this file is `0`.

The register map is grouped by address ranges:

- `0x0000` to `0x001f`: `IH_VMID_0_LUT` through `IH_VMID_15_LUT` and matching `_MM` entries.
- `0x0020` to `0x0027`: `IH_COOKIE_0` through `IH_COOKIE_7`.
- `0x003f`: `IH_REGISTER_LAST_PART0`.
- `0x0080` to `0x0093`: primary and ring1 IH ring-buffer control, read/write pointers, base addresses, writeback address, and doorbell registers.
- `0x00a4` to `0x00ae`: retry CAM acknowledgement, version, IH control, clock control, storm-client list, interrupt rate limiting, retry CAM control, and memory power controls.
- `0x00c1` to `0x00e6`: secondary IH control/status, performance counters, DSM match registers, VF/ring status, flood status, interrupt flags, last interrupt info, scratch, client credit/error, IOV/cookie violation logs, credit status, and MMHUB error.
- `0x00ea` to `0x00f3`: additional VF ring status and MSI storm control/client table registers.
- `0x00ff`: `IH_REGISTER_LAST_PART2`.
- `0x010a` to `0x017f`: SEM mailbox, mailbox clear, and SEM last-part marker.
- `0x0180` to `0x019f`: active function ID, virtual reset request, client configuration tables, CID remap table, chicken bits, MMHUB control, interrupt drop controls, interrupt drop match values/masks, and last-part marker.

There are no C structs or enums. The register table is encoded directly as macros.

## Control Flow

This file has no runtime control flow. The only compile-time control is the include guard `_osssys_6_1_0_OFFSET_HEADER`.

At runtime, consumers use these constants as inputs to register access macros. A typical control path is:

1. Select the OSSSYS 6.1.0 register macro, such as `regIH_RB_CNTL`.
2. Use the matching `_BASE_IDX` macro, which is `0` for this block.
3. Apply bitfield constants from the paired shift/mask header to build or decode the register value.
4. Read or write the register through AMDGPU MMIO access helpers.

## Dependencies

This header has no includes and no direct C dependencies. It depends conceptually on:

- The OSSSYS 6.1.0 hardware register map and the stated block base address.
- Paired field definitions, especially `osssys_6_1_0_sh_mask.h`, for bit-level interpretation.
- AMDGPU register access macros that understand `reg...` offsets and `*_BASE_IDX` values.

Because every `_BASE_IDX` is `0`, consumers must still ensure the surrounding register-access layer maps base index `0` to the correct MMIO aperture for this ASIC block.

## Integration Points

This file is the address side of OSSSYS 6.1.0 IH programming. Integration points include:

- IH ring setup and teardown through `regIH_RB_CNTL`, `regIH_RB_BASE`, `regIH_RB_BASE_HI`, `regIH_RB_RPTR`, `regIH_RB_WPTR`, and ring1 equivalents.
- Doorbell programming through `regIH_DOORBELL_RPTR`, `regIH_DOORBELL_RETRY_CAM`, and `regIH_DOORBELL_RPTR_RING1`.
- Interrupt metadata access through `regIH_COOKIE_*`, `regIH_LAST_INT_INFO*`, and VMID LUT registers.
- Diagnostics and throttling through status, flood, storm, performance, credit, violation-log, and MMHUB error registers.
- Virtualization/client routing through active function ID, virtual reset request, client configuration, ring1 client configuration, CID remap, and interrupt-drop match registers.
- SEM mailbox handling through `regSEM_MAILBOX` and `regSEM_MAILBOX_CLEAR`.

## Risks

- Offset constants are address contracts. A wrong offset writes the right bit pattern to the wrong register.
- The offset header must be used with the matching OSSSYS 6.1.0 shift/mask header. Mixing with 6.0.0 or another revision may compile but program incompatible fields.
- Sparse address ranges and last-part markers imply holes in the hardware map. Code should not iterate naively over the full range as if every offset were a valid functional register.
- `*_BASE_IDX` values are all zero here; if register access macros expect a different base index for a future integration, the issue will not be caught by type checking.
- Names such as `CHICKEN`, `REGISTER_LAST_PART*`, and reserved-map endpoints should not be treated as stable feature semantics without the paired field definitions and hardware guidance.

## Test/Build Signals

Build and validation signals include:

- Successful compilation of AMDGPU OSSSYS 6.1.0 code that references these `reg...` and `*_BASE_IDX` macros.
- No macro-name conflicts with other included ASIC register headers.
- Runtime register access on matching hardware showing expected IH version/status values at the declared offsets.
- IH interrupt delivery tests confirming the ring buffer, writeback, doorbell, flood, and storm-control offsets point to functional registers.
- SR-IOV/client-routing tests, when available, covering active function ID, virtual reset request, client config, CID remap, and interrupt-drop offset usage.
