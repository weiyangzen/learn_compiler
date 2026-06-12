# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_sh_mask.h

## Purpose

This generated AMDGPU MP 12.0.0 header defines bit shifts and masks for MP/SMU message, interrupt, firmware flag, and counter registers. It does not define register addresses; it supplies field layout macros that consumers combine with the matching offset definitions for this IP version.

## Important APIs/Data Structures

- The public surface is entirely C preprocessor macros guarded by `_mp_12_0_0_SH_MASK_HEADER`.
- `*_CONTENT__SHIFT` and `*_CONTENT_MASK` describe full 32-bit payload registers, with shift `0x0` and mask `0xFFFFFFFFL`.
- Interrupt helper fields include `*_IH_CREDIT__CREDIT_VALUE`, `*_IH_CREDIT__CLIENT_ID`, `*_IH_SW_INT__ID`, `*_IH_SW_INT__VALID`, `*_IH_SW_INT_CTRL__INT_MASK`, and `*_IH_SW_INT_CTRL__INT_ACK`.
- Firmware flag fields use `*_FIRMWARE_FLAGS__INTERRUPTS_ENABLED` at bit 0 and `*_FIRMWARE_FLAGS__RESERVED` covering the remaining bits.
- Counter fields such as `MP1_SMN_FPS_CNT__COUNT` and `MP1_FPS_CNT__COUNT` are full-width 32-bit fields.

## Control Flow

There is no runtime control flow. Inclusion makes the macro constants visible to C compilation units. The file is organized by address-block comments: `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp0Pub_CruDec`, and `mp_SmuMp1Pub_CruDec`.

The dominant pattern is a comment naming a register followed by one or more `__SHIFT` macros and the corresponding `_MASK` macros. Most C2P message registers expose only a single `CONTENT` field; interrupt and firmware registers expose named bitfields.

## Dependencies

The file has no `#include` directives and no type dependencies. Its practical dependency is naming compatibility with MP 12.0.0 register offset headers and AMDGPU register access helpers that expect `<register>__<field>__SHIFT` plus `<register>__<field>_MASK` naming.

## Integration Points

- MP0 SMN registers cover `MP0_SMN_C2PMSG_32` through `MP0_SMN_C2PMSG_103`, plus MP0 SMN interrupt credit and software interrupt fields.
- MP1 SMN registers cover `MP1_SMN_C2PMSG_32` through `MP1_SMN_C2PMSG_103`, MP1 SMN interrupt fields, and `MP1_SMN_FPS_CNT`.
- MP0 public CRU definitions cover public interrupt credit, software interrupt, and interrupt control fields.
- MP1 public CRU definitions cover `MP1_FIRMWARE_FLAGS`, `MP1_C2PMSG_0` through `MP1_C2PMSG_103`, public interrupt fields, and `MP1_FPS_CNT`.

## Risks

- These macros encode hardware ABI. A wrong shift or mask compiles cleanly but causes incorrect register programming.
- Several names differ by only `SMN` or public prefix, such as `MP1_SMN_C2PMSG_*` versus `MP1_C2PMSG_*`; using the wrong family can target the wrong register namespace.
- The full-width masks use the `L` suffix. Consumers should avoid assumptions about signedness or field width outside the established register-helper conventions.
- Because this is generated-style data, hand edits are risky and can silently diverge from the hardware register source.

## Test/Build Signals

- Compile signal: kernel objects that include this header must preprocess without macro redefinition or missing-field errors.
- Static sanity signal: the file contains 563 `#define` lines and 4 address-block sections.
- Pairing signal: C2PMSG content fields should align with offset headers for the same MP 12.0.0 register names; this file alone cannot validate addresses.
- Runtime signal: successful SMU/MP mailbox traffic and software interrupt handling on MP 12.0.0 hardware would exercise the full-width content, credit, valid, mask, and ack fields.
