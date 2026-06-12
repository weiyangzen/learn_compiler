# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_2_offset.h

## Purpose

This generated AMDGPU MP 13.0.2 header defines register offsets and base-index macros for selected MP/SMU address blocks. It is the address map for MP 13.0.2 register users and must be combined with a compatible field shift/mask header for bit-level access.

## Important APIs/Data Structures

- The public surface is preprocessor constants guarded by `_mp_13_0_2_OFFSET_HEADER`.
- Register address macros use the `reg...` prefix, and each register has a companion `_BASE_IDX` macro set to `0`.
- MP0 SMN C2PMSG coverage runs from `regMP0_SMN_C2PMSG_32` at `0x0060` through `regMP0_SMN_C2PMSG_127` at `0x00bf`.
- MP1 SMN C2PMSG coverage runs from `regMP1_SMN_C2PMSG_32` at `0x0260` through `regMP1_SMN_C2PMSG_103` at `0x02a7`.
- Non-message offsets include MP0 and MP1 interrupt registers, `regMP1_FIRMWARE_FLAGS` at `0xbee009`, `regMP1_SMN_FPS_CNT`, and `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH7`.

## Control Flow

There is no runtime control flow. The compiler only sees constant macro definitions after inclusion. The file is organized by `mp_SmuMp0_SmnDec`, `mp_SmuMp1Pub_CruDec`, and `mp_SmuMp1_SmnDec` address-block comments.

Within each block, register offsets are listed in increasing order for contiguous ranges, with a `_BASE_IDX` line after each address macro. Consumers combine these constants with register access helpers and field masks from a compatible header.

## Dependencies

The header has no include dependencies and no C type dependencies. It depends on AMDGPU register access conventions for interpreting `reg...` and `_BASE_IDX` constants. Since this file only defines offsets, field-level users require a separate shift/mask header with matching register names.

## Integration Points

- MP0 SMN integration covers C2PMSG `32` through `127` and MP0 interrupt credit, software interrupt, and interrupt control offsets.
- MP1 public CRU integration exposes `regMP1_FIRMWARE_FLAGS`.
- MP1 SMN integration covers C2PMSG `32` through `103`, MP1 interrupt offsets, `FPS_CNT`, and eight extended scratch registers.
- Compared with MP 13.0.0 in the listed files, this header extends MP0 C2PMSG through `127` but has a shorter MP1 SMN scratch set, no `regMP1_SMN_PUB_CTRL`, and no MPIO firmware flag block.

## Risks

- This file's register coverage differs from `mp_13_0_0_offset.h`; copying code between IP versions can leave missing macros or target different C2PMSG ranges.
- The asymmetric C2PMSG coverage is easy to misread: MP0 reaches `127`, while MP1 stops at `103`.
- Offset macros compile as constants regardless of hardware availability, so the real validation is correct IP-version selection before inclusion/use.
- Because every `_BASE_IDX` is `0`, consumers might accidentally hard-code that behavior and miss future multi-base variants.

## Test/Build Signals

- Compile signal: MP 13.0.2 users should resolve all required `reg...` and `_BASE_IDX` macros with no missing definitions.
- Static sanity signal: the file contains 369 `#define` lines and 3 address-block sections.
- Pairing signal: code should only request the register names actually defined here, especially for MP1 C2PMSG and scratch ranges.
- Runtime signal: MP0 and MP1 mailbox traffic, interrupt handling, firmware flag access, FPS counter reads, and MP1 scratch `0..7` accesses on MP 13.0.2 hardware validate the main offset families.
