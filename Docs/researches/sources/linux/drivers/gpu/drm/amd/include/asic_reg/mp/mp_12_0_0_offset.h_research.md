# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_12_0_0_offset.h

## Purpose

This header defines MP 12.0.0 register offsets for AMD management processor SMN register blocks. It maps MP0 and MP1 mailbox and interrupt-related registers to numeric offsets and supplies matching base-index macros for register access helpers.

Compared with the MP 11.5.0 offset map, this file is narrower for MP1: MP1 C2P message offsets stop at `C2PMSG_103`, and only `MP1_SMN_FPS_CNT` is listed after the MP1 interrupt registers. There are no MP1 extended scratch offsets in this file.

## Important APIs/Data Structures

The file exposes only macros:

- `mmMP0_SMN_C2PMSG_32` through `mmMP0_SMN_C2PMSG_103` map MP0 C2P mailbox registers from `0x0060` through `0x00a7`.
- `mmMP0_SMN_IH_CREDIT`, `mmMP0_SMN_IH_SW_INT`, and `mmMP0_SMN_IH_SW_INT_CTRL` map MP0 interrupt-related registers at `0x00c1`, `0x00c2`, and `0x00c3`.
- `mmMP1_SMN_C2PMSG_32` through `mmMP1_SMN_C2PMSG_103` map MP1 C2P mailbox registers from `0x0260` through `0x02a7`.
- `mmMP1_SMN_IH_CREDIT`, `mmMP1_SMN_IH_SW_INT`, `mmMP1_SMN_IH_SW_INT_CTRL`, and `mmMP1_SMN_FPS_CNT` map MP1 interrupt/FPS registers at `0x02c1` through `0x02c4`.
- Every register has a matching `..._BASE_IDX`, and each base index is `0`.

The register groups are under `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`, both marked with base address `0x0`.

## Control Flow

There is no runtime control flow. Inclusion is controlled by `_mp_12_0_0_OFFSET_HEADER`, then the preprocessor makes the register constants available.

Typical consumer flow is:

1. Include this header for MP 12.0.0 ASIC support.
2. Pass an `mmMP*_SMN_*` macro to the register access helper for the MP SMN address space.
3. Pass the matching `_BASE_IDX` where required.
4. Apply a matching sh/mask header when manipulating individual fields.

The sequential C2P mailbox offsets imply that code may compute or select nearby message registers, but this header itself provides only named constants.

## Dependencies

The header depends only on the C preprocessor. It has no includes, types, functions, or link-time dependencies.

Semantic correctness depends on use with MP 12.0.0 hardware and the correct AMD GPU register access path. It also depends on pairing with the correct generation's field-definition header when reading or writing bitfields.

## Integration Points

This offset map integrates with AMD GPU driver components that need to communicate with MP0 and MP1 management processors on MP 12.0.0 hardware:

- C2P mailbox register access for command, status, and argument exchange.
- Interrupt credit, software interrupt generation, interrupt masking, and acknowledgement through `IH_*` registers.
- MP1 FPS count access through `mmMP1_SMN_FPS_CNT`.
- Generation-specific include selection for ASIC register definitions.

The file is intentionally low-level; higher-level code must supply access ordering, locking, firmware protocol meanings, timeout handling, and error recovery.

## Risks

- The absence of MP1 `C2PMSG_104..127` and `EXT_SCRATCH0..7` in this file is significant. Code ported from MP 11.5.0 must not assume those offsets exist for MP 12.0.0.
- All `_BASE_IDX` values are `0`, but consumers should still use the provided macros where register access APIs expect them.
- Register offsets are hardware ABI values. Any edit can compile successfully while producing invalid hardware access at runtime.
- This header does not encode bitfield layout, so using it without the correct sh/mask companion encourages hard-coded field constants in consumers.
- Numeric offset similarity with MP 11.x headers can hide generation-specific register coverage differences.

## Test/Build Signals

Relevant validation signals are:

- Translation units for MP 12.0.0 support should compile cleanly with `_mp_12_0_0_OFFSET_HEADER` and without undefined register macros for the listed register set.
- Static review can verify the expected ranges: MP0 `0x0060..0x00a7` plus `0x00c1..0x00c3`; MP1 `0x0260..0x02a7` plus `0x02c1..0x02c4`.
- Hardware-level tests should exercise mailbox and interrupt paths because compile-time checks cannot prove that offsets match the ASIC register map.
- No build or runtime test was run for this research item; this file was reviewed as a pure offset-definition header.
