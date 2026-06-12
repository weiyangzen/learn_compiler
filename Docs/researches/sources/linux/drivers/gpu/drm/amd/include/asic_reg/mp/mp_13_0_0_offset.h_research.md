# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_0_offset.h

## Purpose

This generated AMDGPU MP 13.0.0 header defines register offsets and base-index macros for MP/SMU address blocks. It supplies the address side of the register contract and is meant to be paired with MP 13.0.0 shift/mask macros when code reads or writes fields.

## Important APIs/Data Structures

- The public surface is preprocessor constants guarded by `_mp_13_0_0_OFFSET_HEADER`.
- Register address macros use `reg<register_name>`, for example `regMP0_SMN_C2PMSG_32`.
- Every defined register has a companion `<register>_BASE_IDX` macro set to `0`.
- MP0 and MP1 SMN C2PMSG ranges are contiguous where present: MP0 `0x0060` through `0x00a7`, and MP1 `0x0260` through `0x02bf`.
- Special-purpose offsets include interrupt registers around `0x00c1` and `0x02c1`, MP1 scratch registers around `0x0340`, and firmware flag registers at `0xbee009`.

## Control Flow

There is no runtime control flow. Inclusion exposes constants used by register access expressions. The file is ordered by address block: `mp_SmuMp0_SmnDec`, `mp_SmuMp1_SmnDec`, `mp_SmuMp1Pub_CruDec`, and `mp_SmuMpIOPub_CruDec`.

Within each block, macros are emitted in register order. Consumers choose the correct address macro and base index, then use shift/mask macros from a matching field-layout header to encode or decode values.

## Dependencies

The header has no includes and no C type dependencies. Its functional dependency is compatibility with AMDGPU register helper conventions that consume `reg...` and `..._BASE_IDX` macros. It also depends on matching field-layout headers, especially `mp_13_0_0_sh_mask.h`, for safe bitfield manipulation.

## Integration Points

- `mp_SmuMp0_SmnDec` defines MP0 SMN C2PMSG registers `32` through `103` at `0x0060` through `0x00a7`, plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`.
- `mp_SmuMp1_SmnDec` defines MP1 SMN C2PMSG registers `32` through `127` at `0x0260` through `0x02bf`, plus MP1 interrupt registers, `FPS_CNT`, `PUB_CTRL`, and extended scratch registers.
- MP1 extended scratch coverage includes `EXT_SCRATCH0` through `EXT_SCRATCH8` and `EXT_SCRATCH10` through `EXT_SCRATCH31`; `EXT_SCRATCH9` is not defined in this header.
- Public CRU blocks define `regMP1_FIRMWARE_FLAGS` and `regMPIO_FIRMWARE_FLAGS`, both at `0xbee009`.

## Risks

- Offsets are hardware ABI constants. Incorrect values are not caught by the compiler and can cause accesses to the wrong MP register.
- MP0 and MP1 C2PMSG ranges share naming and structure but use different offset ranges; a prefix mix-up changes the target block.
- This file is broader than the 13.0.2 offset header in the same directory: MP 13.0.0 includes MP1 C2PMSG up to `127`, `PUB_CTRL`, many extended scratch registers, and MPIO firmware flags.
- The `BASE_IDX` value is uniformly `0`; code should not infer that future or other IP-version headers will keep that invariant.

## Test/Build Signals

- Compile signal: users should build with no missing `reg...` or `_BASE_IDX` macros for MP 13.0.0 paths.
- Static sanity signal: the file contains 419 `#define` lines and 4 address-block sections.
- Pairing signal: register names here should have corresponding field macros in `mp_13_0_0_sh_mask.h` when fields are needed.
- Runtime signal: mailbox, interrupt, scratch, firmware flag, and FPS counter accesses on MP 13.0.0 hardware validate that callers selected the correct register family and offset.
