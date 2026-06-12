# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_3_0_0_offset.h

## Purpose

This header is the ASIC register offset map for the AMD GPU ATHUB 3.0.0 block. It gives symbolic preprocessor names for ATHUB XPB and RPB hardware registers so AMDGPU code can use generated register names instead of literal MMIO offsets.

The file is declarative. It contains the AMD license block, include guard `_athub_3_0_0_OFFSET_HEADER`, address-block comments, `reg...` offset macros, and matching `..._BASE_IDX` macros. It has no executable code, runtime state, or C data definitions.

## Important APIs/Data Structures

The public API is the macro namespace exported by the header:

- `athub_xpbdec`, base address `0x3000`: 14 source aperture registers, 14 destination map registers, lane/grouping configuration registers `regXPB_CLG_CFG0` through `regXPB_CLG_CFG7`, extra/mask lane grouping registers, write-combine buffer status, host/P2P BAR setup, peer system BARs, clock gating, interface status/configuration, pipe status, sub-control, sticky status, misc/performance knobs, and GFX/MM/GUS match/mask registers.
- `athub_rpbdec`, base address `0x31b0`: RPB pass password, block level, tag, arbitration, BIF, ATHUB misc and memory power, SDP port, deinterleave/combine, virtual-channel switching, performance counter, and ATS control offsets.
- Every register has a `regNAME` macro with a compact offset value and a `regNAME_BASE_IDX` macro. All base index macros in this file are `0`.
- The file defines 112 register offsets. The first offset is `regXPB_RTR_SRC_APRTR0 0x0000`; the final offset is `regRPB_ATS_CNTL2 0x008a`.

## Control Flow

There is no runtime control flow. The only control behavior is preprocessor inclusion through the include guard.

The logical flow of the file is its hardware layout:

1. The XPB decoder section enumerates routing apertures and destination maps first.
2. XPB configuration then moves through CLG, write-combine, host/P2P BAR, peer BAR, clock, interface, status, reset/stall, sticky, and match/mask registers.
3. The RPB decoder section lists request-buffer policy, arbitration, bridge, ATHUB power/misc, SDP, virtual-channel, performance counter, and ATS offsets.

Consumers combine these offsets with AMDGPU register read/write helpers and, when writing fields, with companion shift/mask definitions.

## Dependencies

This header has no `#include` directives and does not require C types. Its practical dependencies are:

- AMDGPU low-level register-access code that interprets `reg...` offsets and `..._BASE_IDX` values for the selected ASIC generation.
- The matching ATHUB 3.0.0 shift/mask header for bitfield positions inside these registers.
- ASIC selection code that includes this header only for GPUs using the ATHUB 3.0.0 register layout.
- The generated hardware register database that supplies the numeric offsets and block base addresses.

## Integration Points

This file integrates wherever AMDGPU programs ATHUB 3.0.0 behavior:

- XPB routing paths use the `regXPB_RTR_SRC_APRTR*` and `regXPB_RTR_DEST_MAP*` families to map source apertures to destinations.
- P2P and peer BAR setup uses `regXPB_P2P_BAR_CFG`, `regXPB_P2P_BAR*`, `regXPB_P2P_BAR_SETUP`, delta registers, and `regXPB_PEER_SYS_BAR*`.
- Flow-control and status diagnostics use `regXPB_WCB_STS`, `regXPB_INTF_STS`, `regXPB_PIPE_STS`, `regXPB_STICKY`, and `regXPB_STICKY_W1C`.
- RPB arbitration, bridge, and virtual-channel code uses `regRPB_ARB_CNTL*`, `regRPB_BIF_CNTL*`, `regRPB_VC_SWITCH_RDWR`, and SDP port controls.
- Performance and ATS programming use `regRPB_PERF*` and `regRPB_ATS_CNTL*`.

Because these are offsets only, callers must pair them with the correct 3.0.0 bitfield macros before forming register values.

## Risks

- A wrong offset sends MMIO access to the wrong register, which can break routing, P2P BAR setup, request arbitration, power handling, or ATS behavior.
- The repeated indexed families are easy to misuse if code assumes more entries than are defined or assumes all gaps are absent. For example, XPB offsets skip from `0x0032` to `0x0034`, and the RPB section has gaps before several registers.
- This generation uses `regXPB_CLG_EXTRA` and `regXPB_CLG_EXTRA_MSK`; later generations split or add related registers, so shared code must not assume identical names across ATHUB versions.
- `_BASE_IDX` is uniformly `0` here, but portable AMDGPU code should still use the generated base-index macro instead of hard-coding the value.
- Manual edits are risky because the header appears generated from hardware register descriptions.

## Test/Build Signals

- Build signal: AMDGPU code for ATHUB 3.0.0 compiles with all expected `reg...` and `..._BASE_IDX` symbols resolved.
- Header signal: preprocessing this file produces no duplicate macro or include-guard conflicts when included with the matching shift/mask header.
- Runtime signal: GPU initialization on ATHUB 3.0.0 hardware completes without MMIO faults in ATHUB routing, P2P, RPB, or ATS setup paths.
- Diagnostic signal: XPB sticky/status registers and RPB performance counter reads return plausible values when exercised by driver debug or bring-up tooling.
- Regression signal: generated-header consistency checks, if available, should confirm the offsets still match the authoritative ATHUB 3.0.0 register database.
