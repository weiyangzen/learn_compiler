# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_9f1a382a2bef_0001: lines 1-4659
- chunk_aa4848a81d58_0002: lines 4660-8789
- chunk_a4b022adf2fd_0003: lines 8790-12895
- chunk_b551375cc688_0004: lines 12896-16998
- chunk_a93e7e92f7f5_0005: lines 16999-21120
- chunk_269b5efe398d_0006: lines 21121-25051
- chunk_918455e39fb3_0007: lines 25052-28995
- chunk_7fc2fcff60b5_0008: lines 28996-32982
- chunk_8df740a011f4_0009: lines 32983-33080

## Synthesized Findings

### chunk_9f1a382a2bef_0001 lines 1-4659

# Chunk Research: chunk_9f1a382a2bef_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 1-4659

## Scope

This chunk is the opening section of the generated-style BIF 5.1 register field header. It defines preprocessor constants for register bit masks and shifts only; there are no C functions, structs, enums, inline helpers, or executable branches. Its public API is the macro namespace consumed by AMD GPU driver code that reads, writes, masks, and shifts BIF/PCIe hardware registers.

The chunk begins with the MIT-style AMD copyright/license block and include guard `BIF_5_1_SH_MASK_H`, then exports thousands of `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants. Each field is represented as a raw hexadecimal mask plus the bit position used to normalize or place the field value.

## APIs and Register Surface

Primary exported API pattern:

- `X__Y_MASK`: bit mask for field `Y` in register `X`.
- `X__Y__SHIFT`: right/left shift count for field `Y`.
- `_IND` suffixed register names mirror many base BIF definitions for indirect register access.

Major register families visible in this chunk:

- Basic MMIO and indirect-access windows: `MM_INDEX`, `MM_INDEX_HI`, `MM_DATA`, `BIF_MM_INDACCESS_CNTL`, plus `_IND` variants and `NB_GBIF_INDEX`/`NB_GBIF_DATA`.
- BIF bus/configuration controls: `BUS_CNTL`, `CONFIG_CNTL`, `CONFIG_MEMSIZE`, aperture sizing, `MM_CFGREGS_CNTL`, scratch registers, and reset enable/control registers.
- Debug and observability: `HW_DEBUG`, `BIF_DEBUG_CNTL`, `BIF_DEBUG_MUX`, `BIF_DEBUG_OUT`, `PCIE_HW_DEBUG`, `PCIEP_HW_DEBUG`, last-TLP capture, PRBS counters/status, performance counter controls, and lane/state history registers.
- Coherency and flush controls: HDP register/memory flush controls, GPU HDP flush request/done bits, garlic flush controls, address ranges, per-engine flush request/done bits, and remap registers.
- Doorbell/XDMA/peer/BUSNUM/DEVFUNC register groups: global doorbell apertures, XDMA bounds, peer frame-buffer offsets, bus number lists, dev/function ID lists, and routing/check controls.
- BACO and power/reset infrastructure: `BACO_CNTL`, `BACO_CNTL_MISC`, analog isolation, memory type, VDDGFX stall/compare ranges, refclk timers, clock powerdown timers, RFE soft reset/powerdown status, and BIF memory shutdown controls.
- PCI configuration space and capabilities: vendor/device IDs, command/status, revision/class/header/BIST, BARs, ROM BAR, capability pointers, PMI, PCIe capability, MSI, vendor-specific capability, VC resources, serial number, AER, BAR sizing, power budget, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, and LTR capability fields.
- PCIe core/port/link internals: `PCIE_CNTL`, config/debug/interrupt/status, RX/TX controls, attribute overrides, CI controls, LC state/status, WPR reset control, PHY/port status, OBFF, LTR, performance counters, strap registers, PRBS test registers, TX/RX credits, error controls, link-control, training, width, speed, CDR, lane disable/corruption, equalization coefficient controls, and link-state trace registers.

Known direct consumers visible outside this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/iceland_ih.c`, which includes this file, and ASIC/power-management code that uses these masks to read link speed or manipulate bus control fields. Examples found in the tree include `cik.c` and `si_dpm.c` using `BUS_CNTL__BIOS_ROM_DIS_MASK` and `PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A caller includes this header, often alongside a register-offset header such as the matching BIF register definition file.
2. Driver code reads a 32-bit register with an ASIC-specific accessor.
3. Code applies the exported mask and shift to extract a field, or clears/sets bits by combining a mask with shifted data.
4. A write accessor commits the updated register value to the GPU.

Because the macros are raw constants, sequencing requirements are outside this file. For example, link-speed changes, reset pulses, flush request/done polling, BACO transitions, and PCIe capability programming depend on callers using the right register offsets, ordered writes, waits, and hardware state checks.

## State and Side Effects

This header stores no software state. It describes mutable hardware state in the BIF and PCIe blocks. Fields in this chunk represent:

- Enable/disable state: ROM access, VGA access, MM indirect access, framebuffer read/write, doorbell monitoring, bus mastering, MSI, ACS/ATS/PASID/PRI/TPH/LTR features, link training, link speed changes, power-management features, and reset paths.
- Status and latched error state: PCI status errors, AER corrected/uncorrected status, link status, link bandwidth changes, PRBS lock/error counters, RFE timeout status, powerdown status, and flush completion bits.
- Address/range state: MM index offsets, BARs, peer ranges, doorbell apertures, garlic flush start/end ranges, coherency remap addresses, MSI addresses, multicast base addresses, and VDDGFX register compare windows.
- Timing/threshold state: interrupt delay counters, hang protection, refclk stop timers, PLL powerdown timers, reset pulse width, credit thresholds, replay/ACK timers, link training timers, equalization timers, and RFE clock/setup/timeout timers.

Side effects arise only when callers write hardware registers using these masks. Several fields are likely write-one-to-clear, initiate-action, or latch-clear style controls by naming convention, such as `DOORBELL_INTERRUPT_CLEAR`, `WPTR_OVERFLOW_CLEAR`, `LC_INITIATE_LINK_SPEED_CHANGE`, `LC_CLR_FAILED_SPD_CHANGE_CNT`, `BIF_RESET_EN*`, and reset/soft-reset trigger fields.

## Dependencies

Compile-time dependencies are minimal:

- Standard C preprocessor support for `#ifndef`, `#define`, and numeric constants.
- Matching register-offset/name headers are required by callers; this file provides field masks/shifts but not register addresses.
- Callers must know whether a register is accessed through normal MMIO, PCIe-port accessors, indirect MMIO, or NB GBIF index/data windows.
- Hardware semantics come from the BIF 5.1 ASIC register specification. This file does not document access permissions, reset defaults, write-one-to-clear behavior, polling requirements, or safe sequencing.

Runtime dependencies are entirely external: AMDGPU register access helpers, ASIC families using BIF 5.1, PCIe configuration rules, and platform firmware/SMU interactions for BACO, clocking, reset, and power management.

## Risks

- Mask/shift mismatch is high impact. These constants directly control hardware bitfields; a bad value can read the wrong status bit or write unrelated control bits.
- There are repeated field names ending in `_MASK_MASK`, such as `BF_ANA_ISO_CNTL__BF_ANA_ISO_DIS_MASK_MASK` and AER mask-register fields. This is intentional from the generator's field naming, but it is easy for humans or scripts to treat as a duplicate suffix error.
- Base and `_IND` namespaces are similar but not always identical. For example, the indirect garlic flush section omits the visible `GARLIC_FLUSH_ADDR_START_*` and `GARLIC_FLUSH_ADDR_END_*` groups present in the base namespace in this chunk. Consumers must not assume perfect one-to-one mirroring.
- `NB_GBIF_INDEX` and `NB_GBIF_DATA` appear twice in this line range, first around the transition from `_IND` BIF register definitions to PCIe index/data definitions and again near the later BIF clock/reset section. Repeated identical macro definitions compile if the replacement text is unchanged, but they are fragile for generators and diff review.
- Link-control and reset fields are especially sensitive: `PCIE_LC_SPEED_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_TRAINING_CNTL`, `BIF_RESET_EN`, `BIF_RESET_CNTL_IND`, and RFE soft-reset/powerdown fields can affect link availability or device reset behavior if used incorrectly.
- Several fields expose test/debug/error-injection behavior, including PRBS controls, `PCIE_ERR_CNTL` generated CRC/ECRC errors, debug muxes, and forced equalization coefficients. These should remain isolated from normal runtime paths.
- The file contains no type safety, field width checks, or helper macros for value construction. Callers can shift oversized values into adjacent fields unless they mask values explicitly.

