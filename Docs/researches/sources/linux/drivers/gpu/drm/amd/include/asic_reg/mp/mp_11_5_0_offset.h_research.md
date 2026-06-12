# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_offset.h

## Purpose

This header defines MP 11.5.0 register offsets for AMD management processor SMN register blocks. It provides symbolic `mm...` register addresses plus `..._BASE_IDX` selectors so driver code can access registers without embedding numeric offsets directly.

The file is an address map. It does not describe bitfield layout; its natural companion is `mp_11_5_0_sh_mask.h`, which supplies field masks and shifts for many of the same register names.

## Important APIs/Data Structures

There are no functions, enums, or structs. The exposed API is a set of preprocessor constants:

- `mmMP0_SMN_C2PMSG_32` through `mmMP0_SMN_C2PMSG_103` map MP0 mailbox registers to offsets `0x0060` through `0x00a7`.
- `mmMP0_SMN_IH_CREDIT`, `mmMP0_SMN_IH_SW_INT`, and `mmMP0_SMN_IH_SW_INT_CTRL` map MP0 interrupt-related registers at `0x00c1` through `0x00c3`.
- `mmMP1_SMN_C2PMSG_32` through `mmMP1_SMN_C2PMSG_127` map the MP1 mailbox window from `0x0260` through `0x02bf`.
- `mmMP1_SMN_IH_CREDIT`, `mmMP1_SMN_IH_SW_INT`, `mmMP1_SMN_IH_SW_INT_CTRL`, and `mmMP1_SMN_FPS_CNT` map MP1 interrupt/FPS registers at `0x02c1` through `0x02c4`.
- `mmMP1_SMN_EXT_SCRATCH0` through `mmMP1_SMN_EXT_SCRATCH7` map MP1 extended scratch registers at `0x03c0` through `0x03c7`.
- Every register has a matching `..._BASE_IDX` macro, and every one in this file is `0`.

The file is organized into two address blocks: `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec`, both with base address `0x0`.

## Control Flow

This header has no runtime control flow. Its compile-time flow is guarded by `_mp_11_5_0_OFFSET_HEADER` and then expands a fixed set of register address constants.

The effective consumer flow is:

1. Include this offset header for MP 11.5.0 ASIC support.
2. Use an `mm...` macro as the register selector in an SMN/MMIO access helper.
3. Supply the matching `..._BASE_IDX` if the access helper requires a base index argument.
4. Use a matching shift/mask header when reading or writing individual bitfields rather than full register values.

## Dependencies

The header depends only on the C preprocessor. It includes no other headers and introduces no type dependencies.

Semantic correctness depends on the register access layer interpreting these numeric offsets in the MP SMN address space for the MP 11.5.0 hardware generation. The file assumes base index `0` for every listed register, so consumers must not invent alternate base indices without a matching hardware description.

## Integration Points

This file integrates with AMD GPU driver code that communicates with MP0 and MP1 hardware through named register offsets. Typical integration points include:

- SMU/MP mailbox transactions using `C2PMSG` registers.
- Interrupt credit, software interrupt, and interrupt acknowledgement paths through `IH_*` registers.
- Firmware performance or diagnostic paths that use `MP1_SMN_FPS_CNT`.
- Firmware or driver scratch-state exchange via `MP1_SMN_EXT_SCRATCH0..7`.
- Generation-specific ASIC register include selection for MP 11.5.0 devices.

Because this is an offset-only header, bitfield encoding should come from the paired sh/mask file rather than hard-coded shifts in consuming code.

## Risks

- Offsets are hardware contract values. A single wrong number can redirect a register access to a different mailbox, interrupt, or scratch register.
- MP1 exposes a larger mailbox range than MP0 in this file: MP0 ends at `C2PMSG_103`, while MP1 extends to `C2PMSG_127`. Code that assumes equal window sizes can miss valid MP1 registers or overrun MP0 coverage.
- The uniform `_BASE_IDX 0` values are easy to ignore, but they may be part of the expected access-helper signature. Omitting or substituting them can break builds or select the wrong register aperture in generic code.
- This header does not validate protocol-level mailbox usage. The numeric register exists, but command sequencing and payload meaning are defined elsewhere.
- Mixing this file with a different generation's sh/mask header can compile while still being wrong if register layouts diverge.

## Test/Build Signals

Useful signals are mostly build and hardware smoke tests:

- The include guard `_mp_11_5_0_OFFSET_HEADER` should prevent repeated inclusion problems.
- Driver code should compile without undefined `mmMP*_SMN_*` macros when MP 11.5.0 support includes this header.
- Static checks can compare the sequential mailbox ranges: MP0 `0x0060..0x00a7`, MP1 `0x0260..0x02bf`, and scratch `0x03c0..0x03c7`.
- Runtime validation requires hardware or register-access tests that exercise mailbox reads/writes and interrupt control paths.
- No build or runtime test was run for this research item; the file was reviewed as a pure register offset definition.
