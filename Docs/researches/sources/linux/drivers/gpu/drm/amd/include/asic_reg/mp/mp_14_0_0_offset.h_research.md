# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_offset.h

## Purpose

This generated AMDGPU register header maps MP 14.0.0 MP1 SMN register names to offsets. It defines the MP1 C2PMSG mailbox register space, interrupt helper registers, FPS counter, and a complete MP1 external scratch-register window. Unlike the MP 13.x files in this work item, this file is offset-only and does not include MP0 definitions.

## Important APIs/Data Structures

- Header guard: `_mp_14_0_0_OFFSET_HEADER`.
- Register macros follow the `regMP1_SMN_*` naming convention and each register has a paired `<name>_BASE_IDX` macro.
- `mp_SmuMp1_SmnDec` defines `regMP1_SMN_C2PMSG_0` through `regMP1_SMN_C2PMSG_127` at contiguous offsets `0x0240` through `0x02bf`.
- Interrupt and status offsets are `regMP1_SMN_IH_CREDIT` at `0x0340`, `regMP1_SMN_IH_SW_INT` at `0x0341`, `regMP1_SMN_IH_SW_INT_CTRL` at `0x0342`, and `regMP1_SMN_FPS_CNT` at `0x0343`.
- External scratch registers `regMP1_SMN_EXT_SCRATCH0` through `regMP1_SMN_EXT_SCRATCH31` are contiguous at `0x03c0` through `0x03df`.
- All base index values are `0`.

## Control Flow

The file has no executable control flow. It supplies compile-time constants so MP 14.0.0 driver code can choose the correct MP1 register address. In runtime paths, firmware command code typically selects a C2PMSG offset, interrupt code selects an `IH_*` offset, and diagnostic or handoff code selects an `EXT_SCRATCH*` offset.

## Dependencies

- Consumers need a matching MP 14.0.0 shift/mask header or other field definitions to interpret register contents; this file only gives offsets.
- The offsets are tied to the `mp_SmuMp1_SmnDec` address block with base address `0x0`.
- AMDGPU register access helpers provide the actual read/write mechanism and base-index interpretation.
- The file is self-contained at preprocessing time and does not require C type declarations.

## Integration Points

- MP1 firmware mailbox command paths can use the full C2PMSG 0-127 range, including low-numbered message registers absent from the MP 13.x headers in this work item.
- Interrupt handling integrates through the MP1 `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` offsets.
- Firmware frame/status monitoring can use `regMP1_SMN_FPS_CNT`.
- Boot, diagnostics, or firmware-driver handoff code can use all 32 external scratch registers.

## Risks

- MP 14.0.0 moves the MP1 interrupt helper registers to `0x0340`-`0x0343`, while MP 13.x places comparable MP1 interrupt registers near `0x02c1`. Cross-revision reuse of hard-coded offsets is unsafe.
- This header has no MP0 block. Code expecting `regMP0_SMN_*` definitions must not use this file as a drop-in replacement for MP 13.x maps.
- The C2PMSG range starts at message 0 instead of 32. Protocol code must be clear about which message indices are valid for the firmware revision.
- Offset-only definitions do not protect callers from writing registers with reserved bits or side effects.

## Test/Build Signals

- Build signal: MP 14.0.0 sources should resolve `regMP1_SMN_C2PMSG_0` through `regMP1_SMN_C2PMSG_127` and scratch register macros without undefined symbols.
- Static signal: C2PMSG, interrupt, and scratch offsets should remain contiguous in their documented windows, with all `_BASE_IDX` macros set to `0`.
- Runtime signal: firmware mailbox traffic should work across the expected MP1 C2PMSG range, and scratch diagnostics should report values from `0x03c0` through `0x03df`.
- Regression signal: using MP 13.x offsets in MP 14.0.0 paths can cause firmware command timeouts, missing interrupts, or corrupted scratch-state interpretation.