## Unresolved Cross-Chunk References

- The line range ends in the middle of the base `BIF_RESET_EN` register. Lines after 4659 are needed for the remaining base reset fields, likely including FLR/reset-delay fields that mirror the completed `BIF_RESET_EN_IND` block earlier in this chunk.
- Later chunks are expected to continue BIF reset/control, PIF timer, BACO miscellaneous, memory power-gating, PCIe indirect or additional mirrored register families, and the closing include guard.
- Register offsets are not in this chunk. The matching offset header, likely in the same `bif` ASIC register directory, is needed to map these mask/shift macros to actual MMIO addresses.
- Semantics for action bits, status-clear bits, reserved bits, and safe write ordering are not encoded here. They must be inferred from call sites, hardware manuals, or sibling ASIC generation headers.
- Whole-file merge should reconcile duplicate `NB_GBIF_INDEX`/`NB_GBIF_DATA` definitions and confirm whether repeated blocks are generator artifacts or intentional exposure in multiple address spaces.



### chunk_aa4848a81d58_0002 lines 4660-8789

# Chunk Research: chunk_aa4848a81d58_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 4660-8789

## Scope

This chunk is a middle slice of an AMDGPU BIF 5.1 register field mask/shift header. It contains preprocessor constants only: 4,130 `#define` lines covering 2,065 field masks and 2,065 matching field shifts across 426 visible register names. There are no functions, declarations with storage, structs, enums, or executable statements in this line range.

The requested range starts inside the `BIF_RESET_EN` field list and ends inside the `D2F3_PCIE_ERR_CNTL`/`D2F3_PCIE_RX_CNTL` transition, so it is not a self-contained register block. It mainly defines field access metadata for BIF reset/control registers and repeated PCIe port/function register groups for `D2F1`, `D2F2`, and the beginning of `D2F3`.

## APIs And Exports

- The public surface is the macro namespace exported by including this header. Each field is represented by a pair:
  - `<REGISTER>__<FIELD>_MASK`
  - `<REGISTER>__<FIELD>__SHIFT`
- The macros are intended for register bitfield extraction, insertion, and read-modify-write helpers elsewhere in the AMDGPU driver. The chunk itself does not provide helper functions.
- General BIF/control register fields visible at the top include `BIF_RESET_EN`, `BIF_PIF_TXCLK_SWITCH_TIMER`, `BIF_BACO_MSIC`, `BIF_RESET_CNTL`, `BIF_RFE_CNTL_MISC`, `BIF_MEM_PG_CNTL`, plus indirect PCIe access registers `C_PCIE_P_INDEX` and `C_PCIE_P_DATA`.
- The bulk of the chunk exports PCIe bridge/port masks for:
  - Full `D2F1` register field coverage visible from port index/data through PCIe multicast overlay BAR fields.
  - Full `D2F2` register field coverage over the same broad groups as `D2F1`.
  - Partial `D2F3` coverage from port index/data through the start of receive/error-control fields at the chunk end.

## Register Groups Covered

- BIF reset and clock-control fields: reset enables/delays, PIF reset strap validity, FLR enable bits for functions 0-2, PLL acknowledgement/switch timers, BACO-related mux/reset selection, reset strap/link-training status, RFE access-mode fields, and BIF memory shutdown/timer fields.
- PCIe indexed access registers: `*_PCIE_PORT_INDEX`, `*_PCIE_PORT_DATA`, reserved/scratch/debug registers, and generic hardware debug bit fields.
- PCIe transaction-layer and flow-control fields: TX control, requester ID, outstanding non-posted request limits, transmit sequence/replay/ACK latency, advertised and initialized posted/non-posted/completion credits, credit error/status bits, FCU thresholds, and lane-status fields.
- PCIe error and RX policy fields: error reporting disable, generated LCRC/ECRC error injection, AER header log timeout/status, slave-buffer halt/reset status, RX ignore controls for IO/BE/message/CRC/config/completion/EP/length/payload/TC/UR/AT/PASID/prefix errors, TPH disable, and FLR timeout disable.
- Link-control and training fields: `PCIE_LC_CNTL*`, bandwidth-change controls, training controls, link-width controls, FTS controls, speed controls, CDR test controls, lane disable/corruption fields, coefficient forcing, best equalization settings, previous/current LC state history, and strap fields.
- PCI configuration-space fields: vendor/device/class/header/BIST, command/status bits, bridge bus/range/window fields, IRQ/bridge control, capability pointers, PM capability/status, PCIe capability/device/link/slot/root registers, MSI and subsystem ID capability fields, MSI mapping, vendor-specific capability fields, virtual-channel resources, serial number, AER uncorrectable/correctable status/mask/severity, header logs, root error reporting, secondary PCIe capability fields, lane equalization controls for lanes 0-15, ACS controls, and multicast capability/address/filter registers.

## Control Flow

There is no runtime control flow in this chunk. Compile-time behavior is limited to macro substitution by the C preprocessor.

Runtime control flow in consumers is inferred from the macro shapes:

- Driver code includes this header together with matching register offset headers and uses the `*_MASK`/`*__SHIFT` pairs when reading or writing MMIO/PCI configuration registers.
- Typical consumers compute field values by masking then shifting right, or by shifting a value left and applying the mask before register writes.
- Repeated `D2F1`, `D2F2`, and `D2F3` namespaces imply code may select a function-specific register block and use otherwise identical field names for each function.

No branch, loop, function call, locking, interrupt handling, or error path is implemented directly in the requested lines.

## State And Data Effects

- The chunk defines no mutable state and performs no I/O.
- It affects compiled code only through constants in expressions. Incorrect constants would change bit extraction or bit programming in downstream AMDGPU BIF/PCIe code.
- Field semantics indicate downstream state may include reset behavior, BACO/ACPI muxing, link training, PCIe power management, error reporting, MSI routing, virtual-channel negotiation, lane equalization, ACS, and multicast configuration.
- Because masks and shifts are separate macros, downstream correctness depends on each pair describing the same bit range. In this chunk the pair count is balanced: 2,065 masks and 2,065 shifts.

## Dependencies

- This file depends on consumers including it in a C/C++ preprocessor context; it has no local includes in this range.
- The names must align with register offset/address definitions from sibling AMDGPU ASIC register headers, likely the corresponding `bif_5_1_d.h` or related BIF 5.1 register definition files.
- Consumers commonly depend on AMDGPU register helper macros such as field get/set or `REG_SET_FIELD`-style APIs, but those helpers are outside this chunk.
- The numeric values are hardware contract data for AMD BIF 5.1. Their source of truth is likely generated from ASIC register specifications rather than maintained by handwritten logic.

## Risks And Invariants

- Boundary risk: line 4660 starts after earlier `BIF_RESET_EN` fields, and line 8789 stops before the `D2F3_PCIE_RX_CNTL` field list completes. Any merge or review must combine adjacent chunks for complete register groups.
- Positional or spelling changes are risky because external driver code may reference exact macro names. Renaming a field macro is an API break for all include users.
- Mask/shift consistency is the primary invariant. A mask with the wrong shift, or a shift that does not match its mask, silently corrupts hardware register programming.
- Repeated blocks for `D2F1` and `D2F2` are structurally near-identical. Copy/paste or generation drift between function namespaces would be difficult to detect from compilation alone if the names still exist.
- Reserved fields are still exported for several PCIe capability/status registers. Consumers should not treat reserved masks as safe-to-write bits unless the hardware programming guide explicitly allows it.
- Several fields control resets, FLR, link retraining, link width/speed changes, error injection, AER reporting, ACS, MSI, and multicast behavior. Misuse by consumers could cause device resets, link instability, lost interrupts, or incorrect PCIe error handling.
- Since this is a generated hardware header, manual edits should be avoided unless regenerated and validated against the authoritative register database.

## Unresolved Cross-Chunk References

