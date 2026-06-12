# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_offset.h

## Purpose

This generated AMDGPU register header provides symbolic offsets for MP 9.0 management-processor registers. It defines address constants for MP0 and MP1 SMN blocks plus an MP1 public control register. It lets driver code use named macros such as `mmMP0_SMN_C2PMSG_32` and `mmMP1_SMN_IH_SW_INT` instead of raw register offsets.

The header is limited to offsets and base-index selectors. It does not define bit fields, access functions, or protocol behavior.

## Important APIs/Data Structures

- Include guard: `_mp_9_0_OFFSET_HEADER`.
- Offset macros use the older `mm...` naming style used by this generation.
- Every offset has a corresponding `_BASE_IDX` macro. In this file all listed `_BASE_IDX` values are `0`.
- `mp_SmuMp0_SmnDec` definitions:
  - `mmMP0_SMN_C2PMSG_32` through `mmMP0_SMN_C2PMSG_103`, offset range `0x0060` through `0x00a7`.
  - `mmMP0_SMN_ACTIVE_FCN_ID` at `0x00c0`.
  - MP0 interrupt helper registers: `mmMP0_SMN_IH_CREDIT`, `mmMP0_SMN_IH_SW_INT`, and `mmMP0_SMN_IH_SW_INT_CTRL`.
- `mp_SmuMp1_SmnDec` definitions:
  - Response registers `mmMP1_SMN_ACP2MP_RESP`, `mmMP1_SMN_DC2MP_RESP`, `mmMP1_SMN_UVD2MP_RESP`, `mmMP1_SMN_VCE2MP_RESP`, and `mmMP1_SMN_RLC2MP_RESP` at `0x0240` through `0x0244`.
  - `mmMP1_SMN_C2PMSG_32` through `mmMP1_SMN_C2PMSG_103`, offset range `0x0260` through `0x02a7`.
  - `mmMP1_SMN_ACTIVE_FCN_ID`, `mmMP1_SMN_IH_CREDIT`, `mmMP1_SMN_IH_SW_INT`, `mmMP1_SMN_IH_SW_INT_CTRL`, and `mmMP1_SMN_FPS_CNT`.
  - Scratch registers `mmMP1_SMN_EXT_SCRATCH0` through `mmMP1_SMN_EXT_SCRATCH8`, offset range `0x03c0` through `0x03c8`.
- `mp_SmuMp1Pub_CruDec` defines `mmMP1_SMN_PUB_CTRL` at `0x02c5`.

## Control Flow

There is no runtime control flow. The file provides compile-time constants for driver code. The practical access sequence is defined elsewhere: include this header, choose an `mm...` offset and base index, perform the register read/write, then use companion shift/mask definitions when field-level access is required.

The file is arranged by address block: MP0 SMN first, MP1 SMN second, and MP1 public CRU control last.

## Dependencies

This header has no direct includes. It depends on the AMDGPU register-access framework to interpret `mm...` offsets and `_BASE_IDX` values. The matching companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_sh_mask.h`, which defines fields for the registers declared here and for additional related public registers.

## Integration Points

MP 9.0 SMU and power-management code can use this header for host-to-management-processor mailbox communication. MP0 and MP1 each have their own `C2PMSG_32..103` ranges, so integration code must select the correct block for the target firmware agent. The `ACTIVE_FCN_ID` registers integrate with virtualization/function identification. `IH_*` registers integrate with interrupt delivery and acknowledgement. MP1 response and scratch registers support firmware response/status exchange.

`mmMP1_SMN_PUB_CTRL` is a public-control integration point for MP1 reset/control behavior, with its bit fields supplied by the shift/mask header.

## Risks

- MP0 and MP1 mailbox ranges are similar but live at different offsets. Copying an MP0 macro into an MP1 path, or the reverse, can direct messages to the wrong processor block.
- This generation starts the SMN `C2PMSG` ranges at index `32`; code expecting `C2PMSG_0` offset macros from newer generations will not compile or may choose a public-block alias from another header.
- All base indices are `0` here, unlike newer headers with multiple base apertures. Shared helper code must not assume base-index behavior is identical across MP generations.
- Offset definitions alone do not document mailbox ownership, sequencing, timeout behavior, or register side effects.

## Test/Build Signals

- Build signal: MP 9.0-specific code should compile with `mmMP0_*` and `mmMP1_*` offset symbols resolved.
- Pairing signal: each offset used by field-manipulating code should have its bit fields in `mp_9_0_sh_mask.h`.
- Runtime signal: firmware mailbox commands should receive expected MP1 response-register or scratch-register updates and avoid timeout paths.
- Interrupt signal: software interrupt writes and acknowledgements through `IH_SW_INT`/`IH_SW_INT_CTRL` should not leave pending interrupts stuck.
