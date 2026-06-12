# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_offset.h

## Purpose

This generated AMDGPU register header defines MP 13.0.4 register offsets and base-index selectors for the management processor SMN address spaces. It supplies address constants for MP0 and MP1 mailbox, interrupt, frame-count, and scratch registers; field interpretation is provided by the matching `mp_13_0_4_sh_mask.h`.

The file is address-only. Each register has a `reg...` macro for the offset and a paired `reg..._BASE_IDX` macro. In this MP 13.0.4 variant, the listed base index values are `1`, which distinguishes it from related MP versions whose otherwise similar offsets use a different base index.

## Important APIs/Data Structures

There are no C functions or data structures. The public interface is the macro set protected by `_mp_13_0_4_OFFSET_HEADER`.

Important macro groups:

- `regMP0_SMN_C2PMSG_32` through `regMP0_SMN_C2PMSG_127` map MP0 mailbox registers to offsets `0x0060` through `0x00bf`.
- `regMP0_SMN_IH_CREDIT`, `regMP0_SMN_IH_SW_INT`, and `regMP0_SMN_IH_SW_INT_CTRL` map MP0 interrupt-credit and software-interrupt control registers at `0x00c1` through `0x00c3`.
- `regMP1_SMN_C2PMSG_32` through `regMP1_SMN_C2PMSG_103` map the MP1 mailbox subset at offsets beginning at `0x0260`.
- `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, and `regMP1_SMN_FPS_CNT` map MP1 interrupt and count registers at `0x02c1` through `0x02c4`.
- `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH7` define MP1 external scratch registers at `0x0340` through `0x0347`.
- Every offset macro is paired with a `_BASE_IDX` macro set to `1`.

## Control Flow

There is no runtime control flow. Compile-time structure is the include guard, comments identifying address blocks, and macro definitions.

The intended operational flow is:

1. Driver code selects one of the `reg...` offset macros for an MP 13.0.4 register.
2. The matching `_BASE_IDX` is passed through AMDGPU register-access helpers that know how to map base indices into actual MMIO or SMN windows.
3. If the register has fields, the caller combines this offset header with `mp_13_0_4_sh_mask.h` to pack or unpack field values.

## Dependencies

The header has no includes and no type dependencies. It depends on AMDGPU's generated-register naming conventions and on code that interprets `BASE_IDX`.

Its closest companion is `mp_13_0_4_sh_mask.h`; using offsets without the matching sh/mask file leaves callers with raw addresses but no authoritative field masks for interrupt and scratch fields.

## Integration Points

This file integrates with SMU/MP command submission, firmware mailbox handling, and software interrupt paths that need stable symbolic register names. The MP0 C2PMSG range is broad, covering messages `32` through `127`; the MP1 range is narrower, stopping at `103`, then switching to MP1 interrupt, FPS count, and scratch definitions.

The address-block comments identify `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`, so code generation and human readers can distinguish the MP0 and MP1 SMN windows even though the base address comments are both `0x0`.

## Risks

- The `_BASE_IDX` value is part of the access contract. Accidentally substituting the MP 13.0.5 header would keep many offsets identical but change the base index from `1` to `0`.
- MP0 and MP1 C2PMSG ranges do not have the same endpoint in this file; assuming both run to `127` would reference undefined MP1 macros.
- Address-only macros provide no reserved-bit protection; callers need the companion sh/mask header for safe field writes.
- The generated file has many repetitive definitions, making off-by-one or copy/paste errors difficult to spot manually.
- These offsets are ASIC-specific and should not be used as a generic MP 13 address map.

## Test/Build Signals

Build validation is primarily compile-time: AMDGPU sources that include this header should resolve all selected `regMP*_SMN_*` and `_BASE_IDX` macros without duplicate-definition conflicts. There is no standalone test target for the header.

Runtime confidence depends on MP 13.0.4 hardware or emulation exercising mailbox command paths, software interrupts, and scratch-register access. A strong smoke signal is successful SMU firmware communication using C2PMSG registers and no register-access faults from the base-index mapping.