- The beginning of `BIF_RESET_EN` is in the previous chunk; this range only contains the later fields from `BIF_COR_RESET_EN` onward.
- The remainder of the `D2F3` block, starting with `D2F3_PCIE_RX_CNTL` fields after `RX_IGNORE_BE_ERR`, continues in the next chunk.
- Any include guards, file-level comments, generation metadata, and earlier global register families are outside this range.
- Matching register address/offset macros are outside this file range and must be consulted to map these field definitions to actual MMIO or PCI configuration addresses.
- Actual AMDGPU call sites that read/write these fields are outside this header; this chunk alone cannot identify which fields are actively used by the driver.
- Validation tests or generated-header provenance are not visible in the requested lines.


### chunk_a4b022adf2fd_0003 lines 8790-12895

# Chunk Research: chunk_a4b022adf2fd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 8790-12895

## Scope

This chunk is a generated-style AMD BIF 5.1 register bitfield header segment. It contains 4,106 preprocessor `#define`s and no executable C code, declarations, types, or functions. The definitions are mask/shift constants for PCIe/BIF register fields, primarily for device/function blocks `D2F3`, `D2F4`, and the beginning of `D2F5`.

The range starts inside `D2F3_PCIE_ERR_CNTL` and ends inside `D2F5_PCIE_LC_CNTL3`, so both boundaries split mask/shift register families across adjacent chunks.

## APIs

- The public API is the macro naming convention `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Consumers combine these constants with MMIO/PCIe config register values to isolate, test, or compose bitfield values.
- `D2F3_*` macros in this chunk cover the tail of error control, RX control/credits, physical and transaction error injection, link-control/training/equalization registers, strap/HPGI registers, bridge configuration-space fields, PM/PCIe/MSI/vendor/VC capabilities, AER logging, secondary PCIe capability, lane equalization controls for lanes 0-15, ACS, and multicast capability fields.
- `D2F4_*` macros cover a full repeated function block from `PCIE_PORT_INDEX` and low-level `PCIEP_*` registers through TX/RX flow control, link training, PCI config-space capability fields, AER, lane equalization, ACS, and multicast capability registers.
- `D2F5_*` macros begin the next repeated function block, covering `PCIE_PORT_INDEX`, `PCIE_PORT_DATA`, `PCIEP_RESERVED`, `PCIEP_SCRATCH`, hardware debug bits, port control, TX control/request/credit fields, flow-control credits, error/RX control, error injection, and link-control fields through the first mask of `PCIE_LC_CNTL3`.
- The fields are all integral constants suitable for C preprocessor use. There is no local type safety or accessor API in this file; register-read/write helpers elsewhere must apply the constants correctly.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header makes the constants available to translation units, and subsequent control flow is entirely in consumers that read or write AMD GPU BIF/PCIe registers.

The structure is mechanically ordered by register block and field order. Most fields are emitted as adjacent mask/shift pairs. Repeated function blocks use identical or near-identical field layouts under different prefixes, for example `D2F3_PCIE_RX_CNTL`, `D2F4_PCIE_RX_CNTL`, and `D2F5_PCIE_RX_CNTL`.

The chunk's source-level sequencing is still important for maintainability: line 10527 transitions from `D2F3` to `D2F4`, line 12465 transitions from `D2F4` to `D2F5`, and line 12895 stops before the corresponding `D2F5_PCIE_LC_CNTL3__LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED__SHIFT`.

## State

- The chunk describes hardware state, not software state. The encoded fields cover PCIe transaction/RX/TX controls, link training state, link width and speed state, equalization coefficients and presets, PCI config-space status/control bits, AER status/mask/severity bits, MSI/MSI-map fields, virtual-channel resource state, ACS controls, and multicast controls.
- Error and diagnostic fields include `PCIE_ERR_CNTL`, RX ignore controls, physical/transaction error injection masks, AER uncorrectable/correctable status/mask/severity registers, root error status/command fields, lane error status, and header/TLP prefix log registers.
- Link state fields include ASPM/L0s/L1/L2/L3 behavior, receiver detect, speed-change attempts/status, current data rate, negotiated width, lane reversal, equalization request/response values, and per-lane preset/hint fields.
- Resource and identity fields include vendor/device IDs, command/status bits, bridge memory and I/O base/limit fields, bus numbering, interrupt line/pin, PM capability/status fields, PCIe capability/device/link/slot/root fields, VC0/VC1 resources, and multicast address/block/overlay fields.
- Repeated function prefixes (`D2F3`, `D2F4`, `D2F5`) imply per-function register instances; the chunk does not define storage or register addresses for those instances.

## Dependencies

- Consumers need the companion address header for this ASIC block, `bif_5_1_d.h`, to map names such as `ixD2F4_PCIE_LC_SPEED_CNTL` or `ixD2F5_PCIE_LC_CNTL3` to register offsets. This chunk only provides bitfield masks and shifts.
- The file-level include guard and license are outside this line range; successful use depends on the surrounding header remaining syntactically intact.
- Downstream code depends on common AMDGPU register-access idioms that apply masks and shifts consistently, typically through generated register names and helper macros outside this chunk.
- The constants assume 32-bit register fields. Multi-bit masks such as credit counters, timeout selectors, bus numbers, BAR fragments, and equalization coefficients require callers to shift and mask values before writing.
- The same semantic field names recur across `D2F3`, `D2F4`, and `D2F5`; code generation or manual edits must preserve prefix-specific duplication so consumers select the intended PCIe function.

## Risks And Invariants

- Boundary risk: line 8790 is a `__SHIFT` definition whose matching `D2F3_PCIE_ERR_CNTL__CI_NP_SLV_BUF_RD_HALT_STATUS_MASK` is immediately before this chunk. Line 12895 is a mask whose matching `__SHIFT` is immediately after this chunk. Per-field analysis must merge adjacent chunks for complete pair validation.
- Mask/shift pairs must remain numerically consistent. A wrong shift for a correct mask, or vice versa, would silently corrupt register programming.
- Repeated blocks are easy to desynchronize. If a `D2F4` field is updated but the corresponding `D2F3`/`D2F5` field is not, consumers may see function-specific behavior that looks like a hardware issue.
- Some fields are control bits that can affect PCIe link training, power state transitions, error reporting, or error injection. Accidental writes using these masks can force retraining, suppress errors, inject protocol errors, or alter ASPM behavior.
- Several status and log fields share names with write-control fields. Callers must know register access semantics from hardware documentation; this header does not distinguish read-only, write-one-to-clear, sticky, strap, or destructive-control fields.
- The header is generated/register-documentation style. Manual formatting or renaming changes can break code that relies on exact macro names from AMD register tables.

## Unresolved Cross-Chunk References

- The start of `D2F3_PCIE_ERR_CNTL` is before line 8790, including the matching mask for the first visible shift and earlier fields such as ECRC/LCRC generation and AER header-log timeout.
- The remainder of `D2F5_PCIE_LC_CNTL3` and later `D2F5` register families begin after line 12895.
- The complete file-level context, including the include guard and later `#endif`, is outside this chunk.
- Register offset definitions are not in this file chunk and must be resolved through `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`.
- Actual AMDGPU call sites that include this header and decide when to read or write these fields are outside the requested line range, so this chunk alone cannot determine runtime ordering, locking, or hardware-generation gating.


### chunk_b551375cc688_0004 lines 12896-16998

# Chunk Research: chunk_b551375cc688_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 12896-16998

## Scope and Role

This chunk is a middle slice of the AMD BIF 5.1 register shift/mask header. The visible range contains only C preprocessor constants for register bitfields: 4,103 `#define` entries, with no functions, structs, enums, conditionals, include directives, or executable control flow.

The macros follow the generated AMD register-header convention:

- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask in the 32-bit register value.
- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for that field.

The chunk spans three PCIe function/register-prefix groups:

- `D2F5`, lines 12896-14402: tail of device/function 2:5 bitfields, beginning mid-register in `D2F5_PCIE_LC_CNTL3`.
- `D3F1`, lines 14403-16340: a complete visible block for device/function 3:1, from `D3F1_PCIE_PORT_INDEX` through `D3F1_PCIE_MC_OVERLAY_BAR1`.
- `D3F2`, lines 16341-16998: start of device/function 3:2 bitfields, ending after the first two `D3F2_PCIE_LC_SPEED_CNTL` definitions.

There are 2,051 visible `_MASK` macros and 2,052 visible `__SHIFT` macros. The extra shift is caused by the line-range boundary: `D2F5_PCIE_LC_CNTL3__LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED_MASK` is on line 12895, just before this chunk, while its shift is line 12896.

