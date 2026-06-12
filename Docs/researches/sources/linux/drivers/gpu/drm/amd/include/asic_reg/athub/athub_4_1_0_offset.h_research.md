# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_4_1_0_offset.h

## Purpose

This header is the ASIC register offset map for AMD GPU ATHUB 4.1.0. It exports symbolic offsets for ATHUB XPB and RPB registers so generation-specific AMDGPU code can address hardware registers through generated names rather than literal numeric offsets.

The file is declarative. It contains the AMD license block, include guard `_athub_4_1_0_OFFSET_HEADER`, address-block comments, `reg...` offset macros, and matching `..._BASE_IDX` macros. It has no functions, variables, structs, or runtime control logic.

## Important APIs/Data Structures

The public API is the set of generated register macros:

- `athub_xpbdec`, base address `0x3000`: source aperture and destination map registers, CLG configuration, split extra CLG registers `regXPB_CLG_EXTRA0` and `regXPB_CLG_EXTRA1`, P2P BAR setup, peer system BARs, clock/interface/status controls, write-combine status, sticky/sub-control/performance/misc registers, GFX/MM match and validity registers, and GFX/MM unit ID mapping registers.
- `athub_rpbdec`, base address `0x31d0`: ATHUB shared virtual reset request, memory power, misc control, RPB pass password, block level, tag, arbitration, BIF, SDP port, deinterleave/combine, virtual-channel, ATS, and performance counter registers.
- Every register has a `regNAME` offset macro and a `regNAME_BASE_IDX` macro. All base index macros in this file are `0`.
- The file defines 126 register offsets. The first offset is `regXPB_RTR_SRC_APRTR0 0x0000`; the final offset is `regRPB_PERF_COUNTER_STATUS 0x009a`.

## Control Flow

There is no runtime control flow. The header is controlled only by the preprocessor include guard.

The logical ordering follows ATHUB 4.1.0 hardware layout:

1. XPB routing apertures and destination maps are defined first.
2. XPB CLG, BAR, peer BAR, interface, status, sticky, sub-control, performance, match, validity, and unit-ID mapping registers follow.
3. RPB offsets define reset/power/misc controls, request-buffer policy, arbitration, BIF, SDP, deinterleave/combine, virtual-channel, ATS, and performance counter registers.

Consumers expand the macros into numeric offsets used by AMDGPU register access helpers.

## Dependencies

This header has no direct source includes. Its practical dependencies are:

- AMDGPU register-access infrastructure that understands `reg...` offsets and base-index macros.
- A matching ATHUB 4.1.0 shift/mask header or other generated field definitions for composing register values.
- ASIC selection logic that chooses this register layout only for GPUs with ATHUB 4.1.0.
- The generated hardware register database that defines these offsets and block base addresses.

## Integration Points

The header integrates with ATHUB 4.1.0 initialization, reset, power, routing, and diagnostics:

- XPB routing paths use the `regXPB_RTR_SRC_APRTR*` and `regXPB_RTR_DEST_MAP*` families.
- CLG and request identity mapping use `regXPB_CLG_CFG*`, `regXPB_CLG_EXTRA0`, `regXPB_CLG_EXTRA1`, GFX/MM match/validity registers, and `regXPB_CLG_*_UNITID_MAPPING*`.
- P2P and peer BAR programming uses `regXPB_P2P_BAR_CFG`, `regXPB_P2P_BAR*`, setup/delta registers, and `regXPB_PEER_SYS_BAR*`.
- Status, reset, and power flows use `regXPB_WCB_STS`, `regXPB_INTF_STS`, `regXPB_PIPE_STS`, `regXPB_STICKY*`, `regXPB_SUB_CTRL`, `regATHUB_SHARED_VIRT_RESET_REQ`, `regATHUB_MEM_POWER_LS`, and `regATHUB_MISC_CNTL`.
- RPB scheduling, bridge, ATS, and performance paths use `regRPB_ARB_CNTL*`, `regRPB_BIF_CNTL*`, SDP controls, `regRPB_ATS_CNTL*`, and `regRPB_PERF*` registers.

## Risks

- ATHUB 4.1.0 is not a drop-in copy of 3.0.0. The RPB base address is `0x31d0`, offsets are shifted, and some XPB register families are renamed or expanded.
- `regXPB_CLG_EXTRA` from 3.0.0 becomes `regXPB_CLG_EXTRA0` and `regXPB_CLG_EXTRA1`; shared code must handle that generation split explicitly.
- 4.1.0 adds GFX/MM match validity and unit-ID mapping registers and removes the GUS match family present in 3.0.0, so assuming common register availability across versions is unsafe.
- Performance counter register ordering differs from 3.0.0 in the RPB section, so code that assumes contiguous or version-invariant order can read the wrong counter register.
- Manual edits can silently desynchronize generated offsets from hardware behavior.

## Test/Build Signals

- Build signal: ATHUB 4.1.0 AMDGPU code resolves all expected `reg...` and `..._BASE_IDX` names without conflicts.
- Header signal: preprocessing with the matching ATHUB 4.1.0 field definitions succeeds and does not collide with other ATHUB generation headers in the same translation unit.
- Runtime signal: GPU bring-up on ATHUB 4.1.0 hardware completes ATHUB routing, BAR, reset, power, ATS, and RPB initialization without MMIO faults.
- Diagnostic signal: XPB status/sticky registers, shared virtual reset request state, and RPB performance counters report plausible values under driver diagnostics.
- Regression signal: version-diff checks against ATHUB 3.0.0 are useful because this file intentionally changes names, offsets, and register ordering in several areas.
