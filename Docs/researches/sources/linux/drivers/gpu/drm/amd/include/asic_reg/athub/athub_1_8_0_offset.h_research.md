# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/athub/athub_1_8_0_offset.h

## Purpose

`athub_1_8_0_offset.h` is a generated AMDGPU register offset header for the ATHUB 1.8.0 hardware block. It maps symbolic register names to relative register offsets and associates each register with a base-index selector.

The file does not define bit fields. It supplies the address half of the MMIO register contract, while a matching shift/mask header supplies the field layout for values read from or written to these offsets.

## Important APIs/Data Structures

The exported interface is a set of preprocessor constants:

- Header guard `_athub_1_8_0_OFFSET_HEADER`.
- `regREGISTER` macros, holding the register offset within an ATHUB address block.
- `regREGISTER_BASE_IDX` macros, selecting which base-address table entry applies to the offset.

The file declares 372 register-related macros: one offset macro and one base-index macro for each listed register.

The address blocks are:

- `aid_athub_atsdec`, base address `0x3080`, using base index `0`.
- `aid_athub_xpbdec`, base address `0x46000`, using base index `1`.
- `aid_athub_rpbdec`, base address `0x46200`, using base index `1`.

Important register groups include:

- ATS decoder controls, status, perf counters, fault status, PCIe ATS/PASID/PRI controls, VF ATS controls, virtualization state, VMID/PASID mapping, ATHUB miscellaneous control, memory power, and interrupt credit.
- XPB routing source apertures, XDMA source apertures, destination maps, CLG configuration, P2P BAR setup, peer system BARs, clock gating, interface status, sticky status, and unit-id mapping registers.
- RPB pass-through, block level, tag, arbitration, BIF control, performance counters, ATS controls, and SDP port control.

## Control Flow

There is no executable control flow. Compilation and use follow a fixed pattern:

1. A C source or register bundle includes this offset header.
2. The preprocessor defines symbolic offsets and base indices once through the guard.
3. Register access macros or functions combine a `reg...` offset and `reg..._BASE_IDX` value with the device's MMIO base table to compute the actual register address.
4. Higher-level driver logic reads or writes the computed address and uses a matching shift/mask header to encode or decode fields.

The register order mirrors the hardware address map. Within the ATS decoder block, offsets start at `0x0000` for `regATC_ATS_CNTL` and extend through `regATHUB_IH_CREDIT` at `0x0057`. The XPB decoder block starts at `regXPB_RTR_SRC_APRTR0` and runs through CLG unit-id mappings. The RPB decoder block starts at `regRPB_PASSPW_CONF` and ends at `regRPB_SDPPORT_CNTL`.

## Dependencies

This header has no include dependencies and requires only preprocessor support. Its effective dependencies are external:

- AMDGPU register access code must know how to interpret `_BASE_IDX`.
- Device initialization must provide the correct base address table for ATHUB 1.8.0.
- Matching ATHUB 1.8.0 shift/mask definitions must be used for field-level operations.
- ASIC selection code must include this file only for hardware that implements the ATHUB 1.8.0 address map.

The comments document base addresses, but the macros themselves expose relative offsets and base indices rather than full physical MMIO addresses.

## Integration Points

The header integrates with AMDGPU paths that need symbolic access to ATHUB 1.8.0 registers:

- ATS/ATC setup and status polling through `regATC_ATS_*`.
- Fault logging and fault address inspection through `regATC_ATS_FAULT_*`.
- PCIe ATS, PASID, page request interface, and VF ATS enablement through `regATHUB_PCIE_*`.
- VMID/PASID mapping setup through `regATC_VMID*_PASID_MAPPING` and update/status registers.
- ATHUB clocking, memory light-sleep, interrupt credit, and miscellaneous control through `regATHUB_*`.
- XPB route, P2P, peer BAR, CLG, clock, and sticky status programming through `regXPB_*`.
- RPB arbitration, counter, ATS, and SDP port programming through `regRPB_*`.

Because base index `0` is used for the ATS decoder and base index `1` is used for XPB/RPB decoder registers, consumers must preserve the offset/base-index pair rather than treating every offset as belonging to a single contiguous base.

## Risks

- A wrong offset or base index causes register access to target the wrong hardware location while still compiling cleanly.
- Version mixing is a major risk. ATHUB 1.8.0 offsets should be paired with matching 1.8.0 field layouts and selected only for ASICs with this map.
- The numeric offsets are dense but not fully contiguous. Code that derives register addresses by arithmetic over neighboring macros must account for gaps such as omitted offsets in the ATS and XPB ranges.
- Repeated families such as VF controls, VMID mappings, routing apertures, P2P BARs, peer system BARs, and perf counters are easy to mis-index if driver code assumes the wrong count.
- The comments list base addresses, but generated access helpers usually use `_BASE_IDX`; bypassing those helpers and adding comment base addresses manually could duplicate or omit base translation.
- This file has address information only. It does not describe read/write side effects, sticky bits, reset semantics, or field masks.

## Test/Build Signals

Validation signals include:

- AMDGPU builds for ATHUB 1.8.0 ASIC support compile without undefined `reg...` or `reg..._BASE_IDX` macros.
- Register access traces show ATS decoder registers using base index `0` and XPB/RPB registers using base index `1`.
- Hardware initialization reaches ATHUB setup without MMIO faults or hangs during ATC/ATS, VMID/PASID, XPB, or RPB programming.
- Fault handling and diagnostic paths can read `regATC_ATS_FAULT_STATUS_*` and decode plausible values using the matching field masks.
- Perf-counter paths can program the ATC/RPB counter configuration offsets and read low/high result registers.
- Static generated-header checks can compare offset monotonicity and expected repeated-register counts for VF, VMID, XPB aperture, P2P BAR, peer BAR, CLG, and RPB counter groups.