## Visible API Surface

This chunk exports compile-time bitfield names for BIF 5.1 PCIe/link and PCI configuration registers. The constants are intended to be paired with register index/address macros from the sibling `bif_5_1_d.h` header, such as `ixD2F5_PCIE_LC_CNTL3`, `ixD3F1_PCIE_LC_CNTL`, and `ixD3F2_PCIE_LC_SPEED_CNTL`.

Major visible groups include:

- PCIe link-control fields: `PCIE_LC_CNTL`, `PCIE_LC_CNTL2`, `PCIE_LC_CNTL3`, `PCIE_LC_CNTL4`, `PCIE_LC_CNTL5`, `PCIE_LC_CNTL6`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_CDR_CNTL`, `PCIE_LC_LANE_CNTL`, equalization coefficient registers, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- PCIe port, transaction, flow-control, receive, error-injection, and debug fields: `PCIEP_PORT_CNTL`, `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_FC_*`, `PCIE_ERR_CNTL`, `PCIEP_ERROR_INJECT_PHYSICAL`, and `PCIEP_ERROR_INJECT_TRANSACTION`.
- PCI/PCIe configuration-space fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, bus and memory base/limit registers, interrupt/power-management capabilities, PCIe capability registers, link/device/slot/root capability and control registers, MSI and SSID fields, vendor-specific fields, virtual-channel fields, device serial number fields, advanced error reporting fields, ACS fields, and multicast capability fields.
- Per-lane equalization fields for `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`.

The `D3F1` portion appears structurally complete for this function within the range. The `D2F5` portion begins after earlier `PCIE_LC_CNTL3` fields, and the `D3F2` portion stops immediately after `LC_GEN2_EN_STRAP` in `PCIE_LC_SPEED_CNTL`, so those two prefixes require adjacent chunks for full register coverage.

## Control Flow

There is no runtime control flow in this chunk. It contributes preprocessor symbols that consumers can use during compilation to build, mask, shift, read, or update register field values.

The effective control flow lives in AMDGPU driver code outside this header. Typical use is a read-modify-write sequence: read a register through MMIO or indexed-register helpers, clear or extract a field using `<REGISTER>__<FIELD>_MASK`, shift by `<REGISTER>__<FIELD>__SHIFT`, then write the updated register value back. In this tree, `bif_5_1_sh_mask.h` is included by BIF 5.1 interrupt-handler sources such as `iceland_ih.c`, `tonga_ih.c`, and `cz_ih.c`; direct references to the exact macros in this chunk are not visible outside generated headers in a simple source search.

## State and Data Model

The chunk models hardware register state, not software-owned mutable state. Every macro is a numeric constant describing a field position in a 32-bit BIF/PCIe register.

The PCIe link-control fields represent state and controls for link power management, link reset and training, link width and speed negotiation, equalization, receiver/PHY commands, low-power states, retry/failure status, lane disable/corruption bits, and link-state machine diagnostics. Examples include masks for ASPM/L1 behavior, speed-change initiation and failure, advertised/current data rates, dynamic lane power state, N-FTS counts, receiver detection, EQ presets, and LC state registers.

The PCI/PCIe capability fields represent standard configuration-space state: command/status bits, bridge windows, MSI information, device/link/slot/root capabilities and control, advanced error reporting status/mask/severity, lane error/equalization reporting, ACS, virtual channels, and multicast registers. These are plain field constants; access ordering, side effects, clear-on-write behavior, and read-only versus writeable semantics are defined by hardware and consumer code, not by this header.

## Dependencies

- The file is protected by `BIF_5_1_SH_MASK_H` and is a standalone generated-style mask/shift header.
- Register address/index pairing depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`; this chunk does not define `mm*` or `ix*` register addresses.
- Consumers depend on AMDGPU register access helpers and field helper macros, such as `RREG32`/`WREG32`-style accessors and `REG_SET_FIELD`/`REG_GET_FIELD`-style bitfield operations, defined elsewhere in the driver tree.
- Correct hardware interpretation depends on the BIF 5.1 ASIC register specification. This header gives numeric masks and shifts only; it does not encode permissions, reset values, side effects, or sequencing constraints.
- Several visible prefixes mirror each other across PCIe functions (`D2F5`, `D3F1`, `D3F2`). Whole-function reasoning depends on adjacent chunks that contain the rest of each repeated register set.

## Risks and Invariants

- Manual edits are high risk. A wrong mask, wrong shift, or swapped field name would still compile but could silently read or write the wrong PCIe hardware bit.
- Mask/shift pairs are an invariant. Consumers generally expect both `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to exist. This chunk starts with a shift whose mask is outside the range and ends inside a register whose remaining fields continue after the range.
- Similar repeated prefixes make copy/paste mistakes easy. For example, `D3F1_*` and `D3F2_*` fields often have identical masks and shifts but apply to different PCIe function register indices.
- The macros are untyped integer constants. The compiler cannot prevent using a mask for the wrong register, combining a `D2F5` field with a `D3F1` address, or treating a status bit as a writeable control bit.
- Some fields likely have hardware side effects or special write semantics, especially error status, speed-change, reset, hot-plug, link-training, and error-injection fields. This chunk cannot express those semantics.
- The range includes standard PCIe capability and error-reporting fields where reserved bits and write-one-to-clear behavior are common. Callers must preserve reserved bits and follow register-specific access rules from the hardware specification.

## Unresolved Cross-Chunk References

- Lines before 12896 contain the beginning of `D2F5_PCIE_LC_CNTL3`, including `LC_AUTO_SPEED_CHANGE_ATTEMPTS_ALLOWED_MASK` on line 12895 and earlier `D2F5` link-control fields.
- Lines after 16998 contain the rest of `D3F2_PCIE_LC_SPEED_CNTL`, starting with `LC_GEN3_EN_STRAP_MASK` on line 16999, plus later `D3F2` register families.
- Full `D2F5`, `D3F1`, and `D3F2` register address mappings must be merged from `bif_5_1_d.h`; this chunk provides field layout only.
- Actual runtime use of these fields is outside the chunk in AMDGPU BIF/interrupt and register-access code. This report cannot establish which visible fields are exercised on each supported ASIC without those call sites.


### chunk_a93e7e92f7f5_0005 lines 16999-21120

# Chunk Research: chunk_a93e7e92f7f5_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 16999-21120

## Scope

This chunk is a generated-style C preprocessor bitfield header segment for AMD BIF 5.1 PCIe/BIF registers. It contains 4,122 `#define` entries over 413 register macro families, split across:

- `D3F2_*`: tail of function 2 definitions, from `D3F2_PCIE_LC_SPEED_CNTL` through multicast capability/overlay BAR definitions.
- `D3F3_*`: complete function 3 coverage in this range, from indirect PCIe port index/data through PCIe link-control, PCI configuration, PCIe capabilities, AER, equalization, ACS, and multicast definitions.
- `D3F4_*`: beginning of function 4 coverage, from indirect PCIe port index/data through the start of conventional PCI configuration status fields.

The chunk starts mid-register-family: immediately before line 16999, `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` are being defined. It ends mid-function-family: line 21120 is `D3F4_STATUS__PARITY_ERROR_DETECTED__SHIFT`, followed by additional `D3F4_*` PCI configuration macros outside this chunk.

## APIs And Data Surface

The public API is entirely preprocessor constants. Each register field is represented by one or both of:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

Consumers use these constants to extract or compose bitfields from 32-bit register values, typically by masking and shifting. The header does not define functions, structs, enums, storage, or inline helpers.

Main register groups visible here:

- PCIe port-indirect access: `PCIE_PORT_INDEX`, `PCIE_PORT_DATA`.
- PCIeP local registers: reserved/scratch/debug, port control, strap controls, BCH ECC, HPGI/hot-plug general interrupt fields.
- PCIe transmit path: TX control, requester ID, vendor data, outstanding non-posted request limits, sequence/replay timers, ACK latency, advertised/initial credits, credit status, FCU thresholds.
- PCIe receive path: RX control and error-ignore policy bits, expected sequence number, vendor status, PASID-related RX controls, allocated credits.
- Physical and transaction error injection: `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`.
- Link controller state/configuration: `PCIE_LC_CNTL` through `PCIE_LC_CNTL6`, bandwidth change control, training control, link width control, N_FTS control, speed control, CDR control, lane disable/corruption, forced equalization coefficients, best equalization settings, forced EQ request coefficients, and LC state history registers.
- Conventional PCI configuration fields: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, bus numbering, IO/memory/prefetchable windows, bridge controls, interrupt line/pin, power management capability.
- PCIe capability fields: device/link/slot/root capabilities, controls, and statuses, including Gen3 equalization status and PCIe capability 2 controls.
- MSI, SSID, and MSI map capabilities.
- Extended PCIe capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, lane equalization controls, ACS, and multicast.

