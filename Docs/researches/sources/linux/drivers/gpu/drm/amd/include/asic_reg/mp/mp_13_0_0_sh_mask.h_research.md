# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_sh_mask.h

## Purpose

This generated AMDGPU MP 13.0.0 header defines field shifts and masks for the MP register offsets described by the matching MP 13.0.0 offset header. It provides the bitfield layout for C2P message payloads, interrupt registers, firmware flags, public control, counters, and scratch registers.

## Important APIs/Data Structures

- The public surface is preprocessor macros guarded by `_mp_13_0_0_SH_MASK_HEADER`.
- C2PMSG and scratch data registers use full-width fields with shift `0x0` and mask `0xFFFFFFFFL`.
- Interrupt fields include credit value bits `0:1`, client ID bits `16:23`, software interrupt ID bits `0:7`, valid bit `8`, control mask bit `0`, and ack bit `8`.
- `MP1_SMN_PUB_CTRL__LX3_RESET` defines a single control bit at bit 0.
- `MP1_FIRMWARE_FLAGS` and `MPIO_FIRMWARE_FLAGS` each define `INTERRUPTS_ENABLED` at bit 0 and `RESERVED` across bits `1:31`.

## Control Flow

There is no executable control flow. Inclusion makes field macros visible to callers. The file is arranged by address-block comments for `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp1Pub_CruDec`, and `mp_SmuMpIOPub_CruDec`.

The macro pattern is consistent: each named register comment is followed by its field shifts and masks. Full-width registers have one `CONTENT`, `COUNT`, or `DATA` field; control and interrupt registers have smaller named bitfields.

## Dependencies

This header has no includes and no type dependencies. It depends on consumers including or otherwise using matching register offsets from `mp_13_0_0_offset.h`. It also depends on AMDGPU register manipulation conventions that combine `__SHIFT` and `_MASK` macros when packing or extracting field values.

## Integration Points

- MP0 SMN definitions cover `MP0_SMN_C2PMSG_32` through `MP0_SMN_C2PMSG_103` and MP0 SMN interrupt credit, software interrupt, and interrupt control fields.
- MP1 SMN definitions cover `MP1_SMN_C2PMSG_32` through `MP1_SMN_C2PMSG_127`, MP1 SMN interrupt fields, `MP1_SMN_FPS_CNT`, `MP1_SMN_PUB_CTRL`, and MP1 SMN extended scratch fields.
- MP1 SMN scratch field coverage mirrors the offset header: `EXT_SCRATCH0` through `EXT_SCRATCH8` and `EXT_SCRATCH10` through `EXT_SCRATCH31`.
- Public firmware flags are exposed for both MP1 and MPIO public CRU blocks.

## Risks

- Wrong masks or shifts directly corrupt hardware register programming while remaining valid C preprocessor input.
- `MP1_SMN_EXT_SCRATCH9` is absent while surrounding scratch indices are present; code must use only defined register names rather than assuming a dense range.
- The firmware flag address is supplied by the offset header, while this file only supplies fields. Using a firmware flag field with the wrong public CRU offset can still compile.
- Version coupling matters: these 13.0.0 field definitions are not automatically interchangeable with MP 12.0.0 or MP 13.0.2 headers.

## Test/Build Signals

- Compile signal: field users should resolve all `__SHIFT` and `_MASK` names without redefinition warnings.
- Static sanity signal: the file contains 435 `#define` lines and 4 address-block sections.
- Pairing signal: important register families have matching offsets in `mp_13_0_0_offset.h`, including MP0 C2PMSG `32..103`, MP1 C2PMSG `32..127`, interrupt registers, scratch registers, and firmware flags.
- Runtime signal: correct SMU mailbox transactions, interrupt credit/valid/ack behavior, firmware interrupt enable handling, and scratch-register reads/writes on MP 13.0.0 hardware would exercise the main field families.
