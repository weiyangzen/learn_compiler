# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_offset.h

## Purpose

This generated AMDGPU register header maps MP 13.0.6 management-processor SMN register names to numeric offsets. It covers MP0 and MP1 C2PMSG mailbox windows, interrupt-handler doorbell/control registers, MP1 scratch/status registers, and one MP1 public firmware flag register. The file contains no executable logic; its value is the stable macro contract consumed by ASIC-specific driver code.

## Important APIs/Data Structures

- Header guard: `_mp_13_0_6_OFFSET_HEADER`.
- Offset macros use the `reg<block>_<register>` form, for example `regMP0_SMN_C2PMSG_32`, `regMP1_SMN_IH_SW_INT_CTRL`, and `regMP1_FIRMWARE_FLAGS`.
- Every register macro is paired with a `<name>_BASE_IDX` macro. In this file all base indices are `0`.
- MP0 block `aid_mp_SmuMp0_SmnDec` defines `regMP0_SMN_C2PMSG_32` through `regMP0_SMN_C2PMSG_103` at offsets `0x0060` through `0x00a7`, followed by `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` at `0x00c1` through `0x00c3`.
- MP1 block `aid_mp_SmuMp1_SmnDec` defines `regMP1_SMN_C2PMSG_32` through `regMP1_SMN_C2PMSG_127` at offsets `0x0260` through `0x02bf`, `IH_CREDIT` through `PUB_CTRL` at `0x02c1` through `0x02c5`, and `EXT_SCRATCH` registers at `0x0340` and above.
- The MP1 scratch list includes `EXT_SCRATCH0` through `EXT_SCRATCH8`, then `EXT_SCRATCH10` through `EXT_SCRATCH31`; `EXT_SCRATCH9` is not defined here.
- Public CRU block `aid_mp_SmuMp1Pub_CruDec` defines `regMP1_FIRMWARE_FLAGS` at `0xbee00a`.

## Control Flow

There is no runtime control flow in this header. Driver source that includes it chooses a register macro, combines it with the register-access layer's base-index handling, and performs MMIO or SMN reads/writes. The logical flow is therefore compile-time symbol selection: MP0 mailbox access uses the `MP0_SMN_*` offsets, MP1 mailbox and scratch access uses the `MP1_SMN_*` offsets, and public firmware flag access uses `regMP1_FIRMWARE_FLAGS`.

## Dependencies

- The companion field-definition header for this ASIC is `mp_13_0_6_sh_mask.h`; this file gives register addresses while the companion gives bit shifts and masks.
- Consumers depend on AMDGPU register access helpers and ASIC selection code to include the correct generated header for MP 13.0.6.
- The numeric offsets assume the SMN address blocks named in the comments and a base address of `0x0`.
- The macros are plain C preprocessor definitions and require no declarations or types from other headers.

## Integration Points

- SMU/MP firmware command paths can use the `C2PMSG` mailbox offsets to exchange command, argument, response, and status words with the firmware.
- Interrupt-generation and acknowledgement paths can use `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` offsets together with the companion masks.
- MP1 scratch registers provide integration storage for firmware-visible state, diagnostics, boot handoff, or driver-firmware protocol values.
- `regMP1_FIRMWARE_FLAGS` connects MP SMN code with the public CRU firmware status area.

## Risks

- Register offsets are ASIC-specific. Accidentally including this header for a different MP revision can silently direct reads and writes to the wrong hardware registers.
- MP0 only exposes C2PMSG 32-103 here, while MP1 exposes 32-127 plus extra registers. Code that assumes symmetric MP0/MP1 windows will miss this difference.
- The missing `regMP1_SMN_EXT_SCRATCH9` is a notable gap; loops over scratch indices cannot assume every number from 0 through 31 is defined.
- Because this file contains generated constants, hand edits are risky unless synchronized with the hardware register database and the companion mask header.

## Test/Build Signals

- Build signal: any consumer using one of these macros should compile without undefined-register errors when MP 13.0.6 support is enabled.
- Header hygiene signal: the guard should prevent duplicate macro definition inside a translation unit.
- Integration signal: mailbox transactions should target the expected contiguous C2PMSG ranges, and interrupt handling should use `0x00c1`-`0x00c3` for MP0 or `0x02c1`-`0x02c3` for MP1.
- Regression signal: failures often appear as firmware command timeouts, wrong interrupt acknowledgement behavior, or invalid scratch-register diagnostics rather than as direct compile errors.