The `D3F2`, `D3F3`, and `D3F4` prefixes encode device/function-like register blocks. Many families are structurally identical between function instances, with only the prefix changing.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro lookup by other driver code.

Usage flow expected by consumers:

1. Select a register address from a companion offset/header file or indirect-index register family.
2. Read or prepare a 32-bit register value through AMDGPU/DRM MMIO or PCI config access helpers.
3. Apply `*_MASK` and `*__SHIFT` constants from this file to isolate, clear, or insert fields.
4. Write the value back where the hardware register is mutable.

This makes correctness dependent on exact symbolic names and bit positions matching the hardware register specification and matching companion address/register headers.

## State

The header itself carries no mutable software state. It describes hardware-visible state fields, including:

- Link state and history: `PCIE_LC_STATE0` through `PCIE_LC_STATE5` record current and previous LC states.
- Link speed/width state: current data rate, negotiated/current speed, negotiated width, link training, DL active, bandwidth-management/autonomous-bandwidth statuses.
- Equalization state: per-lane preset and hint fields for lanes 0-15, phase success flags, equalization complete/request bits, forced coefficient and best-FOM fields.
- Error state: PCI status errors, AER uncorrectable/correctable status/mask/severity, root error status/source IDs, header and TLP prefix logs, credit status and buffer halt status.
- Power/hot-plug state: PMI/PME status/control, HPGI status, slot status, presence detect, power fault, MRL/interlock status.
- ACS and multicast state: source validation, translation blocking, P2P redirect/egress controls, multicast group/address/receive/block/overlay fields.

Several fields are status or sticky-error indicators. Using their masks in write paths may require hardware-specific write-1-to-clear or reserved-bit handling defined outside this chunk.

## Dependencies

Direct dependencies are implicit rather than textual:

- Register address definitions must come from companion AMD ASIC register headers for BIF 5.1. This file only defines bit masks and shifts.
- Consumers depend on kernel/driver register access helpers outside this header to perform MMIO, indirect PCIe port access, or PCI config reads/writes.
- The naming convention must stay aligned with surrounding generated AMD headers and macros that likely compose field operations from `*_MASK` and `*__SHIFT`.
- The D3F2/D3F3/D3F4 repetition implies generated source data shared across multiple function instances. Cross-checking must compare against adjacent chunks for complete function blocks.

No standard library, kernel C API, or local function dependency is introduced in this chunk because it is pure macro data.

## Risks And Edge Cases

- Boundary truncation: the chunk begins after earlier `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` fields, so any per-register summary for D3F2 link-control must include prior lines. The chunk also ends before the full `D3F4` PCI config and PCIe capability definitions complete.
- Generated duplication risk: `D3F2`, `D3F3`, and `D3F4` blocks appear intentionally duplicated with prefix changes. A single bad generated mask/shift in one function instance can create subtle per-function behavior differences.
- Reserved fields are exposed as masks in places such as `DEVICE_STATUS2`, `LINK_CAP2`, slot capability/control/status 2, lane equalization control, and link control 3. Consumers must preserve reserved bits according to the hardware programming model.
- Error and status fields may be read-only, sticky, or write-1-to-clear. The macro names alone do not encode access semantics, so write code must rely on register documentation or existing driver patterns.
- Multi-bit field widths vary widely, from single-bit enables/status flags to full 32-bit payload/log registers. Incorrect shift/mask pairing can silently corrupt adjacent fields.
- PCIe capability fields follow standardized layouts, but these macros are vendor-prefixed function instances. Mixing `D3F2_*`, `D3F3_*`, and `D3F4_*` symbols against the wrong register address would produce valid C but wrong hardware behavior.
- Some names are terse or historically generated, for example `yTSx`, `FOM`, `FS_OTHER_END`, `LF_OTHER_END`, and `BCH_ECC`. Their exact semantics are not recoverable from this chunk alone.

## Unresolved Cross-Chunk References

- Lines before 16999 are needed to complete the `D3F2_PCIE_LC_LINK_WIDTH_CNTL` and `D3F2_PCIE_LC_N_FTS_CNTL` context that immediately precedes this chunk.
- Lines after 21120 are needed to complete the `D3F4` conventional PCI config, PCIe capability, AER, equalization, ACS, multicast, and likely subsequent function definitions.
- Companion address headers are needed to map these mask/shift families to concrete register offsets and access paths.
- Driver call sites are needed to determine which fields are read-only, writable, write-1-to-clear, strap-only, or safe for runtime modification.
- Hardware register-generation source, if present, is needed to validate whether duplicated D3F2/D3F3/D3F4 field sets are intentionally identical.


### chunk_269b5efe398d_0006 lines 21121-25051

# Chunk Research: chunk_269b5efe398d_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 21121-25051

## Scope

This chunk is a generated AMD BIF 5.1 register field mask/shift header slice. It contains only preprocessor constants, all in the `#define <REGISTER>__<FIELD>_MASK <hex>` and `#define <REGISTER>__<FIELD>__SHIFT <hex>` style. There are no C declarations, functions, structs, enums, variables, conditionals, or executable statements in the requested range.

The slice starts in the middle of the `D3F4_STATUS` field group and ends in the middle of the `PSX81_WRP_BIF_STRAP_MISC_PORT_D` field group. Within the requested lines there are 3931 `#define` lines: 1966 mask constants and 1965 shift constants. The mask/shift count is intentionally uneven for this chunk because line 25051 contains `PSX81_WRP_BIF_STRAP_MISC_PORT_D__STRAP_BIF_MC_ECRC_REGEN_SUPP_MASK`; the matching `__SHIFT` is on line 25052, outside this chunk.

## APIs And Data Surface

The public surface is macro-only and becomes visible to any C file including `bif/bif_5_1_sh_mask.h`. In this tree, the header is included by AMDGPU interrupt-handler code for BIF 5.1 era ASICs, including `iceland_ih.c`, `tonga_ih.c`, and `cz_ih.c`. This chunk's constants are also paired with the companion register-address header `bif_5_1_d.h`, where matching `ix...` register offsets are defined.

Major macro families visible in the chunk:

- `D3F4_*`: PCI/PCIe configuration-space and extended-capability field definitions for device/function 4. Covered groups include status/header fields, bridge windows, power management capability, PCIe device/link/slot/root capabilities and controls, MSI/MSI map, subsystem ID, vendor-specific capability, virtual channel, serial number, AER uncorrectable/correctable status/mask/severity, root error reporting, lane equalization, ACS, and multicast capability fields.
- `D3F5_*`: A larger device/function 5 block. It includes PCIe port indirect index/data macros, internal PCIEP debug/control/TX/RX/credit/error-injection/link-controller fields, then a full PCI/PCIe config-space set similar to `D3F4_*`: vendor/device/command/status, bridge windows, PM, PCIe caps, MSI, SSID, VC, AER, lane equalization, ACS, and multicast fields.
- `C_PCIE_INDEX` and `C_PCIE_DATA`: two generic PCIe indirect-access field definitions.
- `PSX80_WRP_*`: PCIe wrapper/strap/DTM/delay-line field definitions for wrapper instance 80. This includes BIF strap feature controls, per-port A-E link speed/ASPM/misc/training/sideband fields, lane counters, eFuse fields, wrapper scratch/misc controls, PIF/adapt controls, biostimer, deterministic timing module controls, dentist gate timing, and delay-line command/status fields.
- `PSX81_WRP_*`: analogous wrapper/strap definitions for wrapper instance 81. This chunk covers the common/core strap fields and per-port A-C plus most of port D, stopping before the port D misc group is complete.

These macros are not type-checked APIs. Callers are expected to combine `_MASK` and `__SHIFT` constants with AMD register read/modify/write helpers or manual bit operations.

## Control Flow

