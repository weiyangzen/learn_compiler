# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_offset.h

## Purpose

This generated AMDGPU ASIC register header maps MP 15.0.0 management-processor register names to offsets and base indices. It is an address-definition companion to `mp_15_0_0_sh_mask.h`, which provides field masks and shifts.

The file covers `mp_SmuMpASP_SmnDec`, `mp_SmuMpASPPub_PcruDec`, `mp_SmuMp1_SmnDec`, and `mp_SmuMp1Pub_CruDec` address blocks.

## Important APIs/Data Structures

The public API is preprocessor macros:

- Header guard: `_mp_15_0_0_OFFSET_HEADER`.
- `regMPASP_SMN_C2PMSG_60` through `regMPASP_SMN_C2PMSG_79`, plus selected `100-103` and `109`, map MPASP SMN C2P registers with base index `0`.
- `regMPASP_SMN_IH_CREDIT`, `regMPASP_SMN_IH_SW_INT`, and `regMPASP_SMN_IH_SW_INT_CTRL` map MPASP interrupt-helper registers at `0x0140` through `0x0142`, base index `0`.
- `regMPASP_PCRU1_MPASP_C2PMSG_64` through `regMPASP_PCRU1_MPASP_C2PMSG_71` map public MPASP PCRU C2P registers at offsets `0x4280` through `0x4287`, base index `3`, with address block base `0x3800000`.
- `regMP1_SMN_C2PMSG_0` through `regMP1_SMN_C2PMSG_127` map a contiguous MP1 SMN C2P range from `0x0040` through `0x00bf`, base index `1`.
- `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, and `regMP1_SMN_FPS_CNT` map `0x0140` through `0x0143`, base index `1`.
- `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH31` map `0x01c0` through `0x01df`, base index `1`.
- `regMP1_CRU1_MP1_FIRMWARE_FLAGS` maps the MP1 public CRU firmware flags register at offset `0x4009`, base index `5`, with address block base `0x3b00000`.

## Control Flow

There is no executable control flow. Inclusion exposes numeric constants used by callers' register-access control flow. Runtime use is: select the MP 15.0.0 register macro, pass the offset and `_BASE_IDX` to the proper AMDGPU register access helper, and use `mp_15_0_0_sh_mask.h` to manipulate fields.

The file's ordering follows address blocks and increasing offsets. That ordering helps audit contiguous hardware ranges but does not affect compilation.

## Dependencies

The header has no includes. It depends on the C preprocessor and on AMDGPU infrastructure that gives semantic meaning to base indices `0`, `1`, `3`, and `5`.

Its closest companion is `mp_15_0_0_sh_mask.h`. The two files must be kept together because offsets without masks leave field layout ambiguous, and masks without offsets do not identify register addresses.

## Integration Points

This header integrates with firmware command submission through MP1 and MPASP C2P mailboxes, MPASP public PCRU mailbox access, software interrupt delivery, FPS/counter reads, scratch register exchange, and MP1 firmware flag inspection.

MP 15.0.0 adds a public MPASP PCRU C2P range distinct from MPASP SMN C2P registers. Callers must choose the address domain deliberately because both use `MPASP` naming but different base indices and offset ranges.

## Risks

Base-index mistakes are high risk. Several registers share the same numeric offsets across MP1 and MPASP SMN blocks; using the wrong base index changes the hardware target while leaving the offset plausible.

Compared with MP 14.0.2, this header's MPASP SMN C2P coverage is narrower and includes a separate MPASP public PCRU range. Code ported between generations must not assume identical MPASP register availability.

The header does not describe access side effects, reset values, synchronization, or firmware protocol payloads. Those are required context for safe mailbox and interrupt operations.

## Test/Build Signals

Compile-time inclusion validates syntax and catches missing register macros used by MP 15.0.0 driver paths. Static validation can check that contiguous ranges are monotonic, `_BASE_IDX` values match their address blocks, and every used register has corresponding field macros in `mp_15_0_0_sh_mask.h`.

Runtime signals include successful MP1 and MPASP firmware messaging, MPASP public PCRU C2P access, software interrupt credit/ack behavior, scratch register exchange, and firmware flag reads on MP 15.0.0 hardware.
