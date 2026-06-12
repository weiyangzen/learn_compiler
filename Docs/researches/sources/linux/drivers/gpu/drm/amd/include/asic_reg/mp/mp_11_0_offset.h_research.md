# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_offset.h

## Purpose

This header defines MP 11.0 register offsets and base-index constants for AMDGPU MP/SMU register access. Despite the filename, the header guard identifies it as `_mp_11_0_2_OFFSET_HEADER`, indicating the generated content is tied to an MP 11.0.2-style register map.

It covers MP0 and MP1 SMN decoded blocks and also includes a small `mp_SmuMp1Pub_MmuDec` section with SMN-addressed PMI registers.

## Important APIs/Data Structures

- Header guard: `_mp_11_0_2_OFFSET_HEADER`.
- Register macros use the `mmMP*_SMN_*` pattern for MMIO-style register offsets and `smnMP1_*` for absolute SMN-addressed PMI symbols.
- All `_BASE_IDX` values in the MP0/MP1 SMN sections are `0`.
- MP0 SMN block:
  - `mmMP0_SMN_C2PMSG_32..103` span `0x0060..0x00a7`.
  - `mmMP0_SMN_ACTIVE_FCN_ID` is at `0x00c0`.
  - `mmMP0_SMN_IH_CREDIT`, `mmMP0_SMN_IH_SW_INT`, and `mmMP0_SMN_IH_SW_INT_CTRL` are at `0x00c1..0x00c3`.
- MP1 SMN block:
  - `mmMP1_SMN_C2PMSG_32..103` span `0x0260..0x02a7`.
  - `mmMP1_SMN_ACTIVE_FCN_ID` is at `0x02c0`.
  - `mmMP1_SMN_IH_CREDIT`, `mmMP1_SMN_IH_SW_INT`, `mmMP1_SMN_IH_SW_INT_CTRL`, `mmMP1_SMN_FPS_CNT`, and `mmMP1_SMN_PUB_CTRL` are at `0x02c1..0x02c5`.
  - `mmMP1_SMN_EXT_SCRATCH0..7` span `0x03c0..0x03c7`.
- MP1 public MMU/PMI symbols:
  - `smnMP1_PMI_3_START` is `0x3030204`.
  - `smnMP1_PMI_3_FIFO` is `0x3030208`.
  - `smnMP1_PMI_3` is `0x3030600`.

No functions, structs, or enums are defined.

## Control Flow

The file has no runtime control flow. It defines constants that are consumed by register-access code. Runtime sequencing for mailbox commands, active function selection, interrupt handling, scratch use, public control, and PMI access is implemented outside this header.

## Dependencies

The header has no direct includes. It depends on AMDGPU register-access conventions for `mm` offsets, `_BASE_IDX` values, and `smn` absolute addresses. A matching MP 11.0 shift/mask header is needed to interpret register fields, though it is not one of the listed source files for this work item.

The content overlaps with `mp_11_0_8_offset.h` but includes additional `ACTIVE_FCN_ID`, `PUB_CTRL`, and PMI symbols.

## Integration Points

The C2P message offsets integrate with MP0/MP1 firmware mailbox command paths. `ACTIVE_FCN_ID` integrates with function or virtualization context tracking. `IH_*` registers integrate with interrupt credit, software interrupt, mask, and acknowledgement handling. `FPS_CNT`, `PUB_CTRL`, and `EXT_SCRATCH0..7` integrate with MP1 firmware-facing counters, control, and scratch-state exchange. The `smnMP1_PMI_3*` symbols integrate with MP1 PMI access through absolute SMN addresses rather than the `mm` offset/base-index pair pattern.

## Risks

- The filename and header guard version differ (`mp_11_0` file name versus `_mp_11_0_2_OFFSET_HEADER` guard), which may confuse manual audits or generated include checks.
- This map is similar to MP 11.0.8 but not identical; using it for the wrong ASIC variant can expose or hide registers such as `ACTIVE_FCN_ID`, `PUB_CTRL`, or PMI.
- The `smnMP1_PMI_3*` symbols are absolute-looking SMN addresses, unlike the small `mm` offsets. Mixing the access method would target the wrong address.
- Generated contiguous C2P ranges are easy to treat as arrays, but the header exposes only named macros and does not guarantee a caller-side iteration contract.

## Test/Build Signals

Build signals include successful compilation of consumers using `mmMP*_SMN_*`, `_BASE_IDX`, and `smnMP1_PMI_3*` symbols. Runtime signals include successful firmware mailbox transactions, correct interrupt behavior, valid active-function reporting, scratch-register exchange, and PMI access using the `smn` addresses.