There is no direct control flow in this chunk. The operational flow is indirect:

1. A driver source includes `bif_5_1_d.h` for register offsets and `bif_5_1_sh_mask.h` for field masks/shifts.
2. Register access code selects an `ix...` register offset, reads or prepares a 32-bit register value, then uses the corresponding field mask and shift macro to extract, clear, or insert a field.
3. For control fields, the modified value is written back to hardware; for status fields, masked values are interpreted as PCIe capability, error, link-training, wrapper, or strap state.

The repeated `_MASK`/`__SHIFT` pairs encode the hardware bit layout. Any actual branch, polling loop, interrupt flow, or error-recovery policy is in consumers outside this header.

## State

The chunk represents immutable compile-time hardware metadata:

- No runtime memory is allocated and no mutable software state is introduced.
- The macros describe hardware register state, not software-owned state.
- Field groups cover both read-only/status bits and writable controls. Examples include PCIe error status/mask/severity bits, link speed/change controls, lane equalization presets, MSI fields, ACS controls, and wrapper strap fields.
- Correctness depends on exact numeric masks and shifts matching the BIF 5.1 register specification and the `ix...` offsets in `bif_5_1_d.h`.

## Dependencies

Visible and inferred dependencies:

- Header guard and file context from earlier lines: `BIF_5_1_SH_MASK_H`.
- Companion address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`, such as `ixD3F4_DEVICE_CNTL2`, `ixD3F5_PCIE_LC_SPEED_CNTL`, `ixPSX80_WRP_DTM_CNTL`, and `ixPSX81_WRP_BIF_STRAP_FEATURE_EN_1`.
- AMDGPU register helper conventions that consume `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` names for bitfield extraction and updates.
- PCI/PCIe architectural concepts: config-space command/status, bridge windows, PM capability, MSI, PCIe device/link/slot/root caps, AER, ACS, VC, multicast, lane equalization, link training, and link-speed negotiation.
- Hardware-specific BIF/PCIEP/PSX wrapper blocks. The names imply generated register docs for BIF 5.1 rather than hand-written driver logic.

## Risks

- Boundary incompleteness: this chunk starts after the first `D3F4_STATUS` fields and ends before the matching shift for the final `PSX81_WRP_BIF_STRAP_MISC_PORT_D` mask. A merged report must not treat this chunk alone as a complete register group.
- Macro typo risk is high. A one-digit error in a mask or shift silently changes hardware register programming or status interpretation.
- Naming regularity matters. Many consumers rely on token-pasting or local conventions around `REG__FIELD_MASK` and `REG__FIELD__SHIFT`; changing underscores or suffixes can break builds even if the numeric value is unchanged.
- Cross-header alignment is critical. A field macro used with the wrong `ix...` register offset from `bif_5_1_d.h` would target unrelated hardware bits.
- Several groups are security/stability sensitive, especially PCIe AER masks/status/severity, ACS controls, MSI/MSI map fields, link training/speed controls, error injection, and strap fields. Incorrect writes could affect interrupt delivery, PCIe topology isolation, link stability, or error reporting.
- Generated-header review is sparse by nature. The safest validation is comparison against the upstream generated header or AMD register database, plus compile coverage of consumers.

## Unresolved Cross-Chunk References

- Lines 21111-21120 before this chunk define earlier `D3F4_STATUS` fields: interrupt status, capability list, PCI 66 MHz, fast back-to-back capability, and master data parity error.
- Lines before 21121 also include the preceding `D3F4_COMMAND` group, so the final report should connect this slice with the complete D3F4 PCI config block.
- Line 25052 after this chunk defines the missing `PSX81_WRP_BIF_STRAP_MISC_PORT_D__STRAP_BIF_MC_ECRC_REGEN_SUPP__SHIFT` constant.
- Lines after 25052 continue the PSX81 port D training/sideband fields and port E wrapper/strap fields, so PSX81 is incomplete in this chunk.
- Register offsets are outside this file slice in `bif_5_1_d.h`; meaningful hardware access requires joining those offsets with the field masks and shifts documented here.


### chunk_918455e39fb3_0007 lines 25052-28995

# Chunk Research: chunk_918455e39fb3_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 25052-28995

## Scope And Shape

This chunk is a generated-style C preprocessor register-field map for AMD BIF/PCIe ASIC registers. It contains 3,944 `#define` directives and no functions, structs, enums, storage definitions, include guards, or executable control flow. The exported surface is entirely macro constants named as:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

The line window begins in the middle of `PSX81_WRP` wrapper strap/link-training definitions and ends mid-register at `PSX80_PHY0_TX_DFX_LANE1__felb_en_MASK`, so both ends depend on adjacent chunks for complete register groups.

## API Surface

The API visible in this chunk is a large set of bit masks and shifts consumed by AMDGPU register access helpers elsewhere in the driver. Typical consumers combine these constants with register address macros from related `*_d.h` headers and field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or manual mask/shift operations.

Major exported macro families in this line range:

- `PSX81_WRP_*` lines 25052-25348: wrapper-level PCIe/BIF strap, port, lane-count, efuse, scratch, DTM, delayline, IMPCTL, register-adapter, and BIOS timer fields.
- `RFE_*` lines 25349-25414: RFE warm reset, soft reset, IMP reset, client/master reset triggers, power-down commands/status, master command status timers, timeout status, and IMP arbiter status/control.
- `PSX80_BIF_*` lines 25415-26546: BIF PCIe, link-manager, CPM, PRBS, performance counter, strap, and software reset fields for the PSX80 instance.
- `PSX81_BIF_*` lines 26547-27678: a parallel BIF field set for PSX81, largely mirroring the PSX80 BIF fields with the instance prefix changed.
- `PSX80_PHY0_COM_*` lines 27679-27858: PHY common fuse, DFX, lane power-management, equalization/adaptation, CDR, deemphasis, test-debug, and electrical-idle fields.
- `PSX80_PHY0_RX_*` lines 27859-28938: RX command/control, DLL, receive control, test, electrical-idle, adaptation, FOM calculation, adaptation bypass, debug bypass, and adaptation debug fields, with broadcast plus per-lane variants.
- `PSX80_PHY0_TX_*` lines 28939-28995: start of TX command-bus power-gating and DFX test/observation fields, ending before the `PSX80_PHY0_TX_DFX_LANE1` register is complete.

There are also full-width register field macros, for example scratch, efuse, PRBS counter, last-TLP, and performance count registers use `0xffffffff` masks with zero shifts.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time textual substitution of masks and shifts.

The implied hardware configuration/control flows are visible through register grouping:

