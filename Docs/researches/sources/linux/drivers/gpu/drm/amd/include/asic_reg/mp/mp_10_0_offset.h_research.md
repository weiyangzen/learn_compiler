# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_10_0_offset.h

## Purpose

This header defines MP 10.0 SMN register offsets and base-index constants for AMDGPU MP/SMU register access. It is the address companion to `mp_10_0_default.h` and `mp_10_0_sh_mask.h`: callers use these `mm...` macros to select hardware registers and use the shift/mask header to interpret fields.

The file covers the `mp_SmuMp0_SmnDec` and `mp_SmuMp1_SmnDec` address blocks, both with base address `0x0`.

## Important APIs/Data Structures

- Header guard: `_mp_10_0_OFFSET_HEADER`.
- Register offset macros use the form `mmMP0_SMN_*` and `mmMP1_SMN_*`.
- Each register has a paired `_BASE_IDX` macro, and all base-index values in this file are `0`.
- MP0 C2P message registers:
  - `mmMP0_SMN_C2PMSG_32` starts at `0x0060`.
  - The sequence runs contiguously through `mmMP0_SMN_C2PMSG_103` at `0x00a7`.
  - Interrupt-related registers are `mmMP0_SMN_IH_CREDIT` at `0x00c1`, `mmMP0_SMN_IH_SW_INT` at `0x00c2`, and `mmMP0_SMN_IH_SW_INT_CTRL` at `0x00c3`.
- MP1 C2P message registers:
  - `mmMP1_SMN_C2PMSG_32` starts at `0x0260`.
  - The sequence runs contiguously through `mmMP1_SMN_C2PMSG_103` at `0x02a7`.
  - Interrupt-related registers are `mmMP1_SMN_IH_CREDIT` at `0x02c1`, `mmMP1_SMN_IH_SW_INT` at `0x02c2`, and `mmMP1_SMN_IH_SW_INT_CTRL` at `0x02c3`.
  - `mmMP1_SMN_FPS_CNT` is at `0x02c4`.

There are no functions or structs. The important structure is the repeated offset/base-index macro pair for each register.

## Control Flow

The file has no runtime control flow. It contributes compile-time constants selected by preprocessor inclusion. Runtime register-read and register-write ordering is controlled by AMDGPU code that includes this header.

## Dependencies

The header has no direct includes. It depends on naming consistency with:

- `mp_10_0_sh_mask.h` for field extraction and update masks.
- `mp_10_0_default.h` for reset/default values.

It also depends on the surrounding AMDGPU register access convention that treats `mm...` symbols and `_BASE_IDX` values as inputs to generated register access helpers or macros.

## Integration Points

These offsets are integration points between AMDGPU driver code and MP 10.0 hardware/firmware mailboxes. The `C2PMSG` ranges represent command-to-processor message registers for MP0 and MP1 SMN blocks. The `IH_*` registers integrate with interrupt handling or software-triggered interrupt paths. `FPS_CNT` gives MP1-specific counter access.

The MP0 and MP1 offset ranges are separated by `0x0200`, which helps callers address the corresponding MP instance while using similar register names.

## Risks

- Off-by-one mistakes in the generated C2PMSG ranges would redirect mailbox traffic to the wrong register while still compiling cleanly.
- All `_BASE_IDX` values are `0`; if a consumer expects a nonzero base index for a different address aperture, the code may silently address the wrong space.
- MP1 has `FPS_CNT` while MP0 does not. Code that mechanically mirrors MP0 and MP1 register lists must account for this asymmetry.
- This MP 10.0 map does not include MP1 `EXT_SCRATCH*`, `ACTIVE_FCN_ID`, `PUB_CTRL`, or PMI registers that appear in later MP 11 headers.

## Test/Build Signals

The primary build signal is successful compilation of consumers using the `mmMP*_SMN_*` and `_BASE_IDX` macros. Runtime validation would come from hardware bring-up tests, SMU mailbox command success, interrupt delivery/acknowledgement, and register dumps confirming that message registers map to the expected contiguous addresses.
