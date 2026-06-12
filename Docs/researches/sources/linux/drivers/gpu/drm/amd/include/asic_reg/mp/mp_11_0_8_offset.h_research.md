# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_offset.h

## Purpose

This header defines MP 11.0.8 SMN register offsets and base-index constants for AMDGPU MP/SMU register access. It describes the register-address layer for the MP0 and MP1 SMN decoded blocks on this ASIC variant.

Compared with the MP 10.0 offset map in this work item, the MP 11.0.8 map keeps the same `C2PMSG_32..103` and interrupt-register layout, keeps MP1 `FPS_CNT`, and adds MP1 external scratch registers.

## Important APIs/Data Structures

- Header guard: `_mp_11_0_8_OFFSET_HEADER`.
- Register offset macros use the `mmMP0_SMN_*` and `mmMP1_SMN_*` generated naming style.
- Every register has a paired `_BASE_IDX` macro, all set to `0`.
- MP0 SMN block:
  - `mmMP0_SMN_C2PMSG_32` starts at `0x0060`.
  - `mmMP0_SMN_C2PMSG_103` ends the contiguous C2P range at `0x00a7`.
  - `mmMP0_SMN_IH_CREDIT`, `mmMP0_SMN_IH_SW_INT`, and `mmMP0_SMN_IH_SW_INT_CTRL` are at `0x00c1`, `0x00c2`, and `0x00c3`.
- MP1 SMN block:
  - `mmMP1_SMN_C2PMSG_32` starts at `0x0260`.
  - `mmMP1_SMN_C2PMSG_103` ends the contiguous C2P range at `0x02a7`.
  - `mmMP1_SMN_IH_CREDIT`, `mmMP1_SMN_IH_SW_INT`, `mmMP1_SMN_IH_SW_INT_CTRL`, and `mmMP1_SMN_FPS_CNT` are at `0x02c1..0x02c4`.
  - `mmMP1_SMN_EXT_SCRATCH0..7` occupy `0x03c0..0x03c7`.

The data structure is a generated macro table; there are no structs, functions, or enums.

## Control Flow

The file does not implement runtime control flow. It supplies compile-time offsets used by register read/write paths. Runtime mailbox sequencing, polling, interrupt handling, and scratch-register protocols are implemented by callers.

## Dependencies

The header has no includes. It depends on:

- `mp_11_0_8_sh_mask.h` for the field layout of these same registers.
- AMDGPU register-access helpers that accept `mm` offsets and `_BASE_IDX` values.

Its generated names also overlap heavily with MP 10.0 and MP 11.0 headers, so include ordering and ASIC-specific header selection matter.

## Integration Points

The `C2PMSG` ranges integrate with command-to-processor mailbox traffic for MP0 and MP1. The `IH_*` registers integrate with software interrupt generation, masking, acknowledgement, and interrupt credit handling. `FPS_CNT` exposes an MP1 counter. The `EXT_SCRATCH0..7` registers provide MP1-visible scratch storage for firmware/driver coordination.

MP1 offsets sit in a higher range than MP0, preserving the familiar `0x0200` separation for the common mailbox block.

## Risks

- The register names are shared with other MP generations; including the wrong ASIC variant can compile but produce incorrect hardware accesses.
- `EXT_SCRATCH0..7` are present here but not in MP 10.0, so cross-generation code needs feature gating.
- This MP 11.0.8 header does not include `ACTIVE_FCN_ID`, `PUB_CTRL`, or PMI symbols present in the broader MP 11.0 offset header in this work item.
- All `_BASE_IDX` macros are zero, making it easy to miss an address-space change if future generated files differ.

## Test/Build Signals

Compile-time signals are successful resolution of the MP 11.0.8 `mmMP*_SMN_*` symbols and no macro conflicts with other MP headers. Runtime signals include successful MP1/MP0 mailbox commands, interrupt delivery and acknowledgement, valid `FPS_CNT` reads, and expected behavior when firmware or diagnostics use `EXT_SCRATCH0..7`.