- Strap and link-training fields describe boot/configuration values for PCIe link speed, hot plug, ASPM, function capabilities, atomic operations, SR-IOV, ARI, PASID/ATS/page-request, ECRC, and miscellaneous PCIe capability advertisement.
- Reset fields separate command/status from enable/control masks, suggesting software sequences that assert reset bits, poll status bits, and coordinate register/config/mux/hold-training transfer modes.
- Performance counter fields provide event selection, port selection, global count enable/reset/shadow write, and 32-bit counter reads across clocks such as `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, and `TXCLK2`.
- PHY RX/TX debug fields expose broadcast writes plus per-lane overrides for power, receive control, adaptation, bypass, PRBS/test, electrical idle, FOM requests/responses, and DFX observation/loopback.

## State Represented

The macros describe bit-level hardware state, not C state. Important state groups include:

- PCIe link and configuration state: previous link-controller states, operating/detected link widths, inactive/turn-on lane masks, RX/TX TLP capture registers, NAK counters, buffer/decode/deskw/skew status, and physical-layer error status.
- Power and clock state: BIF link-manager power control, CPM state/timers, powerdown command/status, memory light-sleep/shutdown/deep-sleep enables, clock-gating timers, and PHY lane power-management.
- Reset state: RFE warm/soft reset controls, BIF software reset command/control/status bits, atomic reset/reconfigure bits, and per-subblock reset masks.
- Test/debug state: PRBS enable/status/error counters, debug port/lane selection, DTM deterministic timing, delayline controller command/status, PHY adaptation debug buses, RX FOM, electrical idle diagnostics, and TX/RX DFX controls.
- One-time/static configuration state: efuse fields, strap fields, I2C debug address/data expansion, PCIe capability straps, and function-0 capability enables.

## Dependencies

This chunk depends on the rest of `bif_5_1_sh_mask.h` for complete macro families. It begins after earlier `PSX81_WRP_BIF_STRAP_MISC_PORT_D` fields have already started and ends before `PSX80_PHY0_TX_DFX_LANE1` is finished.

External dependencies are implicit:

- Register address definitions for these masks are expected in sibling AMD ASIC register headers, commonly matching the same BIF 5.1 block and naming the same registers without field suffixes.
- AMDGPU code must know whether it is targeting `PSX80`, `PSX81`, wrapper (`WRP`), RFE, BIF, or PHY0 register spaces before applying a mask.
- Accessor macros/functions elsewhere must perform read-modify-write safely for non-full-width fields, since this header only supplies masks and shifts.
- Hardware documentation or generated register metadata is the authority for field meanings, reset values, access permissions, and side effects; this header only captures bit positions.

## Risks And Edge Cases

- Because this is a generated mask header, manual edits are high risk: a single incorrect hex mask or shift silently changes hardware programming.
- Many PSX80 and PSX81 BIF register groups are mirrored. Copy/paste or generator drift between the two instance prefixes would be hard to detect by type checking because all values are plain macros.
- Several field names include repeated words such as `MASK_MASK`, for example PRBS error mask fields. These are probably generator-preserved names rather than C macro mistakes, but consumers must use the exact identifiers.
- Broadcast and per-lane PHY registers share the same field layouts. A caller using a broadcast macro with a lane register address, or vice versa, would compile but may target unintended hardware.
- Full-width `0xffffffff` fields must be treated as whole-register values; combining them in read-modify-write helpers designed for narrow fields can overwrite unrelated status or control bits.
- Status and debug fields may be read-only, sticky, write-one-to-clear, or side-effectful in hardware, but access semantics are not encoded in this file.
- The chunk boundary at line 28995 cuts through the `PSX80_PHY0_TX_DFX_LANE1` field set, leaving its `__SHIFT` for `felb_en` and later TX DFX lane fields unresolved here.

## Unresolved Cross-Chunk References

- Lines before 25052 are needed to complete the `PSX81_WRP_BIF_STRAP_MISC_PORT_D` and preceding wrapper port/register groups.
- Lines after 28995 are needed to complete `PSX80_PHY0_TX_DFX_LANE1` and likely remaining TX DFX lane groups for lanes 2-7 or additional TX PHY register families.
- The merged per-file report should reconcile PSX80/PSX81 mirrored register groups across this chunk and adjacent chunks to determine whether the duplication is complete and intentionally symmetric.
- The source-tree-aligned report should connect these mask macros to sibling address headers and AMDGPU call sites that actually program BIF/PCIe/PHY registers.


### chunk_7fc2fcff60b5_0008 lines 28996-32982

# Chunk Research: chunk_7fc2fcff60b5_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`
Line range: 28996-32982

## Scope

This chunk is a generated-style AMDGPU BIF 5.1 register field mask/shift header segment. It contains only C preprocessor `#define` constants, not functions, structs, declarations, or executable code. The constants describe bit masks and shift positions for fields in `PSX80` and `PSX81` PHY/PIF registers.

The chunk starts inside the `PSX80_PHY0_TX_DFX_LANE1` field list and ends inside the `PSX81_PIF0_LANE6_OVRD2` field list. Most complete groups in between follow a repeated broadcast-plus-lane pattern for lanes 0-7, or a repeated `PSX80`/`PSX81` instance pattern.

## APIs And Data Defined

The exported API surface is macro names of the form:

- `<register>__<field>_MASK`
- `<register>__<field>__SHIFT`

These macros are intended for register read/modify/write code that extracts or inserts a field by applying the mask and shift against a 32-bit MMIO register value. No typed wrapper or inline accessor is defined in this chunk.

Major macro groups visible in this range include:

- `PSX80_PHY0_TX_*`: TX DFX, de-emphasis, test margin/de-emphasis, margin/de-emphasis status, TX control, and TX command-bus globals for broadcast and lanes 0-7. The chunk begins with the tail of `TX_DFX_LANE1` and then contains lanes 2-7 plus subsequent complete TX groups.
- `PSX80_PHY0_HTPLL_ROPLL_*` and `PSX80_PHY0_LCPLL_LCPLL_*`: PLL power-down, control, frequency mode, update, debug, fuse/process, VCO, lock, calibration, ADC, and measurement fields.
- `PSX81_PHY0_COM_COMMON_*`: common PHY fuse, electrical-idle, DFX, nominal margin/de-emphasis, de-emphasis selection, lane power management, adaptation controls, adaptation bypass/debug, lane control, TX/RX test debug, and CDR phase/frequency controls.
- `PSX81_PHY0_RX_*`: RX command-bus, global RX command-bus, RX control, DLL control, RX test registers, electrical-idle debug, adaptation control, FOM calculation, adaptation config bypass enable, debug bypass enable, and adaptation debug fields. These are mostly repeated for broadcast plus lanes 0-7.
- `PSX81_PHY0_TX_*`: TX command-bus control, DFX, de-emphasis, margin/de-emphasis test/status, TX control, and TX command-bus global fields, also repeated for broadcast plus lanes 0-7.
- `PSX81_PHY0_HTPLL_ROPLL_*` and `PSX81_PHY0_LCPLL_LCPLL_*`: matching PLL-related field definitions for the `PSX81` instance.
- `PSX80_PIF0_*` and `PSX81_PIF0_*`: PIF scratch, hardware debug bits, strap fields, global control, TX/RX power and status timing controls, global overrides, BIF command status, command-bus control/global overrides, and per-lane override/override-value fields. `PSX80_PIF0_LANE0` through `LANE7` are complete; `PSX81_PIF0_LANE0` through `LANE5` are complete; `PSX81_PIF0_LANE6_OVRD` is complete and `PSX81_PIF0_LANE6_OVRD2` is partial at the chunk end.

## Control Flow

There is no direct control flow in this line range. The preprocessor makes these constants available to C code that includes this header.

The implied runtime flow is in consuming register-access code outside this chunk:

- Read a BIF/PHY/PIF register address from a companion register-definition header.
- Use a `*_MASK` macro to isolate a field or clear its bit range.
- Use the matching `*__SHIFT` macro to align field values for extraction or insertion.
- Write the updated MMIO value back when configuring PHY/PIF hardware, PLL behavior, command-bus settings, lane overrides, or debug/test modes.

Broadcast register groups imply one control path for all lanes, while `LANE0`-`LANE7` groups allow per-lane control. The header itself does not choose between those paths.

## State And Data Effects

The chunk defines compile-time constants only and has no memory, lock, allocation, or error-reporting state of its own.

The represented hardware state includes:

- TX data-path/test state: observation select/enable, PRBS, loopback-style DFX enable, Gen3 de-emphasis coefficients, margin/de-emphasis selections, margin allocation status, and RX-detect response bits.
- RX data-path/adaptation state: RX power-gating controls, CDR and DLL settings, electrical-idle debug, FOM calculation windows, adaptation bypass/debug values, and per-lane adaptation controls.
- PLL state: power-down overrides, VCO range, loop filter/current settings, fast lock, lock detect, frequency mode, update triggers, calibration status/fail bits, fuse process fields, and measurement/debug outputs.
- PIF state: straps, PLL/power-management votes, TX/RX power-state behavior, PHY status timing, electrical-idle cycling, high-impedance timing, link-speed acknowledgements, RX-detect overrides, ganged-lane overrides, command-bus scheduling, command-bus lane disable bits, per-lane TX/RX power and coefficient override enables/values, and BIF TX/RX PHY/core readiness/status bits.

Any actual state mutation happens only when other driver code uses these constants to program the corresponding registers.

## Dependencies

- These macros depend on the surrounding `bif_5_1_sh_mask.h` namespace and include guard; the chunk is not a standalone compilable header fragment because it starts and ends mid-register-group.
- Consumers need companion register address/offset definitions for the same `PSX80_*` and `PSX81_*` registers, likely from adjacent AMDGPU ASIC register headers in the same BIF 5.1 include directory.
- Consumers typically also depend on AMDGPU register helper macros/functions that combine masks and shifts for MMIO reads/writes. Those helper APIs are not visible in this chunk.
- Correctness depends on pairing each `*_MASK` with its matching `*__SHIFT`; the chunk does not provide type checking or validation that a value fits inside a field.
- The repeated lane definitions assume the hardware register layout is lane-isomorphic for lanes 0-7 and mirrored between selected `PSX80` and `PSX81` PIF groups.

