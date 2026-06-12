# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_offset.h

## Purpose

This generated AMDGPU register header maps MP 13.0.8 management-processor register names to offsets. It is the address half of the MP 13.0.8 register contract, covering MP0 and MP1 SMN C2PMSG mailbox ranges, interrupt support registers, MP1 scratch registers, and an MP1 public firmware flag register.

## Important APIs/Data Structures

- Header guard: `_mp_13_0_8_OFFSET_HEADER`.
- Register macros follow `regMP0_*`, `regMP1_*`, and `regMP1_FIRMWARE_FLAGS` naming, with a matching `<name>_BASE_IDX` macro for each register.
- MP0 block `mp_SmuMp0_SmnDec` defines `regMP0_SMN_C2PMSG_32` through `regMP0_SMN_C2PMSG_103` at `0x0060` through `0x00a7`, plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` at `0x00c1` through `0x00c3`.
- MP1 block `mp_SmuMp1_SmnDec` defines `regMP1_SMN_C2PMSG_32` through `regMP1_SMN_C2PMSG_127` at `0x0260` through `0x02bf`, `IH_CREDIT` through `FPS_CNT` at `0x02c1` through `0x02c4`, and `EXT_SCRATCH0` through `EXT_SCRATCH7` at `0x0340` through `0x0347`.
- Public CRU block `mp_SmuMp1Pub_CruDec` defines `regMP1_FIRMWARE_FLAGS` at `0xbee009`.
- All base index macros in this file are `0`.

## Control Flow

This file contains no runtime branches or functions. Its control role is compile-time selection of the correct numeric register offset. Driver code includes the header for MP 13.0.8, picks a macro for a mailbox, interrupt, scratch, or public firmware flag register, and passes that value to the AMDGPU register access layer.

## Dependencies

- The companion field-definition header is `mp_13_0_8_sh_mask.h`.
- Consumers depend on AMDGPU ASIC selection to include MP 13.0.8 definitions only for hardware that uses this map.
- The comments identify SMN decode blocks with base address `0x0`; register access code is responsible for applying any transport-specific addressing.
- No C types or external declarations are required because the file is preprocessor-only.

## Integration Points

- SMU command and response handling can integrate through the MP0 and MP1 C2PMSG windows.
- Interrupt paths can use the MP0 and MP1 `IH_*` offsets with the companion shifts and masks.
- MP1 firmware diagnostics or handoff code can use the `FPS_CNT` and `EXT_SCRATCH0` through `EXT_SCRATCH7` offsets.
- Firmware-status code can read `regMP1_FIRMWARE_FLAGS` in the MP1 public CRU block.

## Risks

- This header is close to but not identical with other MP 13.x register maps. For example, `regMP1_FIRMWARE_FLAGS` is `0xbee009` here, while MP 13.0.6 uses a different value.
- MP1 exposes only `EXT_SCRATCH0` through `EXT_SCRATCH7` in this revision, unlike MP 13.0.6's larger scratch list. Generic loops over scratch registers must be revision-aware.
- Offset macros do not encode access width, side effects, or ordering requirements. Callers must know the firmware protocol for each register.
- Generated headers can compile even when semantically mismatched with firmware expectations, so runtime command timeouts are a key risk.

## Test/Build Signals

- Build signal: ASIC-specific code should resolve all referenced `regMP*_SMN_*` macros when this header is included.
- Static signal: C2PMSG offsets should be contiguous across the listed ranges, and all `_BASE_IDX` macros should remain `0`.
- Runtime signal: firmware mailbox commands should complete when the MP 13.0.8 path uses these offsets; interrupt paths should target `0x00c1`-`0x00c3` for MP0 and `0x02c1`-`0x02c3` for MP1.
- Regression signal: a bad firmware flag or scratch offset can appear as incorrect firmware state reporting even if normal compilation succeeds.
