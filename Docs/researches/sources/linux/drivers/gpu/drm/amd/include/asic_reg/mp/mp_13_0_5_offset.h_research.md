# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_offset.h

## Purpose

This generated AMDGPU register header defines MP 13.0.5 register offsets and base-index selectors. It covers MP0 and MP1 SMN mailbox windows, interrupt-related registers, MP1 frame count and scratch registers, plus a public CRU register for firmware flags.

The file is the address companion to `mp_13_0_5_sh_mask.h`. It does not describe bit fields; it identifies where each register lives and which base index AMDGPU access helpers should use. For this ASIC version, all listed `_BASE_IDX` macros are `0`.

## Important APIs/Data Structures

There are no functions or runtime data structures. The interface is macro-only and protected by `_mp_13_0_5_OFFSET_HEADER`.

Important macro groups:

- `regMP0_SMN_C2PMSG_32` through `regMP0_SMN_C2PMSG_103` define MP0 mailbox offsets beginning at `0x0060`.
- `regMP0_SMN_IH_CREDIT`, `regMP0_SMN_IH_SW_INT`, and `regMP0_SMN_IH_SW_INT_CTRL` define MP0 interrupt-control offsets `0x00c1` through `0x00c3`.
- `regMP1_SMN_C2PMSG_32` through `regMP1_SMN_C2PMSG_127` define a larger MP1 mailbox window from `0x0260` through `0x02bf`.
- `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, and `regMP1_SMN_FPS_CNT` define MP1 interrupt and count registers at `0x02c1` through `0x02c4`.
- `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH8`, then `regMP1_SMN_EXT_SCRATCH10` through `regMP1_SMN_EXT_SCRATCH31`, define MP1 external scratch offsets. `EXT_SCRATCH9` is not present in this header.
- `regMP1_FIRMWARE_FLAGS` defines a public CRU register at `0xbee009`.
- Every register has a matching `_BASE_IDX` macro set to `0`.

## Control Flow

The header has no runtime control flow. It is included during preprocessing and contributes symbolic constants.

The intended register-access sequence is:

1. Select an MP 13.0.5 `reg...` macro.
2. Pass the offset and matching `_BASE_IDX` to AMDGPU register-access helpers.
3. Use `mp_13_0_5_sh_mask.h` when packing or decoding fields for the selected register.

## Dependencies

There are no direct includes or type dependencies. The header depends on AMDGPU generated-register conventions and on helper code that knows how to map base index `0`.

Its field-level dependency is the matching `mp_13_0_5_sh_mask.h`; without that companion file, callers can only use raw register addresses.

## Integration Points

This file integrates with MP/SMU firmware communication paths through MP0 and MP1 C2PMSG mailbox offsets. It also supports interrupt routing through IH credit, software interrupt, and interrupt-control registers.

MP1 scratch registers provide integration points for firmware status or diagnostic exchange. `regMP1_FIRMWARE_FLAGS` belongs to the `mp_SmuMp1Pub_CruDec` address block and exposes a public firmware status/control register distinct from the SMN mailbox windows.

## Risks

- MP 13.0.5 has base index `0`, while similar MP 13.0.4 offsets use base index `1`; mixing headers can silently route accesses through the wrong base.
- The MP0 mailbox range stops at `103`, while MP1 runs to `127`; code must not assume symmetric mailbox coverage.
- `EXT_SCRATCH9` is absent while scratch 8 and 10-31 are present. Sequential loops over scratch macros need an explicit map rather than token-pasting every number.
- `regMP1_FIRMWARE_FLAGS` uses a much larger address value than the SMN offsets; access helpers must use the correct address block semantics.
- As a generated address header, it provides no guard against protocol misuse or writes to reserved fields.

## Test/Build Signals

Build signals include successful preprocessing and compilation of AMDGPU code that references MP 13.0.5 registers, especially code paths using the asymmetric MP0/MP1 mailbox ranges and firmware flags register.

Runtime signals are successful firmware mailbox traffic, interrupt signaling, MP1 scratch access, and correct observation of firmware flags on MP 13.0.5 hardware. Access failures would likely show up as SMU command timeouts, bad firmware status reads, or interrupt handling failures.
