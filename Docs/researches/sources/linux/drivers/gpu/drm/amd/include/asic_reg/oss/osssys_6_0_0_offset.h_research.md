# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_6_0_0_offset.h

## Purpose

This generated AMDGPU register header defines the OSSSYS 6.0.0 register offset map for the `osssys_osssysdec` address block. The file comment records base address `0x4280`. It gives low-level driver code symbolic `reg...` names for IH and SEM register locations without embedding behavior.

Each hardware register has a register offset macro and a companion `_BASE_IDX` macro. In this file all `_BASE_IDX` values are `0`, so consumers pass these names to AMDGPU register access helpers that know how to combine base-index metadata with ASIC register bases.

## Important APIs/Data Structures

There are no functions, structs, or runtime data structures. The exported API is the macro namespace:

- `regIH_VMID_0_LUT` through `regIH_VMID_15_LUT` and the `_MM` variants map VMID lookup-table registers from offsets `0x0000` through `0x001f`.
- `regIH_COOKIE_0` through `regIH_COOKIE_7` identify interrupt cookie metadata registers, followed by `regIH_REGISTER_LAST_PART0`.
- `regIH_RB_CNTL`, base, read/write pointer, writeback-address, doorbell, retry-CAM, and `RING1` variants define interrupt-handler ring-buffer register locations.
- `regIH_VERSION`, `regIH_CNTL`, `regIH_CNTL2`, `regIH_STATUS`, performance counters, DSM match registers, rate-limit registers, VF ring status registers, flood/storm status, clock/power controls, last-interrupt info, scratch, credit, MMHUB, retry interrupt CAM, and MSI storm registers cover the main IH control and diagnostic block.
- `regSEM_MAILBOX`, `regSEM_MAILBOX_CLEAR`, and `regSEM_REGISTER_LAST_PART2` expose a small SEM mailbox region in this OSSSYS 6.0.0 map.
- `regIH_CLIENT_CFG`, ring1 client configuration registers, client-configuration index/data, CID remap index/data, chicken/workaround control, interrupt-drop controls, interrupt-drop match values/masks, and `regIH_REGISTER_LAST_PART1` cover later IH configuration space.

The offset values are register indices used by AMDGPU MMIO helper conventions, not ordinary byte offsets for direct C pointer arithmetic.

## Control Flow

The header has no executable control flow. Compile-time flow is limited to the include guard `_osssys_6_0_0_OFFSET_HEADER`.

Hardware-control flow is implied by grouping but implemented by consumers. Typical IH setup would program VMID/PASID lookup state, ring-buffer base/control/writeback/doorbell registers, global IH controls, client mappings, and interrupt filtering before enabling interrupt delivery. Debug or recovery code would read status, flood, VF, credit, MMHUB, last-interrupt, retry-CAM, and violation-related registers. SEM users would address the mailbox registers through this map.

## Dependencies

This file has no `#include` dependencies and relies only on the C preprocessor. It depends on generated AMD ASIC register naming conventions:

- Register offsets use names of the form `reg<REGISTER>`.
- Every offset has a matching `reg<REGISTER>_BASE_IDX`.
- Field layouts are expected to come from a matching OSSSYS 6.0.0 shift/mask header, or from compatible generated field definitions in the same ASIC register family.

The MIT-style AMD license header does not affect compilation.

## Integration Points

- AMDGPU IH initialization and interrupt handling integrates through `regIH_RB_*`, `regIH_RB_*_RING1`, writeback address, doorbell read pointer, retry-CAM, global control, status, and version registers.
- Interrupt diagnostics and moderation integrate through DSM match, rate-limit, VF ring status, ring-buffer status, flood/storm, last-interrupt, credit, MMHUB, MSI storm, and client-credit registers.
- SR-IOV or virtualized GPU paths integrate through VF ring status registers, client configuration, ring1 client configuration, CID remapping, and interrupt-drop match/mask controls.
- SEM integration in this specific map is limited to mailbox and mailbox-clear offsets plus the SEM register-range marker.
- Power and low-level control paths integrate through `regIH_CLK_CTRL`, `regIH_MEM_POWER_CTRL`, `regIH_MEM_POWER_CTRL2`, and `regIH_CHICKEN`.

## Risks

- The file provides raw numeric register identifiers with no type safety. A macro from another register block or ASIC generation can be passed to the same helpers and still compile.
- This is an offset map only. It does not document field layouts, side effects, volatile semantics, write-one-to-clear behavior, reserved bits, or required polling/order constraints.
- Version mismatch is the main correctness risk. OSSSYS 6.0.0 offsets must be paired with OSSSYS 6.0.0-compatible field masks and hardware; similar names in 5.0.0 may not have the same register inventory or layout.
- The map includes `RING1` registers but not the full `RING2` set present in the OSSSYS 5.0.0 shift/mask header. Consumers must not infer a register exists in 6.0.0 just because a similarly named field exists in another generation.
- All `_BASE_IDX` values are `0`; if future generator changes add multiple base indices, assumptions in hand-written code that ignore `_BASE_IDX` would become fragile.
- Registers named as range markers, such as `regIH_REGISTER_LAST_PART*` and `regSEM_REGISTER_LAST_PART2`, should not be treated as ordinary functional controls without matching hardware documentation.

## Test/Build Signals

- Build coverage validates the include guard and macro spellings for registers referenced by compiled AMDGPU code.
- Static consistency checks can confirm that each `reg...` macro has a matching `_BASE_IDX` macro and that offsets remain ordered within expected register ranges.
- Cross-header validation should ensure OSSSYS 6.0.0 consumers use compatible shift/mask definitions and do not import OSSSYS 5.0.0-only ring or SEM fields.
- Runtime validation is hardware-facing: IH ring setup, interrupt delivery, writeback/doorbell behavior, retry-CAM paths, interrupt flood/drop/rate-limit handling, VF status reporting, client remapping, SEM mailbox access, and power/clock transitions on OSSSYS 6.0.0 hardware.