## Risks And Invariants

- Boundary risk: line 28996 omits the earlier `PSX80_PHY0_TX_DFX_LANE1` `obs_en`, `obs_sel`, and `felb_en` mask definitions that precede the chunk. Line 32982 omits the remainder of `PSX81_PIF0_LANE6_OVRD2` fields after `FREQDIV_6`.
- Mask/shift pairs are positional hardware contracts. A wrong literal, mismatched shift, or accidental rename can silently program the wrong register bits.
- Many field names are repeated across broadcast and lane-specific registers. Mechanical edits can easily mix `BROADCAST`, `LANE<n>`, `PSX80`, and `PSX81` names while leaving plausible-looking values.
- Several masks occupy high bits, including full 32-bit status/ready masks and fields ending at bit 31. Consumers must use unsigned arithmetic wide enough for 32-bit MMIO values.
- Per-lane override registers split enable bits (`*_OVRD`) from override values (`*_OVRD2`). Setting a value field without the matching enable bit, or enabling a field with a stale value, can create hardware behavior that is hard to diagnose.
- Status-like fields such as `PllLocked`, `CalDone`, `CalFail`, `TXPHYSTATUS_*`, `RXPHYSTATUS_*`, and `BPHY_CORE_*_RDY_*` should be treated differently from control/override fields by consumers, but this header does not encode read-only/write-only semantics.
- Because this file appears generated from hardware register specifications, manual edits are high risk unless regenerated or checked against the original register database.

## Unresolved Cross-Chunk References

- The beginning of `PSX80_PHY0_TX_DFX_LANE1` is before this chunk, including earlier field masks/shifts for the same register group.
- The remainder of `PSX81_PIF0_LANE6_OVRD2`, and likely `PSX81_PIF0_LANE7` definitions, are after this chunk.
- The companion register address definitions for these mask/shift macros are outside this range.
- The driver code that reads/writes these registers is outside this range, so actual call sites, sequencing requirements, locking, and hardware access ordering cannot be verified from this chunk alone.
- The generated source or hardware register specification that establishes these bit assignments is not visible here.


### chunk_8df740a011f4_0009 lines 32983-33080

# Chunk Research: chunk_8df740a011f4_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 32983-33080

## Scope and Purpose

This chunk is the final slice of the generated AMD BIF 5.1 register bitfield mask header. It completes field definitions for `PSX81_PIF0_LANE6_OVRD2`, defines the full visible mask/shift set for `PSX81_PIF0_LANE7_OVRD` and `PSX81_PIF0_LANE7_OVRD2`, and closes the `BIF_5_1_SH_MASK_H` include guard.

There are no C functions, structs, enums, storage objects, or executable statements here. The exported surface is a set of preprocessor constants used by AMDGPU code to compose or decode register values for PCIe/BIF physical interface lane override registers.

## APIs and Constants

The chunk exposes macro pairs of the form `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.

Visible register-field groups:

- `PSX81_PIF0_LANE6_OVRD2`: continuation from the previous chunk, covering lane 6 override values from `LINKSPEED_6` through `COEFFICIENT_6`.
- `PSX81_PIF0_LANE7_OVRD`: per-field override enable bits for lane 7. These enable override control for `GANGMODE`, `FREQDIV`, `LINKSPEED`, `TWOSYMENABLE`, `TXPWR`, `TXPGENABLE`, `RXPWR`, `RXPGENABLE`, `ELECIDLEDETEN`, `ENABLEFOM`, `REQUESTFOM`, `RESPONSEMODE`, `REQUESTTRK`, `REQUESTTRN`, `COEFFICIENTID`, `COEFFICIENT`, and `CDREN`, plus `CDREN_OVRD_VAL_7`.
- `PSX81_PIF0_LANE7_OVRD2`: lane 7 override values for `GANGMODE_7`, `FREQDIV_7`, `LINKSPEED_7`, `TWOSYMENABLE_7`, `TXPWR_7`, `TXPGENABLE_7`, `RXPWR_7`, `RXPGENABLE_7`, `ELECIDLEDETEN_7`, `ENABLEFOM_7`, `REQUESTFOM_7`, `RESPONSEMODE_7`, `REQUESTTRK_7`, `REQUESTTRN_7`, `COEFFICIENTID_7`, and `COEFFICIENT_7`.

The paired register address macros are outside this file in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`, where `ixPSX81_PIF0_LANE6_OVRD2`, `ixPSX81_PIF0_LANE7_OVRD`, and `ixPSX81_PIF0_LANE7_OVRD2` are defined. Consumers need both the address header and this mask header to perform targeted register read/modify/write operations.

## Control Flow

There is no runtime control flow. The only control structure visible in the chunk is the final preprocessor guard terminator:

- `#endif /* BIF_5_1_SH_MASK_H */`

The effective runtime flow is in consumers that use these constants to build register values. A typical pattern is to clear a field with its `_MASK`, shift a new value by its `__SHIFT`, then write the result to the corresponding `ixPSX81_*` register address.

## State and Data Model

This chunk models hardware register layout as compile-time constants:

- `*_OVRD` masks are mostly one-bit enable flags packed into the low bits of a 32-bit register. For lane 7, bits 0 through 17 cover override enable/value control.
- `*_OVRD2` masks are multi-bit or single-bit lane override values packed into a 32-bit register. For lanes 6 and 7, the value layout is consistent: `GANGMODE` at bits 0-2, `FREQDIV` at bits 3-4, `LINKSPEED` at bits 5-6, one-bit controls at bits 7 and 18-23, power/PG fields at bits 8-17, `COEFFICIENTID` at bits 24-25, and `COEFFICIENT` at bits 26-31.
- The macros are pure integer constants; they do not enforce width checking or value range checking. Callers must mask or validate field values before shifting them into a register word.

No mutable driver state is declared or changed by this chunk. Hardware state is affected only when external AMDGPU code uses these masks and shifts for actual MMIO/register writes.

## Dependencies

Direct dependencies are minimal:

- C preprocessor support for `#define` and include guards.
- The surrounding header context, including the opening `#ifndef`/`#define`, earlier register-field definitions, and generated naming conventions.
- Register address definitions in `bif_5_1_d.h` for the corresponding `ixPSX81_PIF0_LANE*_OVRD*` registers.
- AMDGPU register access helpers outside this chunk, such as read/modify/write paths that combine address macros with field masks and shifts.

The chunk is part of a generated ASIC register description set. Its correctness depends on consistency with hardware register specifications and with adjacent lane definitions in earlier chunks.

## Risks and Edge Cases

- The range starts mid-register: `PSX81_PIF0_LANE6_OVRD2__GANGMODE_6` and `FREQDIV_6` are defined immediately before line 32983. A reader of only this chunk sees the tail of lane 6 but not the full field set.
- Field layouts are hardware ABI data. Any incorrect mask or shift can cause writes to alter the wrong lane override field, potentially affecting PCIe link training, power state behavior, electrical idle detection, FOM/training requests, or receiver/transmitter coefficients.
- The lane 7 `OVRD` register separates override enable bits from the actual values in `OVRD2`. Setting a value field without the matching enable bit, or enabling an override with a stale value, could produce confusing hardware behavior.
- The macros are untyped and do not prevent mixing lane 6 and lane 7 fields, or mixing `OVRD` enable fields with `OVRD2` value fields. Such mistakes compile normally.
- This chunk closes the entire header. Later additions to this generated file would need to be inserted before line 33080; content after the `#endif` would be outside the include guard.

## Unresolved Cross-Chunk References

- The opening include guard and all earlier BIF 5.1 field definitions are in earlier chunks.
- The beginning of `PSX81_PIF0_LANE6_OVRD2` is immediately before this chunk and is required for a complete lane 6 map.
- Definitions for lanes 0-6 `OVRD`/`OVRD2` groups are in earlier chunks and are needed to verify that lane 7 is layout-compatible with the rest of `PSX81_PIF0`.
- Register address macros are in `bif_5_1_d.h`, outside this chunk.
- Actual consumers that read or write these fields are outside this generated mask header, likely in AMDGPU BIF/PCIe initialization, tuning, or diagnostics code.

