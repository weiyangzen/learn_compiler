# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_fa1678db919f_0001: lines 1-2435
- chunk_e7255b8fc5d7_0002: lines 2436-4881
- chunk_7ecb7d432d4a_0003: lines 4882-7324
- chunk_c97412877715_0004: lines 7325-9749
- chunk_b4956faad0d0_0005: lines 9750-12184
- chunk_06e2f2eb170f_0006: lines 12185-14606
- chunk_3010d80994ab_0007: lines 14607-17041
- chunk_3f07fdda9266_0008: lines 17042-19465
- chunk_d30914670e97_0009: lines 19466-22077
- chunk_9ee92c26a5b2_0010: lines 22078-24535
- chunk_624487a87363_0011: lines 24536-26936
- chunk_9d3b7b037df6_0012: lines 26937-29380
- chunk_fd230343ca4d_0013: lines 29381-31815
- chunk_68476c1634c2_0014: lines 31816-34252
- chunk_d0316c4fedc4_0015: lines 34253-36678
- chunk_1fa9a1b6bea5_0016: lines 36679-39110
- chunk_df65da8ba316_0017: lines 39111-41540
- chunk_24a516f3dae1_0018: lines 41541-43918
- chunk_ae312c418dd7_0019: lines 43919-46501
- chunk_4e421c771e89_0020: lines 46502-48482

## Synthesized Findings

### chunk_fa1678db919f_0001 lines 1-2435

# Chunk Research: chunk_fa1678db919f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 1-2435

## Scope And Role

This chunk is the opening slice of the AMDGPU NBIO 7.4 register shift/mask header. It is declarative C preprocessor data only: it exports `#define` constants for hardware register bit positions and masks, with no functions, structs, variables, loops, or runtime statements.

The visible source starts with the MIT-style AMD copyright/license block and the include guard `_nbio_7_4_SH_MASK_HEADER`, then defines field metadata for two NBIO address blocks:

- `nbio_pcie0_pswuscfg0_cfgdecp`, mostly exposed through `PSWUSCFG0_*` and some unprefixed PCIe capability macros.
- The beginning of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, exposed through `BIF_CFG_DEV0_EPF0_0_*` macros.

The chunk ends inside the `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` register family, so the final register group is incomplete in this chunk.

## APIs And Exports

The exported API surface is a large set of preprocessor constants with a consistent naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the zero-based bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as an integer literal, generally suffixed with `L`.
- Comment lines such as `//PSWUSCFG0_COMMAND` and `// addressBlock: ...` group the constants by register and register block.

Major `PSWUSCFG0_*` macro families visible in this chunk include:

- Conventional PCI/PCIe config header fields: vendor/device IDs, command/status bits, revision/class fields, cache line, latency, header type, BIST, bridge bus numbering, I/O and memory window base/limit fields, interrupt line/pin, and bridge control.
- Power management capability fields: `PSWUSCFG0_PMI_CAP_LIST`, `PSWUSCFG0_PMI_CAP`, and `PSWUSCFG0_PMI_STATUS_CNTL`.
- PCI Express capability fields: `PSWUSCFG0_PCIE_CAP_LIST`, `PSWUSCFG0_PCIE_CAP`, device capability/control/status, link capability/control/status, and second-generation capability/control/status registers.
- MSI and subsystem capability fields: MSI message control/address/data, SSID capability, and MSI map capability/address fields.
- PCIe extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, LTR, ARI, L1 PM substate, Enhanced Speed Mode, Data Link Feature, 16 GT/s PHY, and lane margining capability groups.
- Lane-indexed repeated definitions for lanes 0 through 15:
  - `PSWUSCFG0_PCIE_LANE_<n>_EQUALIZATION_CNTL`
  - `PSWUSCFG0_LANE_<n>_EQUALIZATION_CNTL_16GT`
  - `PSWUSCFG0_LANE_<n>_MARGINING_LANE_CNTL`
  - `PSWUSCFG0_LANE_<n>_MARGINING_LANE_STATUS`

The `BIF_CFG_DEV0_EPF0_0_*` portion begins at line 2082 and mirrors many PCIe endpoint-function config-space concepts:

- IDs and basic config header fields: vendor/device ID, command/status, revision/class, BIST, BAR1 through BAR6, subsystem adapter ID, ROM BAR, capability pointer, interrupts, min grant, and max latency.
- Vendor and power-management capability fields.
- PCIe capability fields through device/link capability and control/status fields.
- `BIF_CFG_DEV0_EPF0_0_DEVICE_CAP2` is complete in this range.
- `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` starts at line 2432, but only the first three shift macros are included by the requested line range.

There are no callable C APIs. Consumers include this header to compose register reads/writes, field extraction, and field insertion expressions alongside the companion offset header.

## Control Flow

There is no runtime control flow. The only control structure in this chunk is the include guard:

- `#ifndef _nbio_7_4_SH_MASK_HEADER`
- `#define _nbio_7_4_SH_MASK_HEADER`

The closing `#endif` is outside this chunk. Within the visible lines, every macro after the guard is unconditional. Build-time selection occurs only by whether a translation unit includes this file and which symbols from it are referenced.

Field-use control flow exists in downstream code rather than here. Typical downstream patterns are expected to read a register address from `nbio_7_4_offset.h`, mask with a `*_MASK`, and shift by the matching `*_SHIFT`; this chunk supplies only the constants.

## State

This chunk declares no storage and maintains no mutable state.

The represented hardware state is external to the header:

- Command/control macros describe writable hardware state, such as memory access enable, bus mastering, interrupt disable, PME enable/status, link retraining, ACS controls, LTR enable, and lane margining controls.
- Status/capability macros describe read-only or status-oriented hardware state, such as PCIe errors, link width/speed, equalization completion, lane error bits, margining status, and capability-list metadata.
- Many masks span 16-bit or 32-bit registers; consumers must preserve unrelated bits when modifying fields.

## Dependencies

Direct dependencies visible from the file organization:

- The include guard prevents duplicate inclusion of this header in one translation unit.
- The mask constants are paired with register-address constants in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`, for example `cfgPSWUSCFG0_*` offsets corresponding to the `PSWUSCFG0_*` masks in this chunk.
- The macro names are consumed by AMDGPU NBIO/power-management code that includes `nbio_7_4_sh_mask.h`, including `amdgpu/nbio_v7_4.c` and several SMU/powerplay files.

Semantic dependencies:

- Correct usage depends on matching each `*_MASK` with its sibling `*_SHIFT` and with the correct register address from the offset header.
- The constants encode AMD NBIO 7.4 hardware layout; they depend on generated ASIC register metadata rather than local C logic.
- PCIe capability groups assume PCI/PCIe config-space semantics: capability IDs/versions/next pointers, standard command/status behavior, AER error masks/status/severity, ACS, ARI, LTR, L1 substates, and lane equalization/margining.

## Risks And Edge Cases

- The line range ends mid-register at `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2__ARI_FORWARDING_EN__SHIFT`. The matching remaining shift macros and all masks for this register are outside the requested chunk; any merged report must join the next chunk before evaluating that register family.
- Because this is a generated-style header, hand-editing individual masks or shifts is high risk. A one-bit error can silently corrupt MMIO/config-space field extraction or writes.
- Some macros describe write-sensitive hardware control bits, including link disable/retrain, FLR/initiate reset, ACS routing, PME status, ECRC controls, emergency power reduction, and lane margining. Downstream code must preserve unrelated bits and respect hardware sequencing.
- Several repeated lane families rely on uniform per-lane patterns. Copy/paste or generation errors would likely affect only one lane and can be hard to diagnose without lane-specific hardware tests.
- The suffix `L` leaves literal width dependent on the C ABI, but the masks are at most 32 bits in this chunk. Consumers should still use unsigned/register-width types to avoid sign-extension surprises around masks such as `0x80000000L` on ABIs where `long` is 32-bit signed.
- The file appears to contain later repeated address-block material for the same or similar `BIF_CFG_DEV0_EPF0_0_*` macro names outside this chunk. Whole-file analysis must check whether later definitions are identical redefinitions or generated block duplicates and whether the compiler tolerates them without diagnostics.
- The opening include guard is not closed within this chunk. The chunk alone is not a syntactically complete header.

## Unresolved Cross-Chunk References

- The rest of `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2` begins at line 2436 and must provide the remaining shifts and masks for atomic operations, IDO, LTR, emergency power reduction, ten-bit tags, OBFF, and TLP prefix blocking.
- The rest of the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block continues after this chunk with later endpoint PCIe capability, AER, and extended capability fields.
- The closing `#endif` for `_nbio_7_4_SH_MASK_HEADER` is outside this range.
- Later address blocks in the same file, including EPF1, VF blocks, RCC, GDC, RAS, and PCIe directory blocks, are outside this chunk and are required for whole-file coverage.
- Whole-file dependency mapping needs both later chunks of this mask header and `nbio_7_4_offset.h` to confirm every mask family has a corresponding address macro.


### chunk_e7255b8fc5d7_0002 lines 2436-4881

# Chunk Research: chunk_e7255b8fc5d7_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 2436-4881

## Scope

This chunk is a generated AMD NBIO 7.4 register field header segment. It contains preprocessor constants only: register-field `__SHIFT` values and corresponding `_MASK` values for PCI configuration-space style registers. There are no C functions, structs, enums, data objects, or executable control-flow statements in this range.

Within the requested lines there are about 2,094 `#define` lines, split across about 350 register-comment blocks. The dominant prefix is `BIF_CFG_DEV0_EPF0_0_` through line 4542, then the chunk switches to `BIF_CFG_DEV0_EPF1_0_` after the `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` marker at line 4543.

## API Surface

The exposed API is macro-based. Consumers include this header and combine:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`

These constants let driver code isolate or construct bitfields in NBIO/PCIe configuration registers. The chunk does not define register addresses; it only defines field positions and masks. Address macros for the same register names are expected from neighboring generated AMD ASIC register headers.

Important register families visible in this chunk:

- EPF0 PCIe capability continuation: `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot capability/status, MSI, MSI-X, vendor-specific, virtual-channel, AER, BAR resize, power budget, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH, data-link feature, 16GT PHY, lane equalization, lane margining, VF resize BAR, and GPU IOV vendor-specific registers.
- EPF1 PCI config start: vendor/device ID, command/status, class/header/BIST, BARs, adapter/ROM/capability pointer, interrupt/min-grant/max-latency, vendor capability, PM capability/control, PCIe capability, device/link capability/control/status, and the beginning of `DEVICE_CAP2`.

Representative field semantics include:

- Link management fields such as target/current speed, negotiated width, retrain/link disable, equalization phase success, link bandwidth notifications, and 8GT/16GT status.
- Interrupt and message fields for MSI/MSI-X and GPUIOV interrupts.
- Error-reporting fields for AER uncorrectable/correctable status, masks, severities, ECRC controls, and TLP/header logs.
- Virtualization fields for SR-IOV VF counts, VF BARs, page sizes, VF migration state, GPU IOV VF mailbox acknowledgments/valid bits, per-VF framebuffer allocation, scheduler DWORD windows, and P2P-over-XGMI enablement.
- Address/BAR sizing fields for normal BAR and VF resize BAR capability/control registers.

## Control Flow

There is no runtime control flow in this chunk. Ordering is still semantically important because generated register headers are organized in hardware register order:

1. The chunk begins inside an existing EPF0 `DEVICE_CNTL2` definition block.
2. EPF0 capability blocks proceed through standard PCIe extended capabilities and GPU IOV vendor-specific capability definitions.
3. At line 4543, the generated address-block marker switches the namespace from EPF0 to EPF1.
4. EPF1 starts at basic PCI config header fields and continues into PCIe capability fields.
5. The chunk ends before the EPF1 `DEVICE_CAP2` mask block is complete.

Driver code using these macros supplies all procedural behavior elsewhere: read register, apply mask/shift, alter field, and write back as needed.

## State Encoded

The macros describe hardware and configuration state rather than holding state themselves.

EPF0 state categories:

- PCIe capability/control state: completion timeout, ARI, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix blocking, supported and target link speeds, 8GT equalization, and slot/MSI/MSI-X fields.
- Virtual channel state: port VC capabilities, arbitration controls, VC resource capabilities, VC controls, and status.
- AER state: uncorrectable/correctable error status bits, corresponding masks, severity bits, ECRC capability/enables, and header/prefix logs.
- Power and performance state: power budget, DPA substates, latency indicators, LTR latency values, data-link feature negotiation, and 16GT equalization/parity status.
- Security/translation/virtualization state: ACS, ATS, PRI/page request, PASID, multicast, ARI, SR-IOV, TPH requester, VF BARs, and migration-state offsets.
- Lane state: per-lane equalization controls for lanes 0-15, 16GT per-lane presets, and per-lane margining command/status fields.
- GPU IOV state: SR-IOV shadow values, interrupt enables/status for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR control, mailbox payload/ack/valid bits for PF and VFs, context location/offset/size, total framebuffer accounting, per-VF framebuffer size/offset for VF0-VF30, and raw scheduler DWORD windows for UVD, VCE, GFX, and UVD1.

EPF1 state categories:

- Standard PCI config identity and command/status state: vendor/device IDs, command enables, status/error bits, class/revision/header/BIST, BARs, ROM BAR, capability pointer, interrupts, and legacy latency/grant fields.
- Power management state: PM cap list/capability and PM status/control fields including D-state, PME enable/status, data select/scale, and bus power controls.
- PCIe capability state: device type, slot flag, message number, payload/read-request sizing, error enables, FLR, link speed/width capabilities, ASPM/link controls, link training/status, and the partial `DEVICE_CAP2` feature bitmap.

## Dependencies

This chunk depends on the larger generated AMD register-header ecosystem:

- Register-address definitions for `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` are outside this chunk.
- Field access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or local AMDGPU read/modify/write helpers are outside this header.
- The macro naming convention must remain synchronized with generated register address headers and any C code that token-pastes register and field names.
- Hardware semantics come from NBIO 7.4/PCIe configuration-space definitions. The header alone does not encode access permissions, write-one-to-clear behavior, reset values, or side effects.

## Risks

- Boundary risk: line 2436 starts mid-block in `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL2`. Earlier `CPL_TIMEOUT_VALUE`, `CPL_TIMEOUT_DIS`, and `ARI_FORWARDING_EN` shift definitions and the block label are in the prior chunk.
- Boundary risk: line 4881 ends mid-block in `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2`. Masks after `CAS128_CMPLT_SUPPORTED_MASK` are in the next chunk.
- Generated-name fragility: callers may token-paste exact `REGISTER__FIELD` macro names. Any rename, typo, or inconsistent field spelling can become a compile failure or, worse, target the wrong bit if a similar macro exists.
- Width mismatch risk: masks use `L`-suffixed integer constants. Most are 16-bit or 32-bit fields, but consumer code must use sufficiently wide unsigned types when shifting or combining fields.
- Read/write semantics are not visible here. Some fields named `STATUS`, `PENDING`, `ERR_STATUS`, `INTR_STATUS`, or `RESET_CONTROL` may have hardware side effects on write, but this chunk only provides masks.
- Repeated per-lane/per-VF/per-DWORD patterns are easy to handle incorrectly by manual copy/paste. Table-driven callers should verify lane/VF bounds against the visible macro coverage: lanes 0-15 and VF framebuffer entries VF0-VF30 in this chunk.

## Unresolved Cross-Chunk References

- The full EPF0 `DEVICE_CNTL2` register definition begins before line 2436. A merged report should combine this chunk with the previous one to capture all shift/mask pairs for that register.
- EPF0 definitions before this chunk likely include the beginning of the PCIe capability set, including `DEVICE_CAP2` and earlier PCI config fields.
- EPF1 `DEVICE_CAP2` continues after line 4881 with remaining masks for `NO_RO_ENABLED_P2P_PASSING`, `LTR_SUPPORTED`, `TPH_CPLR_SUPPORTED`, ten-bit tag support, `OBFF_SUPPORTED`, extended format, end-to-end TLP prefix support, max prefixes, and emergency power reduction fields.
- The following chunk likely continues EPF1 through `DEVICE_CNTL2`, `LINK_CAP2`, extended capabilities, and possibly later endpoint/function blocks.
- All actual register offsets, reset values, and access-policy metadata must be resolved from adjacent generated register-offset headers or earlier/later portions of this source file.


### chunk_7ecb7d432d4a_0003 lines 4882-7324

# Chunk Research: chunk_7ecb7d432d4a_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 4882-7324

## Scope

This chunk is part of the generated AMD NBIO 7.4 register shift/mask header. It contains preprocessor constants only: no C functions, structs, enums, storage, or runtime branches. The visible API is a large set of `#define` names that encode field low-bit positions (`__SHIFT`) and already-shifted masks (`_MASK`) for PCIe/NBIO configuration-space registers.

Within this slice there are 2094 visible `#define` entries: 1042 shift macros and 1052 mask macros. The line range begins in the middle of the `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2` register group and ends after only the first shift macro for `BIF_CFG_DEV0_SWDS0_LINK_CNTL`, so both chunk boundaries expose incomplete register groups.

## API Surface

The exported API is macro-only. Consumers include this file with the matching address definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; direct include sites visible elsewhere in the AMD tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`, SMU power-management files for Arcturus/Aldebaran/SMU 13, and Vega20 powerplay headers.

The naming convention is stable:

- `REGISTER__FIELD__SHIFT` gives the field's low-bit position.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask.
- Register block comments such as `//BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_STATUS` group the paired shift and mask definitions for one hardware register.

Visible macro families:

- `BIF_CFG_DEV0_EPF1_0_*`: endpoint-function PCIe configuration fields for device/link capabilities, MSI/MSI-X, vendor-specific extended capabilities, virtual channel resources, error reporting, BAR resizing, DPA, ACS/ATS/PASID/ARI/SR-IOV, TPH, 16 GT/s PHY capabilities, lane equalization, lane margining, and GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV virtualization control/status fields, including SR-IOV shadow state, interrupt enable/status bits for many engines, reset control, hypervisor/VM mailbox dwords, FB totals/offsets, per-VF FB size/offset pairs, and per-engine scheduler dword payload registers.
- `BIF_CFG_DEV0_SWDS0_*`: the beginning of the downstream-switch/bridge configuration address block, covering vendor/device identity, command/status, bus numbering, I/O/memory aperture windows, interrupt bridge control, power-management capability/status, PCIe capability, device capability/control/status, link capability, and the first `LINK_CNTL` field.

## Register Groups And State

Lines 4882-4969 finish PCIe capability version 2 metadata for `BIF_CFG_DEV0_EPF1_0`: device capability/control/status 2 and link capability/control/status 2. These fields expose completion-timeout policy, ARI/AtomicOp/IDO/LTR/OBFF controls, 10-bit tag controls, target link speed, compliance/deemphasis controls, equalization status, RTM presence, crosslink state, and downstream component presence.

Lines 4970-5040 cover slot-capability placeholders and interrupt capability blocks. Slot capability/control/status 2 are represented as reserved fields, while MSI and MSI-X groups define capability-list pointers, enable bits, message address/data fields, mask/pending registers, MSI-X table and PBA BIR/offset fields.

Lines 5041-5143 cover vendor-specific and virtual-channel extended capability metadata. The fields include extended capability IDs/versions/next pointers, VSEC IDs/revisions/lengths, scratch registers, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields such as TC/VC arbitration tables, reject snoop transactions, load-table controls, VC enable, and negotiation pending state.

Lines 5144-5339 cover PCIe serial-number and advanced-error-reporting state. The uncorrectable error status/mask/severity groups expose error bits for data link protocol, surprise down, poisoned TLP, flow-control protocol, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, TLP prefix blocked, poisoned TLP egress blocked, DMWR, IDE check, and parity conditions. Correctable error status/mask exposes receiver, bad TLP/DLLP, replay rollover, replay timer timeout, advisory non-fatal, corrected internal, header-log overflow, and DMWR egress blocked bits. The AER control group adds ECRC generation/check controls, multiple-header recording, TLP prefix log controls, and completion-timeout prefix/header log capability. Header and TLP prefix log registers are full-width payload fields.

Lines 5340-5485 define PCIe BAR extended capability, power budget, and dynamic power allocation groups. BAR1-BAR6 capability/control macros expose resizable BAR support and selected BAR size. Power-budget macros encode data select/type/scale/base-power fields and system allocation. DPA macros define substate support, transition-latency unit/value, substate status/control, and eight substate power-allocation registers.

Lines 5486-5719 cover secondary PCIe capability, lane equalization, and ACS. Link control 3 and lane error status sit before 16 lane equalization-control groups, each with downstream/upstream port transmit preset fields and preset-hint fields. ACS capability/control fields expose source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translated P2P, enhanced capabilities, and ECI support/enables.

Lines 5720-5950 define ATS, Page Request, PASID, multicast, LTR, ARI, and SR-IOV capability metadata. The groups expose capability-list IDs/versions/pointers, invalidate queue depth, STU controls, Page Request enable/reset/status/capacity/allocation, PASID width and execute/privileged mode support/enables, multicast address/receive/block masks, LTR latency fields, ARI next-function and forwarding controls, and SR-IOV VF counts, page sizes, VF BARs, VF stride/offset, VF device ID, and migration-state array offset.

Lines 5951-6105 cover TPH requester, data-link feature, 16 GT/s PHY, and 16-lane equalization fields. TPH macros expose requester modes, interrupt-vector mode, ST-table size/location/BIR/offset, and ST-table enable. 16 GT/s fields expose link speed support, TX preset control, equalization complete/fail bits, parity mismatch status, and per-lane 16 GT/s downstream/upstream transmit presets.

Lines 6106-6408 define PCIe lane margining capability, port status, and lane 0-15 margining control/status pairs. Lane control groups include receive-number, margin type, usage model, margin payload, go/clear/error-count command bits. Lane status groups expose error count limits, sampling report fields, voltage/timing margin results, and ready/software-ready state. This is all field metadata; the command sequencing and polling behavior are external.

Lines 6409-6475 cover VF resizable BAR extended capability for VF BAR1-BAR6. Each VF BAR has a capability mask and a selected-size control field, parallel to the physical-function BAR groups earlier in the chunk.

Lines 6476-7001 cover GPU IOV vendor-specific metadata for endpoint function 1. The interrupt enable/status groups are dense bitmaps for mailboxes, messages, doorbells, RLCP, IH, SEM, GFX, SDMA, UVD, MMSCH, VCE, XDMA, PF/VF FLR, register-access, VM-busy, ATS invalidation, event notification, live migration, and bad-page events. HVVM mailbox dwords split a 32-bit register into named byte/word-sized mailbox and doorbell fields. The context/FB/offset/P2P groups expose virtualization layout fields, followed by per-VF framebuffer size/offset pairs for VF0 through VF30. The final scheduler payload groups (`UVDSCH`, `VCESCH`, `GFXSCH`, `UVD1SCH`) expose full-width dword payloads.

Lines 7004-7324 start a new address block, `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, for `BIF_CFG_DEV0_SWDS0_*` bridge/downstream-switch configuration fields. The chunk covers standard PCI/PCIe bridge configuration identity and command/status fields, class/header/BIST, base/limit windows for I/O, memory, and prefetchable memory, secondary-status and bridge-control bits, PM capability/status/data fields, PCIe capability/device capability/control/status, link capability, and then only `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT` before the line range ends.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Continue the current register group from the previous chunk.
2. Emit all `__SHIFT` macros for a register.
3. Emit all corresponding `_MASK` macros for that register.
4. Move to the next register comment or address-block comment.

Runtime behavior is external. Driver code must combine these field constants with matching register address macros and access helpers to read, mask, shift, preserve, or write hardware registers.

## Dependencies

This chunk depends on file-level context outside the slice for the include guard and license/prologue. It also depends on the matching NBIO 7.4 offset header for actual register addresses; these macros describe fields but do not identify MMIO/SMN/config-space offsets by themselves.

The field semantics depend on AMD NBIO/PCIe hardware definitions. Names encode many PCIe-standard and AMD-specific concepts, but the header does not define value enumerations, legal write sequences, side effects, reset values, timing units, read-only versus write-only behavior, or whether status bits are sticky/write-one-to-clear.

The register families are coupled to generated ASIC-version headers. Similar names exist in other NBIO versions such as `nbio_7_0_sh_mask.h` and `nbio_7_11_0_offset.h`, but consumers must include the version-matched offset and mask headers because bit positions, present registers, and VF counts can differ.

The visible include sites show integration with `amdgpu/nbio_v7_4.c` and power-management code. Those consumers may use only a subset of the macros directly; many macros exist to mirror the hardware register contract even when no current driver path references them by name.

## Risks

- Boundary risk: lines 4882-4892 contain only the mask half of `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2`; its shift definitions are immediately before this chunk.
- Boundary risk: line 7324 contains only `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT`; the rest of the `LINK_CNTL` group, including corresponding masks, is in the next chunk.
- Generated-header drift risk: these constants must stay synchronized with the NBIO 7.4 hardware spec and the matching offset header. An incorrect mask or shift compiles cleanly but can read wrong status bits or write incorrect hardware control fields.
- Reserved-bit risk: the chunk exposes many `RESERVED` masks. Runtime code should usually preserve reserved bits rather than writing arbitrary values unless a hardware programming sequence explicitly says otherwise.
- Width risk: masks range from byte/word fields such as `0xFFL` or `0xFFFFL` to full 32-bit fields such as `0xFFFFFFFFL`. Callers that assume a uniform 16-bit PCI config field can mishandle extended-capability or vendor-specific registers.
- Repetition risk: lane 0-15 equalization/margining, BAR1-BAR6, and VF0-VF30 FB groups are mechanically similar but not interchangeable. Downstream copy/paste mistakes can target the wrong lane, BAR, or VF while still compiling.
- Semantic risk: command-like fields such as lane margining `GO`, `CLEAR_ERROR_LOG`, Page Request `RESET`, SR-IOV controls, and GPU IOV reset/interrupt bits likely require ordering and polling rules not expressed in this header.
- Virtualization risk: GPU IOV mailbox, interrupt, VF framebuffer, and P2P-over-XGMI fields affect PF/VF isolation and resource partitioning. Misprogramming these fields can have broader isolation or availability impact than ordinary status reads.

## Unresolved Cross-Chunk References

- Previous chunk: `BIF_CFG_DEV0_EPF1_0_DEVICE_CAP2` begins before line 4882 with its shift definitions and the first masks. This chunk starts with the remaining masks.
- Next chunk: `BIF_CFG_DEV0_SWDS0_LINK_CNTL` continues after line 7324 with the rest of its shift macros and all masks, followed by additional `SWDS0` PCIe link/status and capability fields.
- Whole-file context: the file prologue, include guard, earlier NBIO address blocks, and final epilogue are outside this slice.
- Offset context: the matching register-address macros in `nbio_7_4_offset.h` are outside this chunk, so this report cannot map each field group to its numeric register offset.
- Runtime context: read/write call sites and hardware sequencing rules are outside this header. This chunk alone cannot distinguish read-only status, sticky error status, write-one-to-clear bits, self-clearing control bits, or fields requiring firmware coordination.


### chunk_c97412877715_0004 lines 7325-9749

# Chunk Research: chunk_c97412877715_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 7325-9749

## Scope and Role

This chunk is a generated-style AMD NBIO 7.4 register bitfield header segment. It contains C preprocessor constants for PCIe/NBIO configuration-space fields: each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro.

The visible range starts inside the `BIF_CFG_DEV0_SWDS0_LINK_CNTL` register group, after its `PM_CONTROL` shift line, then covers the rest of the SWDS0 PCIe capability and extended-capability field definitions. It then introduces two virtual-function address blocks:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, defining `BIF_CFG_DEV0_EPF0_VF0_0_*` fields.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, defining `BIF_CFG_DEV0_EPF0_VF1_0_*` fields.

The range ends inside the `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` group, so the matching masks and later VF1 error-control groups continue in the next chunk.

## Visible API Surface

- `BIF_CFG_DEV0_SWDS0_LINK_CNTL` tail fields expose link disable, retrain, common clock, extended sync, clock power management, autonomous width disable, and link bandwidth interrupt enable controls. The first `PM_CONTROL` shift belongs to the previous chunk, while its mask is visible here.
- `BIF_CFG_DEV0_SWDS0_LINK_STATUS`, `SLOT_CAP`, `SLOT_CNTL`, and `SLOT_STATUS` define standard PCIe link and slot capability/control/status fields, including negotiated speed/width, data link active state, hotplug presence, slot power limit, power-controller controls, and slot event/status bits.
- `BIF_CFG_DEV0_SWDS0_DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` cover PCIe Gen2+ feature negotiation: completion timeout, ARI, atomic operations, IDO, LTR, OBFF, 10-bit tags, TLP prefixes, target link speed, compliance controls, equalization status, crosslink resolution, and downstream component presence.
- `BIF_CFG_DEV0_SWDS0_MSI_*`, `SSID_*`, `MSIX_*`, and vendor-specific capability groups define MSI/MSI-X capability metadata, MSI address/data fields, subsystem IDs, VSEC headers, VSEC scratch registers, table/PBA BAR indicators, and table/PBA offsets.
- `BIF_CFG_DEV0_SWDS0_PCIE_VC_*` defines PCIe virtual-channel enhanced capability, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields.
- `BIF_CFG_DEV0_SWDS0_PCIE_DEV_SERIAL_NUM_*` exposes the PCIe device serial-number enhanced capability header and two serial-number dwords.
- `BIF_CFG_DEV0_SWDS0_PCIE_ADV_ERR_*` defines Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- `BIF_CFG_DEV0_SWDS0_PCIE_SECONDARY_*`, `LINK_CNTL3`, `LANE_ERROR_STATUS`, and per-lane `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL` cover secondary PCIe enhanced capability fields, equalization controls, and lane error reporting.
- `BIF_CFG_DEV0_SWDS0_PCIE_ACS_*` exposes Access Control Services capability and control fields for source validation, translation blocking, P2P request/completion redirect, upstream forwarding, egress control, direct translation, and egress vector sizing.
- `BIF_CFG_DEV0_SWDS0_PCIE_DLF_*` exposes Data Link Feature capability/status fields such as local data-link feature support and remote feature support.
- `BIF_CFG_DEV0_SWDS0_PHY_16GT_*` and lane `*_EQUALIZATION_CNTL_16GT` groups define 16 GT/s capability/control/status, parity mismatch status, and per-lane 16 GT/s equalization controls.
- `BIF_CFG_DEV0_SWDS0_MARGINING_*` and per-lane `LANE_0_MARGINING_LANE_CNTL/STATUS` through `LANE_15_MARGINING_LANE_CNTL/STATUS` define lane margining capability, command/control fields, result status, error indicators, sample count, and timing/voltage offset fields.
- `BIF_CFG_DEV0_EPF0_VF0_0_*` defines a mostly complete PCIe configuration-space field namespace for virtual function 0. Visible groups include IDs, command/status, class/revision, BARs, ROM, capability pointer, interrupt line/pin, PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI.
- `BIF_CFG_DEV0_EPF0_VF1_0_*` starts the equivalent namespace for virtual function 1. Visible groups include IDs, command/status, class/revision, BARs, ROM, capability pointer, interrupt line/pin, PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific capability, AER capability header, uncorrectable error status, and the beginning of uncorrectable error mask shift definitions.

## Control Flow

There is no executable control flow in this chunk. All lines are comments or `#define` constants consumed at compile time.

The implied usage flow in driver code is:

1. Use a companion register-offset header to identify the NBIO/PCIe configuration register address.
2. Use the `REGISTER__FIELD__SHIFT` value to pack or unpack a field.
3. Use the corresponding `REGISTER__FIELD_MASK` value to isolate, clear, or set that field during register reads, writes, or read-modify-write operations.

The register grouping does imply hardware interaction sequences outside this header. For example, link training code would combine link capability/control/status fields; interrupt setup would combine MSI/MSI-X and AER mask/status fields; PCIe error handling would combine AER status, mask, severity, and log registers; lane training or diagnostics would combine equalization, 16 GT/s, and margining groups.

## State Model

- All state represented by this chunk is hardware register state, not C memory owned by the driver.
- The macros describe bit positions inside 16-bit or 32-bit PCIe configuration-space registers. The literal widths are visible through masks such as `0xFFFFL`, `0xFFFFFFFFL`, and narrower single-bit or multi-bit masks.
- Naming follows the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Field names that themselves include `MASK` intentionally produce macro names such as `...ERR_MASK__DLP_ERR_MASK_MASK`.
- Repeated hardware or protocol structures are expanded as repeated register groups:
  - SWDS0 lane groups repeat for lanes 0-15 for equalization, 16 GT/s equalization, and margining.
  - AER uncorrectable and correctable errors repeat the same error taxonomy across status, mask, and severity registers.
  - VF0 and VF1 repeat the same PCIe configuration-space model for separate virtual functions.
- Capability-list fields expose linked-list style PCI/PCIe capability metadata through `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields, but this chunk only defines the field positions and does not traverse those lists.
- Control/status pairs are common. Examples include slot control/status, device control/status, link control/status, MSI/MSI-X control plus message/table/PBA fields, AER status/mask/severity, lane margining control/status, and ACS capability/control.

## Dependencies and Integration Points

- This header depends on companion NBIO 7.4 register address/offset headers for the actual register addresses. This chunk only supplies shifts and masks.
- Consumers are expected to be AMDGPU/NBIO/PCIe code that accesses registers through common read/write/update helpers and field-pack/unpack macros outside this file.
- The constants are part of the generated ASIC register contract. They must stay aligned with the NBIO 7.4 hardware register database and with sibling headers for offsets, defaults, and other NBIO instances.
- The SWDS0 groups integrate with PCIe link setup, slot handling, power-management setup, AER handling, ACS policy, data-link feature handling, 16 GT/s link training, and lane margining diagnostics.
- MSI/MSI-X fields integrate with interrupt setup for PCIe functions, including message address/data programming, per-vector masking, table BAR/offset selection, PBA selection, global function mask, and enable bits.
- VF0 and VF1 groups integrate with SR-IOV or virtual-function configuration-space emulation/access paths. The macro names encode the function instance and must be matched with the correct VF register offsets.
- AER status, mask, severity, header log, and TLP prefix log fields integrate with PCIe error detection and reporting paths. Correct pairing of status/mask/severity fields is important because the same error names appear in multiple registers with different semantics.

## Risks and Invariants

- A wrong shift or mask silently targets the wrong hardware bits. This is especially risky in repeated lane groups and repeated VF groups where many definitions differ only by lane or VF number.
- The chunk starts mid-register. `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT` is immediately before this range, while `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL_MASK` is inside it. Any per-register extraction must merge both chunks to avoid an incomplete `LINK_CNTL` definition.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` continues after line 9749 with more shift definitions and all matching mask definitions.
- Interrupt and error fields include status, mask, and severity variants with near-identical names. Consumers must not interchange `*_STATUS`, `*_MASK`, and `*_SEVERITY` definitions.
- PCIe control bits such as retrain link, link disable, compliance mode, completion-timeout disable, ARI forwarding, atomic operation enable/blocking, LTR enable, OBFF enable, and TLP prefix blocking can affect link stability or protocol behavior if written incorrectly.
- Many status fields are likely read-only, write-one-to-clear, or hardware-updated by PCIe/NBIO logic. This header does not encode access type, reset value, volatility, or write-clear behavior, so those constraints must come from the register database or consumer code.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with `L` suffix should be handled as unsigned 32-bit register values in consumers to avoid signed-extension or comparison mistakes.
- Capability linked-list pointers and BAR/table offsets are raw bitfields. Driver code must still enforce PCI configuration-space alignment, BAR selection, and capability traversal rules outside this header.
- `MASK_MASK` suffixes are intentional for fields named `*_MASK`; automated documentation or code generation should preserve them exactly rather than trying to normalize duplicate words.

## Unresolved Cross-Chunk References

- The `BIF_CFG_DEV0_SWDS0_LINK_CNTL` group begins before line 7325. The missing line includes `BIF_CFG_DEV0_SWDS0_LINK_CNTL__PM_CONTROL__SHIFT`.
- Earlier SWDS0 base capability groups, including the preceding `BIF_CFG_DEV0_SWDS0_LINK_CAP` group, are outside this range and are needed for a complete SWDS0 PCIe capability map.
- The actual register offsets and address-block base definitions are not present in this chunk; they are expected in companion NBIO 7.4 offset/address headers.
- Consumer code that uses these macros for link management, AER handling, MSI/MSI-X setup, ACS policy, lane equalization, margining, and VF configuration is outside this header chunk.
- The `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` group continues after line 9749 with remaining shift definitions and matching mask constants.
- The VF1 AER severity/correctable-error/log groups and any VF1 ATS/ARI groups, if generated similarly to VF0, are after this chunk and are needed for the full VF1 comparison.


### chunk_b4956faad0d0_0005 lines 9750-12184

# Chunk Research: chunk_b4956faad0d0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 9750-12184

## Scope

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header segment. It contains preprocessor constants only: no C functions, structs, enums, storage definitions, or runtime statements. The exported surface is a set of `#define` symbols that encode bit shifts and masks for PCI/PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_*`.

The chunk starts mid-register at the tail of virtual function 1 (`VF1`) PCIe uncorrectable error mask definitions, then finishes the visible VF1 PCIe advanced error/ATS/ARI fields. It then covers complete PCIe configuration field blocks for virtual functions `VF2`, `VF3`, and `VF4`, and ends inside the early `VF5` block at `BIF_CFG_DEV0_EPF0_VF5_0_LINK_CAP__PM_SUPPORT_MASK`.

Observed define volume in this line range: 2139 preprocessor definitions, split into 1068 `__SHIFT` constants and 1071 `_MASK` constants.

## API Surface

The usable API is the macro namespace itself. Each field normally appears as a pair:

- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>_MASK`

The visible exported groups are:

- VF1 tail, lines 9750-9920: continuation of `PCIE_UNCORR_ERR_MASK`, then `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, four `PCIE_HDR_LOG*` registers, four `PCIE_TLP_PREFIX_LOG*` registers, `PCIE_ATS_*`, and `PCIE_ARI_*`.
- VF2 block, lines 9923-10605: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`, followed by a full VF2 config-space macro set from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF3 block, lines 10607-11288: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, with the same generated register families as VF2.
- VF4 block, lines 11291-11972: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`, again mirroring VF2/VF3 through `PCIE_ARI_CNTL`.
- VF5 start, lines 11975-12184: address block comment `nbio_nbif0_bif_cfg_dev0_epf0_vf5_bifcfgdecp`, then early config-space fields from `VENDOR_ID` through the beginning of `LINK_CAP`.

Core PCI configuration register fields include:

- Identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, and `ADAPTER_ID`.
- Command/status controls: `COMMAND` fields for I/O, memory, bus mastering, parity/SERR, fast back-to-back, and interrupt disable; `STATUS` fields for capability list, interrupt status, target/master aborts, SERR, and parity.
- Header/BAR plumbing: `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, and `CAP_PTR`.
- Interrupt capability registers: `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MSI_*`, and `MSIX_*`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot capability/status/control 2 placeholders.
- Advanced PCIe/VSEC/AER registers: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status/mask/severity, advanced error capability control, header log, and TLP prefix log fields.
- Translation/routing enhancements: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers include this header and use these constants in preprocessor expressions or inline register helpers. The effective flow is data-driven:

1. Driver code chooses a generated register symbol from a companion address header.
2. Driver code applies this chunk's `__SHIFT` and `_MASK` macros to extract or compose a field value.
3. The resulting value is read from or written to the hardware register through AMDGPU register access helpers.

Because the file is a pure register contract, ordering in the chunk matters mainly for generation/readability and for adjacent chunk merging. It does not create runtime sequencing.

## State Model

The represented state is PCI/PCIe configuration state for NBIO virtual functions, not C program state.

- `COMMAND` and `DEVICE_CNTL` masks represent writable control bits such as memory access enable, bus mastering, error reporting enables, relaxed ordering, max payload size, max read request size, no-snoop, and function-level reset initiation.
- `STATUS`, `DEVICE_STATUS`, `LINK_STATUS`, and AER status fields represent hardware-observed state and error latches such as parity, target/master abort, correctable/non-fatal/fatal errors, pending transactions, link speed/width, link training, bandwidth management, and autonomous bandwidth changes.
- `DEVICE_CAP`, `LINK_CAP`, and `DEVICE_CAP2` describe capability state exposed by hardware, including payload support, FLR support, completion timeout support, atomic operation routing/completion support, LTR/OBFF support, TPH completer support, emergency power reduction support, and 10-bit tag support.
- MSI/MSI-X fields model interrupt programming state: message address/data, per-vector masks, pending bits, table/PBA BIR and offsets, MSI-X enable, and MSI-X function mask.
- AER fields model error reporting state: uncorrectable error status/masks/severity, correctable status/masks, ECRC generation/check controls, first-error pointer, multi-header logging, and TLP prefix logging.
- ATS and ARI fields model extended PCIe feature state: invalidate queue depth, page-aligned/global invalidation support, ATC enable, ARI next function number, and ARI function grouping controls.

Most fields are replicated exactly across VF2, VF3, and VF4, with the virtual-function number embedded in the macro name. VF5 begins the same pattern but is incomplete in this chunk.

## Dependencies

Visible dependencies are naming and layout contracts rather than C includes.

- This header depends on the generated AMD register naming convention used across `asic_reg/nbio`: `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Consumers likely pair these masks with address/offset definitions from the corresponding NBIO 7.4 address header, usually adjacent to this `*_sh_mask.h` file. This chunk does not define register offsets.
- Runtime consumers are expected to use AMDGPU register access and field helper macros that accept separate shift and mask constants. Incorrect pairing with another ASIC generation or another VF namespace would silently target wrong bits.
- The PCIe field names match PCI/PCIe capability concepts: standard config header, PCIe capability, MSI/MSI-X, VSEC, AER, ATS, and ARI.
- Address block comments for VF2, VF3, VF4, and VF5 are visible, but the actual base address mapping is external to this chunk.

## Register Family Notes

### VF1 Tail

The first lines continue from the previous chunk inside `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`. The fields cover uncorrectable AER conditions such as DLP, surprise down, poisoned TLP, flow control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocked, and TLP prefix blocked. The chunk then supplies severity bits and correctable AER masks/status, advanced error capability control, header/TLP prefix logs, ATS, and ARI fields for VF1.

### VF2, VF3, and VF4

VF2, VF3, and VF4 are complete generated blocks in this range. Each block has the same broad shape:

- Standard PCI config identity, command/status, class, header, BAR, ROM, cap pointer, and interrupt-line fields.
- PCIe capability and device/link capability/control/status fields, including second-generation capability/control/status registers.
- MSI and MSI-X capability programming fields.
- PCIe vendor-specific enhanced capability and AER enhanced capability fields.
- AER status, mask, severity, log, ATS, and ARI fields.

The repeated structure implies these macros are intended to expose the same virtual PCIe endpoint function layout for multiple SR-IOV VFs. The macro prefixes remain the only visible differentiator.

### VF5 Start

VF5 starts at line 11975 and only reaches `LINK_CAP` in this chunk. It includes standard identity/config/header/BAR/capability pointer fields, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, and the first three `LINK_CAP` mask constants. The rest of `VF5_0_LINK_CAP` and subsequent VF5 register families are unresolved into the next chunk.

## Risks

- The chunk boundary splits logical register groups. The starting VF1 `PCIE_UNCORR_ERR_MASK` group began before line 9750, and the ending VF5 `LINK_CAP` group continues after line 12184. A merged report must not treat either as complete from this chunk alone.
- The macros are highly repetitive and differ mostly by VF number. Copy/paste or generator drift could produce a valid-looking macro name with a wrong mask. Review should compare within a VF block and across VF2/VF3/VF4 patterns.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must use appropriate integer widths and avoid accidental sign-extension assumptions on non-Linux or unusual compile environments.
- Shift and mask pairs are separate macros. Call sites that mix a `VF2` shift with a `VF3` mask, or a `STATUS` mask with a `MASK` register field, would compile but encode the wrong hardware semantics.
- AER fields contain names such as `*_MASK_MASK`, because the register field itself is named `*_MASK`. This is intentional generated naming, but it is easy to misread in scripts or manual reviews.
- These definitions do not express access permissions, side effects, write-one-to-clear behavior, reset values, or hardware timing. Consumers need register documentation or generated address metadata for safe writes, especially for error status, FLR, MSI/MSI-X, ATS, and ARI controls.
- Values are ASIC-specific. Similar NBIO headers for other generations should not be used as substitutes without verifying every field position.

## Unresolved Cross-Chunk References

- Previous chunk `chunk_c97412877715_0004` must contain the beginning of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, including its comment label and earlier shift constants before line 9750.
- Earlier chunks likely contain the start of the VF1 address block and complete VF0/VF1 standard PCIe config sections. This chunk only sees VF1 AER/ATS/ARI tail fields.
- Next chunk `chunk_06e2f2eb170f_0006` must continue `BIF_CFG_DEV0_EPF0_VF5_0_LINK_CAP` after `PM_SUPPORT_MASK`, then likely complete the remaining VF5 PCIe capability, MSI/MSI-X, VSEC, AER, ATS, and ARI fields.
- Register offsets, base addresses, include guards, and file-level context are outside this chunk. The final per-file merge needs adjacent chunks and companion generated headers to explain complete integration.


### chunk_06e2f2eb170f_0006 lines 12185-14606

# Chunk Research: chunk_06e2f2eb170f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 12185-14606

## Scope

This chunk is part of a generated AMD NBIO 7.4 ASIC register field mask/shift header. It contains C preprocessor constants only: no functions, structs, inline helpers, runtime branches, or executable statements.

The range covers PCI/PCIe configuration-space field definitions for SR-IOV-style virtual functions under `BIF_CFG_DEV0_EPF0_VF*_0`. It starts in the middle of the `VF5` PCIe link capability block, completes the remainder of `VF5`, contains complete `VF6` and `VF7` blocks, and continues through most of `VF8` until the `PCIE_CORR_ERR_STATUS` masks. The chunk ends before the final masks for `VF8_0_PCIE_CORR_ERR_STATUS` and before later `VF8` AER/ATS/ARI definitions.

Within this line range there are 2,142 `#define` lines: 1,068 `__SHIFT` macros and 1,074 `_MASK` macros. The visible virtual-function macro distribution is roughly:

- `BIF_CFG_DEV0_EPF0_VF5_0`: 472 definitions, beginning with the tail of `LINK_CAP` and then covering downstream PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF6_0`: 681 definitions, a complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF7_0`: 681 definitions, a complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF8_0`: 579 definitions, a partial block from `VENDOR_ID` through part of `PCIE_CORR_ERR_STATUS`.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and other generated register tables. Each register field normally has a pair of constants:

- `...__FIELD__SHIFT`: bit position used before masking or after extraction.
- `...__FIELD_MASK`: bit mask for the field in the register value.

The chunk does not define register offsets; it defines bitfield layout for registers whose addresses are defined in corresponding offset headers. Consumers include this header and combine these masks/shifts with register read/modify/write helpers.

The `VF5` portion starts at line 12185 with the last `LINK_CAP` masks visible in this range: L0s/L1 exit latency, clock power management, surprise-down error reporting, data-link active reporting, bandwidth notification, ASPM optionality compliance, and port number. The earlier `LINK_CAP` comment and shift fields are outside the chunk.

The remainder of `VF5` covers:

- PCIe link control/status: power management control, read completion boundary, link disable/retrain, common clock, extended sync, clock power management, autonomous width/speed disable, link bandwidth interrupt enable/status, current speed, negotiated width, training, slot clock, and data-link active.
- PCIe device/link capability version 2: completion timeout ranges, ARI, atomic operations, CAS128, IDO, LTR, TPH, ten-bit tags, OBFF, end-to-end TLP prefix support, emergency power reduction, supported link speeds, crosslink support, retimer presence, equalization phases, and downstream component presence.
- Slot capability/control/status version 2 placeholder fields, all modeled as reserved masks.
- MSI and MSI-X capability structures: capability list IDs/next pointers, MSI enable/multiple-message fields, 64-bit and per-vector mask support, MSI message address/data, mask/pending vectors, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- PCIe vendor-specific enhanced capability structures: capability ID/version/next pointer, VSEC ID/revision/length, and two scratch registers.
- Advanced Error Reporting: enhanced capability header, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control flags, header log registers, and TLP prefix log registers.
- ATS and ARI enhanced capabilities: capability list IDs, versions, next pointers, ATS invalidate-queue depth/alignment and enable/STU fields, and ARI next-function/group controls.

The `VF6` block begins at line 12659 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp` and is complete inside the chunk. It covers the standard PCI configuration header plus the same PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI families described for `VF5`. The standard PCI header definitions include vendor/device ID, command/status bits, revision/programming interface/subclass/base class, cache line/latency/header/BIST, BARs 1-6, adapter ID, ROM base address, capability pointer, interrupt line, and interrupt pin.

The `VF7` block begins at line 13343 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` and is also complete inside the chunk. It mirrors the `VF6` field layout with the `VF7` macro prefix.

The `VF8` block begins at line 14027 with `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`. It mirrors the beginning and middle of `VF6`/`VF7`, covering the standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific capability, AER uncorrectable status/mask/severity, and the start of correctable error status. The chunk ends at the `ADVISORY_NONFATAL_ERR_STATUS_MASK` line for `VF8_0_PCIE_CORR_ERR_STATUS`, leaving the rest of that register and later `VF8` capability blocks to the next chunk.

## Control Flow

There is no runtime control flow in this chunk. The effective structure is declarative:

1. Optional `addressBlock` comments identify each VF configuration-space block.
2. A register-name comment introduces a logical PCI/PCIe register.
3. One or more `__SHIFT` macros define field bit positions.
4. Matching `_MASK` macros define the field masks.
5. The same register-family template is repeated across virtual-function prefixes.

The only ordering dependency is textual/preprocessor visibility. Consumers must include this header before using the names. There is no initialization sequence or state transition encoded here, though some fields represent hardware controls that have runtime effects when used by register write code elsewhere.

## State

The chunk contributes global compile-time preprocessor state. Important encoded state includes:

- PCI command state fields such as `IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `PARITY_ERROR_RESPONSE`, `SERR_EN`, and `INT_DIS`.
- PCI status fields such as interrupt status, capability list presence, 66 MHz capability, fast back-to-back capability, master data parity error, device select timing, target/master abort status, signaled system error, and detected parity error.
- PCIe device control/status fields such as correctable/non-fatal/fatal/unsupported-request error enables and detected status bits, relaxed ordering, max payload/read request size, no-snoop, auxiliary power, phantom functions, extended tags, FLR, and transaction pending.
- PCIe link capability/control/status fields such as supported speed/width, ASPM and latency capabilities, retrain/link-disable controls, common clock, autonomous width/speed disable, current speed, negotiated width, link training, slot clock, and data-link active state.
- PCIe 2.0+ feature fields: completion timeout, ARI forwarding, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, TLP prefixes, emergency power reduction, supported speed vectors, retimer presence, equalization status, and downstream component presence.
- Interrupt configuration state through MSI/MSI-X enable, table size, function mask, vector mask/pending, message address, and data fields.
- AER state through uncorrectable/correctable status, mask, severity, first error pointer, ECRC generation/check controls, multiple-header recording, TLP prefix logging, and completion timeout prefix/header-log overflow flags.
- ATS/ARI state through invalidate-queue depth/alignment, STU, ATS enable, next function number, and ARI function group controls.

All of this state is represented as numeric constants, not as storage. The mutable hardware state exists in the PCIe configuration registers addressed elsewhere; these macros only describe how to extract or update fields.

## Dependencies

This chunk depends on surrounding generated-header conventions:

- The file-level include guard and license/header preamble are outside this chunk.
- The matching register offset definitions are in related `nbio_7_4_offset.h`-style headers; this file supplies masks and shifts only.
- AMDGPU register access helpers are responsible for applying these macros correctly, usually with shift/mask extraction or read-modify-write patterns.
- The earlier part of `VF5_0_LINK_CAP` is outside the chunk, so the complete field list for that register requires the previous chunk.
- The later part of `VF8_0_PCIE_CORR_ERR_STATUS` and subsequent `VF8` AER/ATS/ARI registers are outside the chunk.
- Direct consumers found in the AMD GPU tree include `amdgpu/nbio_v7_4.c`, SMU power-management files, and Vega20 powerplay code that include `nbio/nbio_7_4_sh_mask.h`, though this slice itself does not show which of these specific `VF5`-`VF8` macros they use.

## Risks And Edge Cases

- The chunk starts mid-register. Lines 12185-12192 provide only the `VF5_0_LINK_CAP` masks for the later fields; the corresponding register comment, early fields, and all visible `LINK_CAP` shift macros are before this range.
- The chunk ends mid-register. Line 14606 defines `VF8_0_PCIE_CORR_ERR_STATUS__ADVISORY_NONFATAL_ERR_STATUS_MASK`, but the visible nearby source shows the remaining `CORR_INT_ERR_STATUS_MASK` and `HDR_LOG_OVFL_STATUS_MASK` continue after the chunk.
- The file appears to repeat at least some of these exact macro definitions later. For example, `VF5_0_LINK_CNTL__RETRAIN_LINK_MASK`, `VF6_0_COMMAND__IO_ACCESS_EN__SHIFT`, and `VF8_0_PCIE_CORR_ERR_STATUS__ADVISORY_NONFATAL_ERR_STATUS_MASK` each occur once in this chunk and again much later in the same header with the same values. Identical duplicate `#define`s are generally accepted by the preprocessor, but any generated-database drift that changed one copy would become a redefinition warning or, worse, an inconsistent hardware description.
- Most fields are PCIe-standard-looking, but this header does not encode access permissions, write-one-to-clear behavior, reset values, side effects, or sequencing requirements. A field named `*_STATUS_MASK` may represent clear-on-write hardware in actual PCIe config space, but that cannot be confirmed from this chunk alone.
- AER fields are high-risk for manual use because status, mask, and severity registers share many similarly named fields. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros would compile cleanly but target different semantics.
- MSI and MSI-X fields include enable/function-mask/table-offset controls. Wrong masks or shifts in read-modify-write code could affect interrupt delivery for a VF.
- Reserved placeholder definitions such as `DEVICE_STATUS2__RESERVED_MASK`, `SLOT_CAP2__RESERVED_MASK`, `SLOT_CNTL2__RESERVED_MASK`, and `SLOT_STATUS2__RESERVED_MASK` expose whole-register masks. Consumers should avoid treating these as writable feature fields unless a hardware spec explicitly permits it.
- The repeated VF templates are nearly identical. This reduces conceptual complexity but increases the chance that copy/generated differences across VF indices are missed during review.

## Unresolved Cross-Chunk References

- Complete `VF5_0_LINK_CAP` field documentation requires the preceding chunk because this range starts at the late masks for that register.
- Complete `VF8_0_PCIE_CORR_ERR_STATUS`, plus `VF8_0_PCIE_CORR_ERR_MASK`, AER capability/control, header logs, TLP prefix logs, ATS, and ARI fields, require the following chunk.
- The address and base-index information for these registers is not present in this mask header chunk; it must be correlated with generated NBIO offset headers and any register tables that name these fields.
- Any merged report should verify whether the later duplicate `VF5`-`VF8` definitions are a deliberate generated duplication for a second instance/address block or an artifact of the source generation process.
- Hardware-level meaning for field encodings, reset values, legal write values, and side effects must be resolved from PCIe specifications, AMD register databases, or driver code that uses these macros; this chunk only provides bit positions and masks.


### chunk_3010d80994ab_0007 lines 14607-17041

# Chunk Research: chunk_3010d80994ab_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 14607-17041

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.4 register shift/mask header. It defines C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*_0_*`, mostly for SR-IOV virtual functions.

The range starts inside the VF8 PCIe Advanced Error Reporting area, immediately after the tail of `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_CORR_ERR_STATUS`, and continues through the complete VF9, VF10, and VF11 address blocks. It then includes the beginning and middle of the VF12 block through the mask constants for `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP2`. The next VF12 register, `DEVICE_CNTL2`, begins after this requested line range.

The visible address blocks are:

- continuing `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp` fields from a previous chunk
- `nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`
- beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`

## APIs And Data Defined

- The public API surface is generated `#define` constants named like `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- `__SHIFT` macros provide bit positions. Most one-bit fields use shifts such as `0x0`, `0x1`, or `0xf`; multi-bit fields expose the starting bit, such as `DEVSEL_TIMING__SHIFT 0x9`, `MAX_READ_REQUEST_SIZE__SHIFT 0xc`, and `PORT_NUMBER__SHIFT 0x18`.
- `_MASK` macros provide the already-shifted bit masks, using `L`-suffixed integer constants. Examples include `COMMAND__BUS_MASTER_EN_MASK 0x0004L`, `LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK 0x03F0L`, and full-width logging masks such as `PCIE_HDR_LOG0__TLP_HDR_MASK 0xFFFFFFFFL`.
- This chunk contains 2,138 visible `#define` lines: 1,074 shift macros and 1,064 mask macros. The small mismatch is expected because the requested range starts and ends inside larger register groups.
- VF9, VF10, and VF11 each expose the same complete per-VF shape in this range, including standard PCI header fields, PCIe capability fields, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, ATS fields, and ARI fields.
- VF12 is partial in this chunk. It includes standard PCI header fields, BAR/subsystem/ROM/capability pointer/interrupt fields, PCIe capability, device capability/control/status, link capability/control/status, and `DEVICE_CAP2`. Later VF12 v2 capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields are outside the requested range.
- The VF8 portion is also partial. It covers the tail of correctable AER status plus correctable error masks, advanced error capability/control, header log words, TLP prefix log words, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.

Major visible register families include:

- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express base capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe capability version 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2` for VF9 through VF11; VF12 stops after `DEVICE_CAP2` in this chunk.
- MSI/MSI-X fields for VF9 through VF11: MSI capability list/control/address/data/mask/pending macros, 64-bit variants, and MSI-X table/PBA control fields.
- Vendor-specific enhanced capability fields for VF9 through VF11: capability list header, vendor-specific header, and vendor-specific payload words.
- PCIe AER fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability list headers, ATS queue/page/global invalidate/control fields, and ARI function-group/next-function/control fields.

## Control Flow

There is no runtime control flow in this chunk. The file is a generated preprocessor contract consumed by AMDGPU/NBIO code and register helper macros.

The usual consuming flow is:

1. A C source or generated register table includes the NBIO offset header and this matching `nbio_7_4_sh_mask.h` field header.
2. Code names a register field through token-pasted macros or direct constants.
3. The register accessor reads a PCIe config/MMIO register value, applies the mask and shift, and either extracts a field or merges a new field value before writing.
4. Hardware state is changed or observed through the actual register access, not through this header itself.

Because this slice is macro-only, it affects control flow only indirectly. A wrong shift or mask would make later conditional code see the wrong capability/status bit or program the wrong control bit.

## State And Data Effects

- The chunk itself has no mutable state, no function calls, and no side effects.
- Its constants describe hardware state layout for per-VF PCI/PCIe configuration registers.
- State observed by consumers includes PCI command/status bits, BAR/subsystem/interrupt configuration, negotiated PCIe link speed/width, device and link status, MSI/MSI-X state, AER status bits, TLP header/prefix logs, ATS capability/control state, and ARI capability/control state.
- State programmed by consumers can include command enables, PCIe error reporting enables, payload/read request sizes, FLR initiation, link control bits, v2 device/link controls, MSI/MSI-X enable/mask/table fields, AER masks/severity, ECRC enable bits, ATS ATC enable, and ARI forwarding/group controls.
- VF9, VF10, and VF11 are structurally repeated. Consumers may rely on that generated regularity to address the same field across multiple virtual functions by substituting the VF number.

## Dependencies

- This header depends on the matching NBIO 7.4 register-offset definitions, typically in `nbio_7_4_offset.h`, to provide register addresses. This chunk only defines field layout, not register offsets.
- Consumers depend on AMDGPU/NBIO register access helpers that combine offsets, masks, and shifts when reading or updating fields.
- PCI/PCIe semantics come from the hardware register map and PCIe capability definitions: standard config-space header, PCIe capability, MSI/MSI-X, PCIe extended capabilities, AER, ATS, and ARI.
- The exact generated naming convention is a dependency. Token-pasting code expects the `BIF_CFG_DEV0_EPF0_VF<number>_0_<REGISTER>__<FIELD>__SHIFT` and `..._<FIELD>_MASK` pattern.
- Adjacent chunks define the missing beginning of VF8 and the remaining VF12 fields. Cross-chunk consumers need the whole generated header, not this range alone.

## Risks And Invariants

- Numeric fidelity is the core invariant. A changed bit position or mask can silently corrupt PCIe capability negotiation, error reporting, MSI/MSI-X routing, ATS/ARI behavior, or VF reset/control behavior.
- Shift and mask pairs must agree. For example, a field shifted at `0xc` should have a mask occupying bits starting at 12; mismatches compile cleanly but produce incorrect field extraction or writes.
- Repeated VF blocks must remain instance-consistent. VF9, VF10, and VF11 should preserve the same field names and mask values unless the hardware specification intentionally differs.
- Some macros intentionally describe reserved or zero-width-looking placeholders, such as `DEVICE_STATUS2__RESERVED__SHIFT` in complete VF blocks. Automated cleanup must not remove them without proving no token-pasted consumer references them.
- Full-width fields such as BARs, MSI masks, TLP header logs, and TLP prefix logs use `0xFFFFFFFFL`; treating them as signed values or narrowing them in downstream code can be risky on nonstandard integer paths.
- The chunk starts and ends in the middle of generated blocks. Local completeness checks will report missing partners for the VF8 opening context and for the VF12 continuation unless they account for neighboring chunks.
- Manual edits are high-risk because this is generated hardware ABI data. The safe source of truth is the generator or vendor register database, not hand-maintained fixes.

## Unresolved Cross-Chunk References

- Lines before 14607 contain the beginning of the VF8 block, including earlier standard PCI/PCIe, MSI/MSI-X, vendor-specific, and AER uncorrectable definitions plus the beginning of `PCIE_CORR_ERR_STATUS`.
- Lines after 17041 continue the VF12 block with `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot v2 fields, MSI/MSI-X fields, vendor-specific fields, AER fields, ATS fields, and ARI fields.
- Register offsets for all fields are outside this chunk and must be resolved from the corresponding NBIO 7.4 offset header.
- The actual code paths that read/write these fields are outside this generated header, so this chunk alone cannot prove which fields are actively used by the driver or firmware paths.
- The hardware generation source that explains why these VF blocks are duplicated and where the capability linked-list pointers resolve is not visible in this chunk.


### chunk_3f07fdda9266_0008 lines 17042-19465

# Chunk Research: chunk_3f07fdda9266_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 17042-19465

## Scope and Purpose

This chunk is a generated AMD NBIO 7.4 register bitfield mask header segment. It contains only C preprocessor constants: `_SHIFT` and `_MASK` macros for PCI configuration-space register fields. There are no functions, types, executable statements, inline helpers, include directives, or compile-time conditionals in this range.

The visible register coverage is SR-IOV virtual-function PCIe configuration metadata for `BIF_CFG_DEV0_EPF0`:

- Tail of the `VF12_0` PCIe capability block, starting in the middle of `DEVICE_CAP2`.
- Full `VF13_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`.
- Full `VF14_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`.
- Most of the `VF15_0` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, ending at the first `PCIE_ATS_CAP__INVALIDATE_Q_DEPTH__SHIFT` macro.

The macros provide symbolic bit positions and bit masks for code that reads, writes, decodes, or constructs values in PCIe configuration registers exposed by AMDGPU NBIO/BIF hardware.

## APIs and Exports

The chunk exports preprocessor macro APIs, not C symbols. Each macro name follows this schema:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT`
`<REGISTER_NAME>__<FIELD_NAME>_MASK`

Primary exported register groups visible here include:

- PCI base configuration identifiers and controls: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, cache-line/latency/header/BIST, BARs, ROM base address, capability pointer, and interrupt line/pin for `VF13_0`, `VF14_0`, and `VF15_0`.
- PCIe capability structures: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability structures: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending fields, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe vendor-specific and advanced error reporting structures: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status and masks, severity, advanced error capability/control, header logs, and TLP prefix logs.
- Translation and routing capability structures: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` where complete in this chunk.

All constants use hexadecimal integer literals with `L` suffixes. Field widths are encoded in masks; field positions are encoded in `_SHIFT` values. Consumers are expected to combine these with register values, usually by masking and shifting.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors the hardware register layout:

1. Finish the `VF12_0` extended PCIe capability and interrupt/error-reporting fields.
2. Start the `VF13_0` address block and emit a complete PCI config-space field map from identity/control registers through MSI/MSI-X, PCIe extended capabilities, AER, ATS, and ARI.
3. Repeat the same generated layout for `VF14_0`.
4. Start and mostly repeat the same layout for `VF15_0`, ending before the ATS/ARI tail is complete.

Within each register comment section, `_SHIFT` macros appear before the corresponding `_MASK` macros. Multi-bit fields, such as PCIe device payload sizes, link widths/speeds, capability next pointers, MSI vector counts, BAR values, and error fields, expose masks spanning the relevant bit ranges. Single-bit flags expose one-bit masks.

## State and Data Model

The chunk has no mutable software state. Its data model is a static register-field vocabulary for NBIO/BIF PCIe virtual functions.

Important repeated state represented by the macros includes:

- PCI command/status enablement and reporting bits, including memory/IO/bus-master controls, parity/SERR behavior, capability-list status, interrupt status, and error status flags.
- PCIe device and link capabilities/control/status, including payload and read-request sizing, relaxed ordering, no-snoop, completion timeout, ARI forwarding, AtomicOp controls, ID-based ordering, LTR, OBFF, 10-bit tag support, link speed/width, training status, equalization status, and downstream presence.
- MSI and MSI-X interrupt state, including enable flags, vector count fields, 64-bit address support, per-vector masking capability, table/PBA BAR indicators, offsets, mask bits, and pending bits.
- AER state, including uncorrectable and correctable error status, masks, severity configuration, first-error pointer, ECRC capability/enable bits, header-log fields, and TLP-prefix logs.
- ATS/ARI capability and control state for address translation and alternative routing where the visible chunk includes those sections.

## Dependencies and Integration

This chunk depends on the surrounding header for context, include guards, register address definitions, and adjacent virtual-function blocks. By itself it only supplies field masks and shifts; register offsets and typed access helpers are outside this line range.

Expected downstream dependencies are AMDGPU/NBIO register-access code paths that include this generated `asic_reg` header and use these names with common register helpers. The chunk does not include those helpers, but the macro naming convention matches AMD GPU driver generated headers where register values are accessed through separate `*_offset.h`, `*_d.h`, or driver helper APIs.

The definitions also depend on PCI/PCIe architectural semantics. Many field names map directly to standard PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields. The hardware-specific dependency is the duplicated `BIF_CFG_DEV0_EPF0_VF*_0` namespace for individual SR-IOV virtual functions.

## Risks and Edge Cases

- The chunk begins mid-register: lines before 17042 contain the initial `VF12_0_DEVICE_CAP2` shift definitions and part of its mask set. Any per-file synthesis must merge this with the previous chunk to avoid treating the `VF12_0` block as incomplete.
- The chunk ends mid-register family: `VF15_0_PCIE_ATS_CAP` starts at line 19464 and only `INVALIDATE_Q_DEPTH__SHIFT` is visible before the chunk boundary. Its remaining fields and the later `ATS_CNTL`/`ARI` sections continue in the next chunk.
- Because the file is generated and highly repetitive, copy/generation drift is a realistic risk. A wrong VF index, field name, shift, or mask would compile cleanly but decode or program the wrong register bits.
- Masks use the `L` suffix. On normal kernel-supported C targets this is expected, but consumers should still treat these as fixed-width register constants and avoid sign-extension surprises when combining high-bit masks with narrower or signed temporaries.
- Several fields are reserved or full-width passthrough values. Consumers must preserve reserved bits according to the hardware programming model; these macros only expose positions and masks, not read-modify-write policy.
- Adjacent VF blocks are structurally identical. Any code assuming contiguous arrays of VFs must rely on register address definitions outside this chunk, not on these mask macros alone.

## Unresolved Cross-Chunk References

- `VF12_0_DEVICE_CAP2` starts before line 17042. This chunk contains its tail masks and then continues through the rest of `VF12_0`; previous chunk context is needed for the first `DEVICE_CAP2` shift definitions and the beginning of the VF12 register set.
- The `VF12_0` address-block comment is not visible in this range. Its parent address block and earlier base PCI config registers must be resolved from an earlier chunk.
- `VF15_0_PCIE_ATS_CAP` is incomplete at line 19465. The following chunk should contain the remaining ATS capability masks, `VF15_0_PCIE_ATS_CNTL`, and likely the `VF15_0` ARI capability/control tail.
- Register address/offset macros for all names in this chunk are not visible here and are likely in neighboring generated headers or earlier/later sections of the same generated ASIC register set.
- The actual read/write call sites are outside this chunk, so this report cannot confirm which of these VF12-VF15 fields are actively used by runtime AMDGPU code versus generated for completeness.


### chunk_d30914670e97_0009 lines 19466-22077

# Chunk Research: chunk_d30914670e97_0009

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 19466-22077

## Scope

This chunk is a generated-style AMD NBIO 7.4 register field header segment. It contains only C preprocessor constants for register bit shifts and masks; there are no functions, structs, enums, storage definitions, inline helpers, or executable branches in this line range.

The chunk begins mid-register with the tail of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP` and ends mid-register at `GDCSOC_RAS_LEAF5_STATUS__GDCSOC_RAS_LEAF5_STATUS_ERR_EVENT_GENN_STAT__SHIFT`, so both boundaries depend on adjacent chunks for complete register coverage.

## APIs and Exports

The exported API surface is the macro namespace consumed by AMDGPU/NBIO code when building or decoding register values:

- `*_SHIFT` macros define field bit positions.
- `*_MASK` macros define pre-shifted masks with `L` integer suffixes.
- Register groups are annotated by comment-only `addressBlock` markers such as `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_rcc_dev0_BIFDEC1`, `nbio_nbif0_gdc_GDCDEC`, `nbio_nbif0_nbif_sion_SIONDEC`, `nbio_nbif0_gdc_rst_GDCRST_DEC`, and `nbio_nbif0_gdc_ras_gdc_ras_regblk`.

Major macro families in this chunk:

- PCIe VF15 extended capability fields for ATS and ARI: `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_*` and `..._ARI_*`.
- Indirect access and scratch registers: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `SYSHUB_INDEX_OVLP`, `PCIE_INDEX`, `PCIE_DATA`, `SBIOS_SCRATCH_*`, and `BIOS_SCRATCH_*`.
- BIF/RCC interrupt and PCIe endpoint controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`, `EP_PCIE_*`, `DN_PCIE_*`, and `PCIE_*`.
- RCC configuration, bus, SR-IOV, requester ID, aperture, margining, peer, XDMA, BACO, and bus-number fields: `RCC_*`.
- BIF bridge state, doorbell, HDP flush, framebuffer enable, ring buffer, mailbox, pad, and GPU IOV size fields: `BIF_*`, `GPU_HDP_FLUSH_*`, `MAILBOX_*`, `BIF_VMHV_MAILBOX`.
- GDC and SYSHUB clock/power/QoS/NIC400 fields: `NGDC_*`, `GDC0_*`, `SYSHUB_*`, `HST_CLK*`, `DMA_CLK*`, `NIC400_*`.
- SION traffic-shaping and credit registers for CL0-CL3 plus SION clock/livelock controls: `SION_CL*` and `SION_CNTL_REG*`.
- SHUB reset controls for PF/VF FLR, link reset, hard/soft resets, SDP port reset, and reset trailer controls: `SHUB_*_RST*`, `SHUB_*_RST_CTRL`.
- GDC RAS central/leaf control and status fields: `GDCL_RAS_CENTRAL_STATUS`, `GDCSOC_RAS_CENTRAL_STATUS`, `GDCSOC_RAS_LEAF*_CTRL`, `GDCSOC_RAS_LEAF2_MISC_CTRL`, and beginning of `GDCSOC_RAS_LEAF*_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. Compile-time consumers include this header and use the masks/shifts to construct values for MMIO, indirect MMIO, PCI config, reset, RAS, interrupt, doorbell, mailbox, and power-management register accesses.

The implicit data flow is:

1. A driver call site chooses a register address from the matching offset header or register table outside this chunk.
2. It uses a `*_MASK` and `*_SHIFT` pair from this file to isolate, set, clear, or test a field.
3. The result is passed to register access helpers elsewhere in the AMDGPU/NBIO stack.

Because the constants are preprocessor macros, there is no type checking, range checking, or sequencing logic here. Correctness relies on consumers using the right register instance and matching mask/shift pair.

## State Modeled by This Chunk

The macros describe hardware state fields, not software-owned state. Visible state domains include:

- PCIe capability and protocol state: ATS enable/STU, ARI capability/control, DPA power allocation, LTR controls, PME timer, requester IDs, payload/read request size controls, TPH controls, AER/error reporting, malformed atomic operation handling, PASID/TPH/prefix receive ignores, link speed straps, and PCIe config decode controls.
- Register aperture and decode state: MM/SYSHUB/PCIE indirect index-data windows, BIOS/SBIOS scratch dwords, RCC config aperture sizes, F0 base, peer register ranges, XDMA bounds, graphics address LUT entries, and LUT bypass.
- Interrupt and error state: RLC/VCE/UVD command/hang/VM-busy interrupt enables, RCC invalid access and doorbell read error logs, BIF doorbell interrupt masks, RAS interrupt vector select, mailbox interrupt enables, RAS central/leaf detection/control/status bits.
- Doorbell and mailbox state: self-ring GPA aperture base/control, SDMA/IH/MMSCH/ACV doorbell ranges, doorbell fence enables, HDP flush request/done bits for CP0-CP9 and SDMA0-1, transmit/receive message buffers and valid/ack bits.
- Power/reset/clock state: BACO enable/power-off/auto-exit/timers, PX/CLKREQ/PERST/WAKE pad controls, MGCG controls for GDC/SYSHUB, SION clock-gating overrides, SHUB PF/VF FLR reset bits, link reset bits, hard/soft reset enables, and SDP port resets.
- QoS/traffic shaping state: SYSHUB dynamic scaling and transaction idle counters, NIC400 outstanding/rate/flow-control/QoS ranges, SION burst target, time slot, and credit allocation masks for four client groups.

## Dependencies

This header fragment depends on external context for meaning and safe use:

- Register offsets are not defined in this chunk; callers need the paired NBIO 7.4 offset header or generated register address definitions.
- Field access helpers are external, commonly AMDGPU register macros/functions that combine `*_SHIFT` and `*_MASK` with MMIO reads/writes.
- Hardware semantics come from AMD NBIO/GDC/SYSHUB/RCC specifications. This chunk exposes bit layout only; it does not encode reset values, access permissions, side effects, or required programming order.
- Several fields imply dependencies on PCIe, SR-IOV, ATS/ARI, RAS, BACO, GFX/HDP, SDMA, IH, MMSCH, VCE/UVD, MP1/RSMU, and NIC400/SION subsystems.

## Risks and Sharp Edges

- Boundary incompleteness: the chunk starts after the first `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP__INVALIDATE_Q_DEPTH__SHIFT` line and ends before the full `GDCSOC_RAS_LEAF5_STATUS` mask set. Any merged report must stitch these with adjacent chunks.
- Repeated register patterns invite copy/paste or script-generation drift. Examples include `GDC0_*` mirroring non-prefixed GDC fields, `SION_CL0` through `SION_CL3`, `NIC400_3_ASIB_0` and `_1`, and RAS leaf controls/statuses.
- Some comments have no following field definitions in this chunk, notably `BIF_ATOMIC_ERR_LOG`; this may mean the register has no documented fields in this generated mask header or that definitions exist outside this window.
- Many fields are write-sensitive hardware controls. Incorrect use can mask errors, disable reporting, trigger resets, alter doorbell routing, affect coherency flushes, or change power/reset behavior.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use a signed `long` suffix on some architectures. Linux builds tolerate these generated constants, but external tooling should avoid assuming signedness.
- Mask/shift pairs are untyped and not linked by the compiler. A consumer can accidentally combine a field mask from one register with a shift from another register.
- Some fields represent status/clear semantics, for example flush done bits, BME status clear, interrupt status, reset request bits, and RAS status. This file does not say whether bits are read-only, write-one-to-clear, sticky, pulse, or level-sensitive.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_ATS_CAP`, including at least the `INVALIDATE_Q_DEPTH` shift before line 19466 and likely preceding VF15 PCIe capability blocks.
- Next chunk: completes `GDCSOC_RAS_LEAF5_STATUS`, continues `GDCSOC_RAS_LEAF6_STATUS`, and may include additional GDC RAS or following BIF configuration blocks.
- Register address definitions and include guards are outside this chunk, so this report cannot determine the actual MMIO/PCI config addresses, header guard name, generated provenance, or include relationships.
- Runtime consumers are outside this header window. The report infers use by AMDGPU/NBIO register access code, but no call sites are visible here.


### chunk_9ee92c26a5b2_0010 lines 22078-24535

# Chunk Research: chunk_9ee92c26a5b2_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 22078-24535

## Scope

This chunk is a generated-style AMD NBIO 7.4 register shift/mask header segment. It provides C preprocessor constants for bitfield extraction and construction, not executable functions or data objects. The public API exposed by this chunk is the macro namespace itself: every `*_SHIFT` macro gives the field lsb, and every `*_MASK` macro gives the field mask for the named hardware register field.

The chunk begins inside `GDCSOC_RAS_LEAF5_STATUS` and ends inside `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, so both boundary registers are only partially visible here.

## APIs And Register Groups

### RAS Status

The first visible definitions finish `GDCSOC_RAS_LEAF5_STATUS` and fully define `GDCSOC_RAS_LEAF6_STATUS` plus `GDCSHUB_RAS_CENTRAL_STATUS`. These fields describe RAS error/egress state such as error event reception, poison and parity detection, generated/propagated error-event state, and central hub L2C/C2L egress-stall/error-event detection. Consumers use these macros to test sticky or live hardware status bits after reading the matching register addresses from the sibling address header.

### `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`

Most of the chunk defines `BIF_CFG_DEV0_SWDS0_*` PCI/PCIe configuration-space fields for device 0 SWDS0. It covers conventional PCI header fields such as vendor/device ID, command/status, revision/class, cache line, latency, header/BIST, BAR/base and bridge windows, interrupt line/pin, bridge control, and power-management capability/status fields.

The same address block then defines PCI Express capability fields:

- PCIe capability header, device capability/control/status, link capability/control/status, slot capability/control/status, and their version 2 counterparts.
- MSI and SSID capability fields.
- Vendor-specific, VC, device serial number, AER, secondary PCIe, ACS, DLF, 16GT PHY, and margining enhanced capability fields.
- Per-lane repeated fields for lanes 0-15, including equalization controls, 16GT equalization controls, and margining control/status.

The AER fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs. The lane repeated groups share identical layouts and differ only by lane number in the macro name.

### RCC Strap, Endpoint, Downstream, Downstream-Port, Shadow, And Misc Blocks

The chunk also defines register field macros for several RCC-related address blocks:

- `nbio_nbif0_rcc_strap_BIFDEC1`: `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0` device ID, revision ID, function enable, legacy type, and D1/D2 support strap fields.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1` and `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`: endpoint-side PCIe control/status fields for two similarly shaped dev0 instances, including scratch, error reporting, interrupt enable/status, hidden-register decode enables, LTR control, DPA capability/control/power allocation, PME control, requester ID, RX/TX controls, error control, and link speed straps.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`: downstream-side scratch/control/config/RX/bus/cfg fields, including hardware-init write lock, UR/LTR behavior, immediate PMI disable, AER completion timeout relaxed-ordering disable, and hidden-register decode enables.
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC`: downstream-port error control, RX error ignore controls, link-speed strap fields, link-bandwidth-notification disable, and LTR message info.
- `nbio_nbif0_rcc_shadow_reg_shadowdec`: shadow PCI configuration fields for command, BARs, bridge windows, IRQ bridge control, and SUC index/data.
- `nbio_nbif0_rcc_strap_rcc_strap_internal`: `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0`, mirroring the `RCC_STRAP0` field layout.
- `nbio_nbif0_bif_misc_bif_misc_regblk`: scratch, interrupt polarity/enable, outstanding VC allocation, `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, BME error logs, RCC/BIH BME error logs, and the beginning of DMA attribute override fields for dev0 functions 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. Include-time behavior is limited to preprocessor symbol definition. At runtime, driver control flow elsewhere typically reads or writes NBIO registers, applies these masks, and shifts by the corresponding `*_SHIFT` value to test, clear, or program individual hardware fields.

The only implied operational ordering comes from the hardware domains represented by the macros: status fields are read and sometimes cleared by paired clear fields, capability fields are read to advertise hardware features, control fields are written during initialization or link/power/error setup, and strap/shadow fields influence configuration-space exposure.

## State Model

The state represented here is entirely hardware register state:

- PCI/PCIe configuration identity and capability state: IDs, class codes, BARs, bridge windows, MSI, PM, PCIe link/device/slot capabilities, VC, ACS, AER, DLF, 16GT PHY, and margining.
- PCIe link training and diagnostics: negotiated speed/width, equalization phases, lane presets, parity/mismatch status, lane margining commands/status, and link bandwidth notifications.
- Error reporting and masking state: RAS leaf status, AER correctable/uncorrectable status/mask/severity, endpoint/downstream error-reporting disables, RX ignore controls, completion timeout disables, poison/access-violation reporting, and BME-low logs.
- Power-management and latency state: PM/PME controls, DPA substates and power allocation, LTR controls, D-state bypass, and immediate PMI behavior.
- Internal routing/ordering/attribute state: outstanding VC allocation, DMA/HST/GSI arbitration or chain controls, relaxed-ordering/no-snoop/IDO/SNR overrides, requester IDs, and hidden-register decode enables.

Several fields with names containing `CLEAR_` are write-side controls for clearing latched BME-low status bits. The matching non-clear fields are status bits. Code using those pairs must preserve the distinction between observed status and write-to-clear controls.

## Dependencies

This header fragment depends on C preprocessor inclusion by AMDGPU/NBIO driver code and on companion generated headers that provide register addresses or indices for the same register names. The macros alone do not name MMIO offsets. Practical consumers need a register access layer, usually AMDGPU register read/write helpers, plus address macros from files adjacent to `nbio_7_4_sh_mask.h`.

The field names encode hardware blocks and PCIe specification concepts. Correct use depends on matching these masks to the exact NBIO 7.4 register layout; using them against a different ASIC revision or a different NBIO IP version would decode or program the wrong bits.

## Risks

- Because this is a generated register header, manual edits are high risk. A wrong mask or shift can silently corrupt hardware programming, error handling, or advertised PCIe capability state.
- The macro names are long and mechanically similar; copy/paste mistakes between lane numbers, dev0 instance suffixes (`_0` versus `_1`), or function numbers are easy to miss in review.
- Some field names include repeated words such as `*_MASK_MASK` where the field name itself ends in `MASK`; this is expected for generated constants but can confuse manual searches or downstream code generation.
- The chunk includes reserved fields and full-register masks. Treating reserved fields as generally writable could conflict with hardware requirements.
- BME error log clear bits occupy high bits while status bits occupy low bits. Read/modify/write code must avoid accidentally writing clear bits when only inspecting status.
- The line range cuts through two registers, so a consumer reading only this chunk would miss the first `GDCSOC_RAS_LEAF5_STATUS` shift definitions and the final `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` masks.

## Unresolved Cross-Chunk References

- Lines before 22078 define the start of `GDCSOC_RAS_LEAF5_STATUS`, including `ERR_EVENT_RECV`, `POISON_ERR_DET`, `PARITY_ERR_DET`, and `ERR_EVENT_GENN_STAT` shift macros. This chunk only contains the later shifts and all visible masks for that register.
- Lines after 24535 finish `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, including the remaining dev0 function 1 masks for RO, SNR, and non-IDO block-level fields, and then continue with the analogous DMA attribute override registers for later functions.
- Register-address definitions for every register named here are outside this `_sh_mask.h` file or in another part of the generated header set. This chunk cannot identify MMIO offsets by itself.
- Runtime users that interpret these fields, especially NBIO initialization, PCIe link setup, RAS/AER handling, and SR-IOV/virtual-function setup code, are outside this chunk.


### chunk_624487a87363_0011 lines 24536-26936

# Chunk Research: chunk_624487a87363_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 24536-26936

## Scope

This chunk is a generated AMD NBIO 7.4 register field header segment. It defines C preprocessor constants for register bit positions and bit masks, almost entirely as paired `__SHIFT` and `_MASK` macros. There are no functions, structs, enums, inline helpers, or executable control flow in this range.

The chunk begins in the middle of the `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` mask block and then covers additional NBIF/BIFC control, status, error logging, reset, RAS, SWUS, and PCI configuration field definitions. It ends at the comment heading for `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; the field macros for that final heading are outside this chunk.

## APIs And Data Surface

The public surface is the macro namespace exported by this header. Consumers are expected to include this file, combine masks and shifts with register values, and use companion address headers to locate the underlying registers.

Major macro groups visible in this chunk:

- DMA and BIFC attributes: `BIFC_DMA_ATTR_OVERRIDE_DEV0_F2_F3`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F4_F5`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F6_F7`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `BME_DUMMY_CNTL_0`, `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_PASID_CHECK_DIS`, `BIFC_SDP_CNTL_0`, `BIFC_SDP_CNTL_1`, `BIFC_PASID_STS`, and `BIFC_ATHUB_ACT_CNTL`.
- Performance and error counters: `BIFC_PERF_CNTL_0`, `BIFC_PERF_CNTL_1`, `BIFC_PERF_CNT_MMIO_RD`, `BIFC_PERF_CNT_MMIO_WR`, `BIFC_PERF_CNT_DMA_RD`, `BIFC_PERF_CNT_DMA_WR`, `NBIF_REGIF_ERRSET_CTRL`, `BIF_ATOMIC_ERR_LOG_DEV0_F0` through `BIF_ATOMIC_ERR_LOG_DEV0_F7`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `BIF_PASID_ERR_CLR`.
- SMN/NBIF fabric and virtual-wire controls: `SMN_MST_EP_CNTL3`, `SMN_MST_EP_CNTL4`, `SMN_MST_CNTL1`, `SMN_MST_EP_CNTL5`, `BIF_SELFRING_BUFFER_VID`, `BIF_SELFRING_VECTOR_CNTL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `NBIF_PENDING_MISC_CNTL`, `BIF_GMI_WRR_WEIGHT*`, `NBIF_PWRBRK_REQUEST`, `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, `SMN_MST_EP_CNTL2`, and `NBIF_SDP_VWR_*`.
- PFC address blocks for `nbio_nbif0_rcc_pfc_amdgfx_RCCPFCDEC` and `nbio_nbif0_rcc_pfc_amdgfxaz_RCCPFCDEC`, including LTR, PME restore, sticky restore, and aux-power control fields.
- Reset block `nbio_nbif0_bif_rst_bif_rst_regblk`, including hard reset, RSMU soft reset, self soft reset, VPU reset, reset misc controls, FLR idle/status/mask/reset fields, D3hot-D0, power, D-state, VF FLR, per-PF FLR reset controls, and per-PF D-state values.
- RAS block `nbio_nbif0_bif_ras_bif_ras_regblk`, including central RAS control/status, leaf controls/statuses, IOHUB RAS IH control, and RAS virtual-wire fields.
- SWUS block `nbio_nbif0_bif_swus_SUMDEC`, defining `SUM_INDEX` and `SUM_DATA` field masks.
- PCI config block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, covering device/vendor IDs, command/status, class-code fields, BARs, ROM base, capability pointers, MSI/MSI-X, PM, PCIe capability, PCIe device/link capability/control/status registers, vendor-specific capability fields, virtual-channel capability/resource fields, and device serial number fields.

Field naming is regular: macro names encode `<register>__<field>__SHIFT` or `<register>__<field>_MASK`. Masks use hexadecimal constants with `L` suffixes and represent the shifted field mask, not the unshifted width.

## Control Flow

There is no runtime control flow. The only sequencing is declarative:

- Comment lines identify a register or address block.
- `__SHIFT` macros are listed first for that register.
- `_MASK` macros follow for the same fields.
- Repeated register families use predictable per-function or per-PF layouts, for example DEV0 F0-F7 fields, PF0-PF7 FLR reset controls, and VC0/VC1 resource controls.

Any actual reads, writes, polling loops, interrupt handling, or reset sequencing occur in driver code outside this header.

## State Modeled

The macros model hardware-visible NBIO state rather than software-owned state. Important state classes include:

- PCIe transaction attributes: IDO, relaxed ordering, snoop/no-snoop behavior, block-level bypass, completion arbitration, and function routing.
- PASID and SDP behavior: PASID check disable/status, SDP request and response behavior, and ATHUB activity control.
- Performance counters and error logs: MMIO/DMA read/write counters, atomic error logs per function, PASID errors, DMA/MP4 errors, and clear bits.
- Reset and power state: hard and soft reset controls, FLR controls/status/masks, VF FLR status, D3hot-D0 reset controls, PF D-state values, and reset interrupt status/mask fields.
- Virtual-wire and clock/power controls: SMN/SDP virtual-wire change detect/reset/trigger fields, LCLK clock gating/deep-sleep controls, and power-break request.
- RAS status/control: central/leaf RAS controls and status fields, IOHUB interrupt routing, and virtual-wire RAS state.
- PCI configuration state: standard config-space identification, command/status, BARs, PM, MSI/MSI-X, PCIe capability, link/device capability/control/status, VSEC, VC resources, and serial number fields.

## Dependencies

This header segment depends on the wider AMDGPU register-header convention:

- Register address or offset macros are expected to be provided elsewhere, likely in neighboring `nbio_7_4_*_offset.h` or similar generated headers.
- Consumers must know whether a register is accessed through MMIO, SMN, PCI config space, or an indexed access mechanism. This chunk only defines field positions.
- Common AMDGPU bitfield helpers or open-coded `(value & MASK) >> SHIFT` logic are needed to interpret fields.
- Hardware semantics for field values are not encoded here. For example, multi-bit enumerations expose bit positions and masks but not symbolic names for the legal values.

## Risks And Gotchas

- The chunk starts mid-register. Lines 24536-24540 are the tail masks for `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`, whose heading and shift definitions are in the previous chunk.
- The chunk ends on the `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` heading only. Its `CAP_ID`, `CAP_VER`, and `NEXT_PTR` shift/mask definitions begin after line 26936.
- Many fields are generated from PCIe architectural registers. Widths differ between 16-bit config-space fields and 32-bit internal registers, so consumers must use the correct access width and register address source.
- Several control/status families repeat across PFs, VFs, and functions. Off-by-one selection between `F*`, `PF*`, and `VF*` macros would compile cleanly but touch the wrong field.
- Some names include source spelling such as `OVERIDE`; downstream code must match the generated spelling exactly.
- Masks are already shifted. Treating a mask as an unshifted field width, or shifting a value without applying the matching mask, can corrupt adjacent fields.
- Reserved fields in PCI capability registers are present as full-width masks in some groups. Writing reserved bits may be unsafe unless the hardware programming guide explicitly allows it.

## Unresolved Cross-Chunk References

- Previous chunk: complete `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` context is needed for the line-24536 opening masks.
- Next chunk: `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` field macros and subsequent AER registers are needed to complete the PCIe AER capability block.
- External generated headers: register offsets, base addresses, and access-path definitions are not visible in this chunk.
- Driver call sites: no users are present here, so actual runtime meaning depends on later code that reads/writes these macros.


### chunk_9d3b7b037df6_0012 lines 26937-29380

# Chunk Research: chunk_9d3b7b037df6_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 26937-29380

## Scope

This chunk is part of a generated AMD NBIO 7.4 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, allocations, or runtime side effects in this line range.

The exported API surface is the standard generated register-field convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are intended to be paired with register-address macros from `nbio_7_4_offset.h` and consumed by AMDGPU power-management, PCIe, NBIO, and virtualization code that reads or writes PCI configuration/MMIO register fields.

## Major Register Groups

### EPF0 PCIe AER and Error Reporting, lines 26937-27118

The chunk starts with the complete field set for `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; its comment appears immediately before the chunk at line 26936. This is followed by PCIe Advanced Error Reporting and logging registers for endpoint function 0:

- `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY` define status, mask, and severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, and TLP prefix blocked errors.
- `PCIE_CORR_ERR_STATUS` and `PCIE_CORR_ERR_MASK` define correctable-error status/masking for receiver, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal, internal, and header-log overflow conditions.
- `PCIE_ADV_ERR_CAP_CNTL` exposes first-error pointer and ECRC generation/check capabilities and enables, multi-header recording, TLP prefix logging, and completion-timeout logging capability.
- `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3` and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3` provide full-width logged TLP header/prefix fields.

### EPF0 Resizable BAR, Power, DPA, and Secondary PCIe Capabilities, lines 27119-27459

This section defines extended capability-list headers and capability/control fields for several PCIe features:

- `PCIE_BAR_ENH_CAP_LIST` plus `PCIE_BAR1_CAP/CNTL` through `PCIE_BAR6_CAP/CNTL` describe resizable BAR support and selected BAR sizes for function 0.
- `PCIE_PWR_BUDGET_ENH_CAP_LIST`, `PCIE_PWR_BUDGET_DATA_SELECT`, `PCIE_PWR_BUDGET_DATA`, and `PCIE_PWR_BUDGET_CAP` expose PCIe power-budget capability fields such as power rail, type, base/scale, PM substate, and system allocation support.
- `PCIE_DPA_ENH_CAP_LIST`, `PCIE_DPA_CAP`, `PCIE_DPA_LATENCY_INDICATOR`, `PCIE_DPA_STATUS`, `PCIE_DPA_CNTL`, and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7` define dynamic power allocation capability, latency/status/control, and substate allocation bytes.
- `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, and `PCIE_LANE_ERROR_STATUS` cover link-equalization control and per-lane error state.
- `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL` provide downstream/upstream transmitter preset and preset-hint fields for each PCIe lane.

### EPF0 ACS, ATS, PRI, PASID, Multicast, LTR, ARI, SR-IOV, and TPH, lines 27460-27754

The next block maps a broad set of PCIe extended capabilities for function 0:

- ACS capability/control registers expose source validation, translation blocking, P2P request/completion redirect, upstream forwarding, direct translation, egress control, and Enhanced Control features.
- ATS, Page Request Interface, and PASID registers define capability, enable, status, capacity, and allocation fields for address translation and process-address-space tagging.
- Multicast capability/control and address/receive/block registers cover MC function group, ECRC regeneration, number of groups, enable, base address, receive vectors, and blocking vectors.
- LTR and ARI capability/control registers describe latency tolerance reporting and alternative routing-ID interpretation support.
- SR-IOV capability/control/status and configuration registers expose VF enable/migration, VF counts, VF offset/stride/device ID, page sizes, VF BARs, and migration-state array offset fields.
- TPH requester capability/control registers expose ST mode support, interrupt-vector mode, device-specific mode, and ST table location/size fields.

### EPF0 Data Link, 16GT, Lane Margining, VF Resizable BAR, and GPUIOV Vendor-Specific Registers, lines 27755-28782

This section continues function 0 with newer PCIe and AMD vendor-specific virtualization state:

- Data Link Feature capability/status and PHY 16GT capability/control/status registers expose local/remote data-link feature support, scaled flow-control, de-emphasis, equalization, lane activity, and local/RTM parity mismatch fields.
- `LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT` expose 16GT per-lane downstream/upstream equalization preset fields.
- Margining capability/status plus `LANE_0_MARGINING_LANE_CNTL/STATUS` through `LANE_15_MARGINING_LANE_CNTL/STATUS` expose margining commands, payloads, ready/status bits, error counts, sample reports, and timing/voltage capability indicators per lane.
- VF resizable BAR capability/control registers mirror BAR1 through BAR6 sizing controls for virtual functions.
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV` define the AMD GPU IOV vendor-specific capability header.
- GPUIOV shadow, interrupt enable/status, reset, hypervisor/VM mailbox, context, total framebuffer, offset, P2P-over-XGMI, and per-VF framebuffer registers expose virtualization control and reporting state. The per-VF framebuffer range covers `VF0_FB` through `VF30_FB`; each has start and size fields.
- GPUIOV scheduler data words expose full-width `DW*` fields for UVD, VCE, GFX, and UVD1 scheduler blocks.

### EPF1 PCI Configuration Header and Standard Capabilities, lines 28783-29280

Line 28783 starts a new generated address-block comment for `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, switching from endpoint function 0 to endpoint function 1. The chunk then maps function 1 PCI configuration space:

- Vendor/device ID, command, status, revision, class code, cache-line, latency, header, BIST, BAR1 through BAR6, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency fields.
- Vendor capability and adapter ID write registers.
- Power-management capability, status, and control fields including PME support/status/enable, D-state, data select/scale, B2/B3 support, and soft reset.
- PCIe capability-list and core PCIe capability fields: device/port type, slot implemented, interrupt message number, device capability/control/status, link capability/control/status, and second-generation device/link capability/control/status fields.
- MSI, MSI-X, message address/data/mask/pending, table, and PBA registers.

### EPF1 Vendor-Specific and Virtual Channel Capabilities, lines 29281-29380

The chunk ends inside EPF1 PCIe Virtual Channel state:

- EPF1 vendor-specific enhanced capability header and VSEC header fields define capability ID/version/next pointer, VSEC ID/revision/length, and two scratch registers.
- `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_CAP_REG1`, `PCIE_PORT_VC_CAP_REG2`, `PCIE_PORT_VC_CNTL`, and `PCIE_PORT_VC_STATUS` define VC capability counts, reference clock, arbiter table entry size/offset/capability, load/select controls, and arbiter table status.
- `PCIE_VC0_RESOURCE_CAP/CNTL/STATUS` and `PCIE_VC1_RESOURCE_CAP/CNTL` define per-VC port arbitration capability, snoop rejection, max time slots, table offset, TC-to-VC mapping, load/select controls, VC ID, and VC enable.
- The final visible line is only `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS__PORT_ARB_TABLE_STATUS__SHIFT`; the matching `VC_NEGOTIATION_PENDING` shift and both masks continue after this chunk.

## Control Flow and State

There is no executable control flow in this chunk. All behavior is external: compiled driver code includes this header and uses these numeric constants with register access helpers.

The represented state is hardware register state:

- PCIe link and capability state: AER, resizable BARs, power budgeting, DPA, link equalization, data-link features, PHY 16GT state, lane margining, LTR, ARI, ATS, PRI, PASID, multicast, TPH, MSI/MSI-X, and virtual channels.
- Virtualization state: SR-IOV VF counts/BARs/page sizes, GPUIOV interrupt/reset/mailbox/context/framebuffer/scheduler registers, and per-VF framebuffer apertures.
- Status/error state: uncorrectable/correctable errors, lane errors, parity mismatch, margining results, PM/PCIe device/link status, SR-IOV status, and VC negotiation/status bits.
- Configuration/control state: command/status controls, PCIe device/link controls, BAR sizing, ACS/ATS/PASID/PRI enables, SR-IOV enables, interrupt masks, GPUIOV interrupt enables/reset, and VC arbitration/resource controls.

## Dependencies

- The header depends only on the C preprocessor and the outer include guard defined elsewhere in `nbio_7_4_sh_mask.h`.
- The constants are designed to be used with matching address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; for example, GPUIOV and EPF1 VC registers have corresponding `cfgBIF_CFG_*` address macros there.
- Visible include consumers include `amdgpu/nbio_v7_4.c`, SMU power-play tables such as `pm/swsmu/smu11/arcturus_ppt.c`, `pm/swsmu/smu13/aldebaran_ppt.c`, `pm/swsmu/smu13/smu_v13_0_6_ppt.c`, and legacy powerplay code such as `pm/powerplay/hwmgr/vega20_inc.h` and `vega20_hwmgr.c`.
- Runtime interpretation depends on AMDGPU register access macros and PCIe/NBIO hardware semantics outside this generated mask header. This file encodes bit locations only; it does not encode access type, reset value, write-one-to-clear behavior, privilege level, or sequencing rules.

## Risks

- This is generated hardware contract data. A typo in a shift or mask can compile cleanly while corrupting PCIe, SR-IOV, GPUIOV, or VC register programming at runtime.
- Several masks use high-bit values such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should keep using existing unsigned 32-bit register idioms to avoid signedness or width surprises.
- Status, capability, and control registers all share the same macro style. Call sites must know whether fields are read-only, sticky, write-one-to-clear, firmware-owned, hypervisor-owned, or guest-visible from hardware documentation and surrounding driver logic.
- The GPUIOV and SR-IOV fields affect virtualization boundaries, VF memory apertures, mailbox communication, reset, interrupt delivery, and scheduling metadata. Incorrect writes can break host/guest isolation or VF provisioning.
- PCIe link training, 16GT, lane margining, AER, and VC controls can affect link stability and error reporting. These fields should not be modified outside established NBIO/PCIe sequencing.
- The chunk boundary splits register definitions at both ends, so tools analyzing only this range must not infer that the visible starting and ending registers are complete.

## Unresolved Cross-Chunk References

- The `//BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment is immediately before the chunk at line 26936; this chunk begins with that register's shift/mask macros.
- Earlier EPF0 PCIe capability state, including device serial number capability and data words, is immediately before this range and provides context for the AER capability sequence.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` continues after line 29380 with the `VC_NEGOTIATION_PENDING` shift plus the masks for both visible status fields.
- After this chunk, EPF1 continues into device serial number and AER capability definitions that mirror the EPF0 sequence.
- The file-level include guard, generation metadata, prior NBIO register blocks, and later NBIO register blocks are outside this chunk.
- Register addresses are outside this file in `nbio_7_4_offset.h`; default/reset values, where present, are in separate generated default headers or hardware documentation.


### chunk_fd230343ca4d_0013 lines 29381-31815

# Chunk Research: chunk_fd230343ca4d_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 29381-31815

## Scope

This chunk is a generated AMD NBIO 7.4 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for PCI/PCIe configuration-space fields. There are no functions, structs, calls, branches, loops, allocations, locks, or direct register reads/writes in this range.

The range starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS`, covers the remaining `BIF_CFG_DEV0_EPF1_0` physical-function PCIe capability and GPUIOV vendor-specific register fields, then crosses an address-block marker at line 31244 into `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`. The final section begins the `BIF_CFG_DEV0_EPF0_VF0_0` virtual-function configuration space and ends inside `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS`.

## Exported APIs and Macro Families

- The public API is the macro namespace. Each field is represented as a pair such as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields whose hardware names already include `MASK` generate names such as `*_MASK_MASK`.
- `BIF_CFG_DEV0_EPF1_0` tail macros include VC1 resource status, device serial number capability/data, PCIe Advanced Error Reporting capability/status/mask/severity/header logs/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power-budgeting, Dynamic Power Allocation, secondary PCIe/link-control, lane error/equalization, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/equalization, lane margining, VF resizable BAR, and GPUIOV vendor-specific registers.
- The GPUIOV vendor-specific region exposes VSEC header fields, SR-IOV shadow mode, interrupt enable/status bits for GFX/UVD/UVD1/VCE command completion, self recovery, FLR-needed, VM-busy transitions, and HVVM mailbox events. It also exposes reset control, mailbox payload/control fields, context/FB totals and offsets, P2P-over-XGMI enable, VF0-VF30 frame-buffer size/offset allocation fields, and scheduler data words for UVD, VCE, GFX, and UVD1 engines.
- The `BIF_CFG_DEV0_EPF0_VF0_0` virtual-function block starts with standard PCI configuration fields: vendor/device ID, command/status, revision/class/interface, cache-line/latency/header/BIST, BAR1-BAR6, adapter/ROM/capability pointer, interrupt line/pin, PCIe capability list/header, device/link capability/control/status, PCIe capability 2 registers, MSI/MSI-X structures, vendor-specific capability/header/scratch registers, and early AER uncorrectable/correctable error fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The hardware programming model is implied by the field names and by the pairing of these masks with companion offset headers:

- Driver code can compose or extract config-space values by shifting field values by `__SHIFT` and masking with `_MASK`.
- Error-reporting fields imply read/modify/write and status-handling flows around AER: uncorrectable status, masks, severity selection, correctable status/masks, header logs, and TLP prefix logs.
- PCIe capability fields imply setup and discovery flows for BAR sizing/enabling, link control, lane equalization/margining, SR-IOV VF counts/strides/BARs, ATS/PRI/PASID, ACS isolation, multicast routing, LTR, TPH, DPA, and 16GT link features.
- GPUIOV fields imply PF-side virtualization management flows: enable or observe per-engine virtualization interrupts, exchange HVVM mailbox state with VFs, reset GPUIOV state, allocate per-VF framebuffer regions, and expose engine scheduling descriptors.
- VF0 config fields imply guest/VF-facing PCI configuration behavior: enabling memory/bus-master/interrupt behavior, programming BARs, observing link/device status, configuring MSI/MSI-X, and reporting AER conditions.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- PCIe AER state for EPF1 and VF0: data-link, poisoned/surprise-down, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic-op egress blocking, TLP-prefix blocking, correctable replay/DLLP/TLP/advisory statuses, masks, severities, and logs.
- PCIe capability/configuration state: serial numbers, enhanced capability list IDs/versions/next pointers, BAR capability/control, power budgeting, dynamic power allocation, link control/status, lane equalization, lane margining, ACS/ATS/PRI/PASID/multicast/LTR/ARI/SR-IOV/TPH/DLF/16GT capabilities.
- GPUIOV virtualization state: SR-IOV shadow control, interrupt enable/status, reset control, HVVM mailbox transaction/receive-valid bits for VF0-VF30, mailbox payload fields, function context and framebuffer allocation size/offset fields, P2P-over-XGMI enable, and engine scheduler dwords.
- VF0 PCI configuration state: command/status bits, class/revision identity, BARs, interrupt routing, PCIe device/link caps and controls, completion-timeout/ARI/atomic/IDO/LTR/OBFF controls, MSI/MSI-X address/data/mask/pending/table/PBA fields, vendor scratch fields, and AER fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register naming convention. It must be paired with companion NBIO 7.4 offset/base-index headers that define the actual configuration-space register addresses for the `BIF_CFG_DEV0_EPF1_0` and `BIF_CFG_DEV0_EPF0_VF0_0` registers.

Expected consumers are AMDGPU NBIO, PCIe, SR-IOV, virtualization, and register-access helpers that combine register offsets with these masks and shifts. This chunk does not define reset defaults, allowed enumerated values, access permissions, write-one-to-clear behavior, lock/power sequencing, polling timeouts, or whether a field is PF-only, VF-visible, read-only, write-only, sticky, or side-effecting.

## Risks

- The chunk starts mid-register. `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` has only one shift and the two masks visible here; its comment and first shift are in the previous chunk.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` includes only the first six `__SHIFT` definitions through `ADVISORY_NONFATAL_ERR_STATUS`; remaining shifts and masks continue in the next chunk.
- The address-block transition at line 31244 is semantically important. Treating all macros as one PF register window would mix EPF1 physical-function and EPF0 VF0 configuration-space layouts.
- These constants directly control MMIO/config-space bit placement. Incorrect masks or shifts can corrupt adjacent fields, including link control, SR-IOV VF counts, BAR sizing, AER masks/severities, GPUIOV mailbox state, and VF-visible command/status bits.
- Many fields are status, interrupt, reset, mask, severity, pending, or mailbox handshake bits adjacent to configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack/reset semantics that are not expressed in this header.
- Repeated per-lane and per-VF families invite indexing mistakes: lane 0-15 equalization/margining blocks, VF0-VF30 framebuffer/mailbox bits, BAR1-BAR6 capability/control blocks, and multiple engine scheduler dword ranges are structurally similar but not all have identical field widths.
- High-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL` are `L`-suffixed constants. Downstream code should treat them as unsigned register bitfields to avoid signedness surprises.

## Unresolved Cross-Chunk References

- Lines before 29381 are required to reconstruct the full `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` block and earlier EPF1 PCIe capability context.
- Lines after 31815 are required to complete `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` and continue the VF0 AER/configuration-space macros.
- Companion NBIO 7.4 offset/base-index headers are required to bind these masks and shifts to actual config-space offsets and addressing domains.
- Driver source outside this generated header is required to determine valid values, reset defaults, PF/VF access rules, mailbox protocols, SR-IOV sequencing, AER clear semantics, interrupt handling, link training/equalization policy, and whether fields are consumed directly or through generated register tables.


### chunk_68476c1634c2_0014 lines 31816-34252

# Chunk Research: chunk_68476c1634c2_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 31816-34252

## Scope

This chunk is a generated bitfield shift/mask slice for NBIO 7.4 PCIe configuration-space registers under `BIF_CFG_DEV0_EPF0`. It starts inside the `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` definitions, contains the end of the VF0 advanced error reporting and ATS/ARI capability fields, then covers complete generated field definitions for VF1, VF2, and VF3, and ends in the middle of VF4 `DEVICE_CAP2`.

The range is data-only C preprocessor content. It contains no functions, structs, enums, executable statements, or include-guard changes. Its visible API consists of `#define` constants for field shifts and masks. There are 2,140 visible `#define` lines in the requested range: 94 for the tail of VF0, 602 each for VF1/VF2/VF3, and 240 for the beginning of VF4.

Visible address-block markers introduce:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` at line 31928.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` at line 32612.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` at line 33296.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` at line 33980.

## APIs And Data Defined

- Each macro follows the generated convention `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` or `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give the bit offset of a field within a PCI config register. `*_MASK` constants give the bit mask for extracting or updating that field.
- VF1, VF2, and VF3 each expose the same 602-definition PCI config-space field surface. VF4 begins the same pattern but only reaches `DEVICE_CAP2` shift definitions before the chunk boundary.
- Basic PCI header fields include vendor/device IDs, command/status, revision and class code bytes, cache-line and latency registers, header/BIST fields, six BAR-style `BASE_ADDR_*` registers, subsystem adapter ID, ROM base, capability pointer, and interrupt line/pin.
- PCIe capability fields cover capability-list headers, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot-capability/status placeholders.
- Interrupt capability fields cover MSI and MSI-X headers/control registers, MSI message address/data/mask/pending fields, MSI-X table and PBA BAR/offset fields, plus enable/mask/table-size state.
- Vendor-specific and AER extended capability fields cover enhanced capability headers, vendor-specific payload registers, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, TLP prefix logs, ATS, and ARI.
- AER uncorrectable fields include data link protocol, surprise down, poisoned TLP, flow-control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, and TLP prefix blocked fields.
- AER correctable fields include receiver error, bad TLP, bad DLLP, replay rollover, replay timeout, advisory non-fatal, correctable internal error, and header-log overflow fields.
- ATS fields include enhanced capability list fields, invalidate queue depth, page-aligned request, global invalidate support, STU, and ATC enable. ARI fields include enhanced capability list fields, MFVC/ACS function-group capability or enable bits, next function number, and function group.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed by AMDGPU/NBIO register access code and generated register-table macros at compile time.

The typical consumer flow is:

1. A source file includes the NBIO 7.4 register offset header and this matching shift/mask header.
2. Token-pasting macros select a symbolic register field such as `BIF_CFG_DEV0_EPF0_VF2_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
3. Driver code reads a hardware register or PCI configuration register, applies the mask and shift to extract or update a field, and writes the value back when the register is writable.
4. For status/error registers, consumers may inspect or clear bits according to PCIe and ASIC-specific semantics outside this header.

This chunk therefore affects control flow indirectly: incorrect masks or shifts can make later code branch on the wrong PCIe capability, error, link, MSI, ATS, or ARI state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware-visible state for virtual functions VF0 through VF4 of device 0, endpoint function 0.
- Consumer-visible state includes PCI command enables, PCI status/error flags, BAR values, subsystem IDs, capability-chain pointers, interrupt capability state, PCIe device/link capability and control state, AER status and masks, header/prefix logs, ATS configuration, and ARI configuration.
- The VF1/VF2/VF3 groups are structurally parallel. Consumers can use the same field names with only the VF number changed, but each macro name targets a distinct VF namespace.
- VF0 and VF4 are partial in this chunk. VF0 state visible here is only the tail of AER corrected error status/mask/control/logging plus ATS/ARI. VF4 state visible here is the start of conventional PCI and PCIe capability fields through the `DEVICE_CAP2` shift side.

## Dependencies

- The matching offset definitions for these registers are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; this chunk only supplies field layout, not register addresses.
- Consumers normally depend on AMDGPU register helpers and macro layers that combine offsets, masks, and shifts, such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, and PCI/NBIO access wrappers in the surrounding driver.
- The bit meanings align with PCI/PCIe configuration-space concepts, including PCI command/status, PCIe capability, MSI/MSI-X, AER, ATS, and ARI. This header encodes the ASIC-specific macro names and masks rather than implementing the protocol.
- Adjacent generated chunks define the parts of VF0 before line 31816 and VF4 after line 34252. Complete per-VF reasoning requires those neighboring ranges.
- Because this is a generated ASIC register header, the ultimate dependency is the AMD register database or generation pipeline that produced the macro names and bit layouts.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A wrong mask or shift can silently make the driver read, test, clear, or set the wrong hardware bit.
- Macro names are part of the API. Token-pasting users require the VF number, register name, field name, and suffix spelling to remain exact.
- VF1, VF2, and VF3 are expected to stay layout-identical in this chunk. Accidental divergence among these repeated blocks would compile but could make one VF behave differently from its siblings.
- Some fields are multi-bit ranges, such as `DEVSEL_TIMING`, payload sizes, read request sizes, link width/speed, port number, table size, BIR/table offsets, capability IDs, and next pointers. Consumers must apply both mask and shift, not treat every mask as a boolean.
- Error status, error mask, and error severity registers have deliberately similar field names but different semantics. A caller must not substitute `*_STATUS_MASK`, `*_MASK_MASK`, and `*_SEVERITY_MASK` macros interchangeably just because their bit positions often match.
- The chunk boundary splits logical registers. Line 31816 begins after earlier VF0 `PCIE_CORR_ERR_STATUS` shift definitions, and line 34252 stops after the last visible VF4 `DEVICE_CAP2` shift definition while the corresponding `DEVICE_CAP2` mask definitions are in the next chunk.
- Manual edits are high risk because this is repetitive generated content. Formatting-only or regeneration changes should preserve the comment/register grouping because it is the easiest local way to audit repeated VF blocks.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` is before this range. The current chunk starts at `CORR_INT_ERR_STATUS__SHIFT` and `HDR_LOG_OVFL_STATUS__SHIFT`, so the earlier shifts for receiver, bad TLP/DLLP, replay, timeout, and advisory non-fatal status are cross-chunk.
- VF0 conventional PCI, MSI/MSI-X, vendor-specific, and uncorrectable AER fields are outside this range, as are the preceding parts of VF0 AER severity.
- VF4 `DEVICE_CAP2` masks and all later VF4 registers after `DEVICE_CAP2` are outside this chunk, including `DEVICE_CNTL2`, link/slot/MSI/MSI-X/vendor-specific/AER/ATS/ARI fields.
- Any VF5 or later generated address blocks, if present in the file, are beyond this requested line range.
- The offset header, base-address mapping, actual NBIO register access call sites, and tests or hardware validation coverage are not visible in this chunk.


### chunk_d0316c4fedc4_0015 lines 34253-36678

# Chunk Research: chunk_d0316c4fedc4_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 34253-36678

## Scope

This chunk is a generated-style AMD NBIO 7.4 register bitfield mask header slice. It contains C preprocessor constants only: register field `__SHIFT` definitions and matching terminal `_MASK` definitions grouped by generated `//BIF_CFG_*` register comments. There are no functions, structs, enums, variables, branches, loops, or direct register reads/writes in this line range.

The slice covers 2,426 source lines, including 2,138 `#define` lines: 1,061 `__SHIFT` constants and 1,077 terminal `_MASK` constants. It starts in the middle of `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2` after that register's shift definitions, completes the rest of the `VF4_0` PCIe virtual-function capability block, then covers complete generated blocks for `VF5_0` and `VF6_0`, and ends inside `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST`.

## APIs And Macro Surface

The exported API is a flat preprocessor namespace. The visible macro names follow:

- `BIF_CFG_DEV0_EPF0_VF4_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF4_0_<REGISTER>__<FIELD>_MASK` for the tail of virtual function 4.
- `BIF_CFG_DEV0_EPF0_VF5_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF5_0_<REGISTER>__<FIELD>_MASK` for a full virtual function 5 PCI/PCIe configuration surface.
- `BIF_CFG_DEV0_EPF0_VF6_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF6_0_<REGISTER>__<FIELD>_MASK` for a full virtual function 6 PCI/PCIe configuration surface.
- `BIF_CFG_DEV0_EPF0_VF7_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF7_0_<REGISTER>__<FIELD>_MASK` for virtual function 7 through the start of its ATS enhanced capability list.

The `VF4_0` portion begins with the mask half of `DEVICE_CAP2`, then defines `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, slot 2 placeholders, MSI/MSI-X registers, vendor-specific enhanced capability fields, Advanced Error Reporting fields, header/TLP-prefix logs, ATS capability/control, and ARI capability/control. Its major anchors include `LINK_STATUS2` at line 34327, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` at line 34439, `PCIE_ATS_ENH_CAP_LIST` at line 34622, and `PCIE_ARI_CNTL` at line 34655.

The `VF5_0` and `VF6_0` portions repeat a full PCI configuration and PCIe capability model. They include vendor/device IDs, command/status, revision and class-code fields, cache/latency/header/BIST fields, BARs 1-6, adapter ID, ROM base, capability pointer, interrupt line/pin, PCIe capability list and capability registers, device/link capability-control-status registers, device/link/slot 2 registers, MSI/MSI-X tables and masks, vendor-specific capability data, AER status/mask/severity/control/logging fields, ATS, and ARI. `VF5_0` starts at line 34665 and its `DEVICE_CAP2` starts at line 34918; `VF6_0` starts at line 35349 and its `DEVICE_CAP2` starts at line 35602.

The `VF7_0` portion starts at line 36033 and proceeds through the same generated PCI and PCIe groups up to `PCIE_ATS_ENH_CAP_LIST`. The chunk ends at line 36678 after `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST__CAP_ID_MASK`; the `CAP_VER_MASK`, `NEXT_PTR_MASK`, and subsequent ATS/ARI groups continue in the next chunk.

## Control Flow

There is no runtime control flow in this chunk. Its operational behavior is compile-time macro substitution. External AMDGPU code can combine a register value with a visible `_MASK` constant and the matching `__SHIFT` constant to extract, test, or update a field.

The generated layout is regular:

1. A `//BIF_CFG_*` comment names the register.
2. The register's field `__SHIFT` macros are emitted in bit-position order.
3. The matching field `_MASK` macros follow in the same field order.
4. The next `//BIF_CFG_*` comment starts a new register group.

Any runtime sequencing is implied by the hardware domains represented here, not implemented here. Call sites outside this header may use these macros while configuring PCI command bits, BAR apertures, PCIe device/link control, MSI/MSI-X interrupt delivery, AER error reporting, ATS translation caching, ARI function routing, or status/log extraction.

## State And Data Semantics

This header owns no mutable software state. The state described by these constants lives in NBIO PCI/PCIe configuration registers for AMD GPU SR-IOV-style virtual functions under `DEV0_EPF0`.

Important visible state domains include:

- Basic PCI identity and command/status state for `VF5_0`, `VF6_0`, and `VF7_0`: vendor/device IDs, class/revision fields, command enables, parity/SERR behavior, interrupt disable, and status bits.
- PCI BAR and adapter identity state: six base-address register fields, adapter ID, ROM base address, capability pointer, and interrupt line/pin fields.
- PCIe device and link state: max payload, max read request, relaxed ordering, no-snoop, FLR initiation, link speed/width, link retraining, common clock, bandwidth notifications, link status, and 8 GT/s link-equalization status in the `*_LINK_STATUS2` groups.
- Extended PCIe feature state: completion-timeout support/control, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, OBFF, ten-bit tags, TLP-prefix controls, and emergency power reduction fields in `DEVICE_CAP2` and `DEVICE_CNTL2`.
- Interrupt state: MSI capability/control, message address/data, per-vector mask/pending fields, MSI-X table/PBA descriptors, and MSI-X function mask/enable bits.
- Vendor-specific and capability-chain metadata: enhanced capability IDs, capability versions, `NEXT_PTR` fields, vendor-specific header/data, ATS enhanced capability metadata/capability/control, and ARI enhanced capability/capability/control fields.
- AER state: uncorrectable error status/mask/severity for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast-blocked TLP, atomic-op egress blocked, and TLP-prefix blocked errors; correctable error status/mask fields; AER control bits; captured TLP header logs; and TLP prefix logs.

The constants do not encode access mode, reset value, write-one-to-clear behavior, reserved-bit preservation rules, legal enumerations, or required programming order. Those semantics must be resolved from the matching register address headers, generated register documentation, hardware manuals, and AMDGPU call sites.

## Dependencies

The direct language dependency is only the C preprocessor. These constants become useful when paired with:

- The matching NBIO 7.4 register address header that defines offsets or indexed addresses for the `BIF_CFG_DEV0_EPF0_VF*_0_*` registers.
- AMDGPU register access helpers and generic bitfield helper idioms such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32`, `WREG32`, or equivalent local macros.
- PCI/PCIe architectural semantics for configuration space, capabilities, MSI/MSI-X, Advanced Error Reporting, ATS, ARI, link training/status, and SR-IOV virtual-function layout.
- Neighboring chunks of this generated header, because this slice begins and ends in the middle of register groups and sits inside a much larger repeated virtual-function macro sequence.

## Risks

- The chunk starts mid-register. Lines immediately before 34253 contain the `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2` comment and all of that register's shift definitions, so this slice alone shows only the mask half of `DEVICE_CAP2`.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST` continues after line 36678 with `CAP_VER_MASK`, `NEXT_PTR_MASK`, and then later ATS capability/control and ARI groups.
- The virtual-function blocks are highly repetitive. A call site can compile while accidentally mixing a `VF5_0`, `VF6_0`, or `VF7_0` mask with a different VF register address because these are untyped C macros.
- Status, mask, and severity names are adjacent in the AER macro namespace. Confusing `*_ERR_STATUS`, `*_ERR_MASK`, and `*_ERR_SEVERITY` fields can change whether errors are observed, masked, cleared, or classified.
- Some field names themselves end in `MASK`, producing macro names such as `...ERR_MASK__..._MASK`. String-based tooling that counts or transforms masks by substring can overcount or rewrite the wrong token unless it checks terminal macro suffixes.
- The macros expose raw bit positions only. Write paths must preserve reserved bits and must follow hardware sequencing for FLR, link controls, MSI/MSI-X enablement, ATS enablement, ARI forwarding, and AER status clearing.
- Capability-list `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields are layout metadata in normal PCIe capability structures. Treating them as ordinary writable control fields would be unsafe unless a hardware-specific path explicitly allows it.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIF_CFG_DEV0_EPF0_VF4_0_DEVICE_CAP2`, including its register comment and shift macros, is above line 34253.
- Earlier chunks are needed to see the full start of the `VF4_0` PCI/PCIe configuration surface and to compare it against the complete `VF5_0` and `VF6_0` repetitions in this slice.
- Next chunk: the remainder of `BIF_CFG_DEV0_EPF0_VF7_0_PCIE_ATS_ENH_CAP_LIST`, plus `VF7_0` ATS capability/control, ARI capability/control, and any later virtual-function register blocks continue after line 36678.
- Register offset/address definitions are outside this `*_sh_mask.h` chunk, so this report cannot map these field macros to concrete MMIO/config-space addresses.
- Runtime users are outside this chunk. Any real control flow for PCIe setup, VF initialization, AER handling, MSI/MSI-X setup, ATS/ARI enablement, or link-status interpretation must be resolved in AMDGPU NBIO/PCIe source files and the matching generated address headers.


### chunk_1fa9a1b6bea5_0016 lines 36679-39110

# Chunk Research: chunk_1fa9a1b6bea5_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 36679-39110

## Scope

This chunk is a generated C preprocessor register-field mask slice for NBIO 7.4 BIF PCIe configuration space. It contains no executable functions, structs, enums, or inline helpers. Its exported API surface is the set of `#define` constants named as:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT` and `<REGISTER_NAME>__<FIELD_NAME>_MASK`

The constants describe bit positions and bit masks used by other AMDGPU/NBIO code when packing, unpacking, or testing PCI/PCIe configuration registers for SR-IOV virtual functions. This chunk begins inside the previous VF7 address block, contains complete VF8, VF9, and VF10 field-mask blocks, and ends partway through VF11.

## Address Blocks And Register Families

### VF7 Tail: ATS and ARI Completion

Lines 36679-36713 finish the `BIF_CFG_DEV0_EPF0_VF7_0` block that started before this chunk. The visible registers are:

- `PCIE_ATS_ENH_CAP_LIST` tail masks for `CAP_VER` and `NEXT_PTR`.
- `PCIE_ATS_CAP` fields: invalidate queue depth, page-aligned request support, and global invalidate support.
- `PCIE_ATS_CNTL` fields: STU and ATC enable.
- `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` fields: enhanced capability metadata, MFVC/ACS function-group capability/enables, next function number, and ARI function group.

The chunk does not include the start of the VF7 block or the VF7 base PCIe capability/AER/MSI register definitions, so any full VF7 inventory must merge this with the previous chunk.

### VF8 Complete Block

Lines 36716-37397 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

This block exposes field shifts and masks for `BIF_CFG_DEV0_EPF0_VF8_0_*` registers:

- Standard PCI configuration identity and header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_CAP2`, `SLOT_CNTL2`, and `SLOT_STATUS2`.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_MASK`, 64-bit variants, pending bits, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

Representative control/state fields in this block include `COMMAND` enable bits for I/O, memory, bus mastering, SERR, and interrupt disable; `DEVICE_CNTL` error-reporting and payload/read-request controls; `LINK_CNTL` power-management, retrain, clock, width, and bandwidth interrupt controls; `DEVICE_CNTL2` completion-timeout, ARI forwarding, atomic operation, IDO, LTR, emergency power reduction, 10-bit tag, OBFF, and TLP-prefix blocking controls; and AER status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic op egress blocked, and TLP-prefix blocked events.

### VF9 Complete Block

Lines 37400-38081 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp`

The VF9 block mirrors the VF8 register-family layout with the prefix `BIF_CFG_DEV0_EPF0_VF9_0_*`. It contains the same categories: standard PCI identity/header/BAR fields, PCIe capability and link control/status fields, MSI/MSI-X fields, vendor-specific extended capability fields, AER status/mask/severity/logging fields, and ATS/ARI fields.

The bit layouts are visibly repeated from VF8 for the covered fields. For example, `DEVICE_CNTL2` keeps `CPL_TIMEOUT_VALUE` at bits 3:0, `ARI_FORWARDING_EN` at bit 5, `ATOMICOP_REQUEST_EN` at bit 6, `OBFF_EN` under mask `0x6000L`, and `END_END_TLP_PREFIX_BLOCKING` at bit 15. `LINK_CNTL2` retains target link speed, compliance-entry, autonomous speed disable, selectable deemphasis, transmit margin, modified compliance, compliance SOS, and compliance deemphasis fields. AER uncorrectable status/mask/severity fields retain the bit positions from bits 4, 5, 12-25.

### VF10 Complete Block

Lines 38084-38765 define the complete address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`

The VF10 block mirrors the VF8 and VF9 layout with the prefix `BIF_CFG_DEV0_EPF0_VF10_0_*`. It contains the same standard PCI configuration, PCIe capability, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI field-mask families.

The visible masks and shifts follow the same pattern as VF8/VF9. Notable full-width or offset-bearing fields include BAR and ROM base-address masks at `0xFFFFFFFFL`, MSI low address shifted by 2 with mask `0xFFFFFFFCL`, MSI-X table/PBA BIR fields in bits 2:0 and offset fields under `0xFFFFFFF8L`, PCIe enhanced capability `CAP_ID`/`CAP_VER`/`NEXT_PTR` fields under `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`, and AER header/TLP-prefix log DWORD masks at `0xFFFFFFFFL`.

### VF11 Partial Block

Lines 38768-39110 begin the address block:

`nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`

The chunk includes the VF11 standard PCI configuration fields and the early PCIe capability fields through the first four `LINK_CNTL2` masks:

- Identity/header/BAR fields from `VENDOR_ID` through `INTERRUPT_PIN`.
- PCIe capability fields through `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and the beginning of `LINK_CNTL2`.
- The last in-range define is `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2__SELECTABLE_DEEMPHASIS_MASK`.

The remainder of `VF11_0_LINK_CNTL2` and later VF11 capability families are outside this chunk. Immediately following lines outside this chunk continue with `XMIT_MARGIN_MASK`, `ENTER_MOD_COMPLIANCE_MASK`, `COMPLIANCE_SOS_MASK`, and `COMPLIANCE_DEEMPHASIS_MASK`, then proceed into `LINK_STATUS2` and later sections. A full VF11 analysis requires the next chunk.

## APIs

The API is compile-time macro constants only:

- `*_SHIFT` constants provide the least-significant bit offset for a named register field.
- `*_MASK` constants provide the bit mask for the field in the register value.
- Register names encode the PCI function/VF instance, for example `BIF_CFG_DEV0_EPF0_VF8_0_DEVICE_CNTL2`.
- Field names encode PCI/PCIe concepts directly, such as `BUS_MASTER_EN`, `MAX_PAYLOAD_SIZE`, `CURRENT_LINK_SPEED`, `MSIX_TABLE_OFFSET`, `DLP_ERR_STATUS`, `ATC_ENABLE`, or `ARI_FUNCTION_GROUP`.

There are no accessor functions in this chunk. Consumers are expected to combine these constants with register read/write helpers defined elsewhere, commonly using idioms such as `(value & FIELD_MASK) >> FIELD_SHIFT` or `(field << FIELD_SHIFT) & FIELD_MASK`.

## Control Flow

There is no runtime control flow. The only ordering is declarative:

1. The chunk finishes VF7 ATS/ARI definitions.
2. It declares a complete, repeated register-field map for VF8.
3. It declares the same map for VF9.
4. It declares the same map for VF10.
5. It begins the VF11 map and stops mid-register at `LINK_CNTL2`.

The declarative ordering follows PCI configuration-space organization: standard PCI header fields first, then PCIe capability fields, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI. This ordering matters for generated header review and diffing, but the preprocessor does not impose runtime sequencing.

## State Model

The macros describe hardware register state but do not store state themselves. The visible state categories are:

- Device identity and classification: vendor/device IDs, revision, programming interface, subclass, base class, adapter/subsystem IDs.
- PCI command/status state: access enables, bus-mastering, parity/SERR handling, interrupt disable, readiness, interrupt status, capability-list presence, abort/error flags, and parity detection.
- Resource mapping state: BARs, ROM base address, MSI-X table/PBA BIR and offsets.
- PCIe device/link capabilities and controls: payload sizing, read request sizing, FLR initiation, link speed/width, power-management support/control, retraining, clock configuration, equalization status, compliance mode, de-emphasis, and autonomous link behavior.
- Interrupt state: MSI enable/multiple-message controls, MSI address/data/mask/pending values, MSI-X function mask/enable/table/PBA fields.
- Error-reporting state: AER uncorrectable/correctable status, masking, severity, ECRC generation/checking, first-error pointer, header logs, and TLP-prefix logs.
- Address translation and routing state: ATS queue depth/STU/ATC enable and ARI capability/control fields.

Because these are per-VF definitions, the same logical state shape is replicated under separate `VF8`, `VF9`, `VF10`, and `VF11` macro prefixes. The actual values are read from or written to device configuration registers by code outside this header.

## Dependencies

This chunk depends on standard C preprocessing only. It does not include other headers or reference types/functions directly.

Practical dependencies are external to this chunk:

- Register address definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are expected in companion NBIO 7.4 register offset headers, not in this mask header slice.
- Consumers must know the register access path for AMD NBIO/BIF PCIe configuration space and use these masks against values returned by those accessors.
- Correct interpretation depends on PCI/PCIe, AER, MSI/MSI-X, ATS, and ARI register semantics. The names match those protocol concepts but the protocol behavior is not implemented here.
- Neighbor chunks provide missing context for VF7 before line 36679 and VF11 after line 39110.

## Risks And Review Notes

- The file is generated-looking and highly repetitive. Manual edits are risky because a single copied prefix, field name, shift, or mask typo would silently corrupt bitfield extraction for one VF while leaving other VFs correct.
- The chunk boundary cuts through two logical units: it starts after the VF7 ATS enhanced-capability shifts and ends before all VF11 `LINK_CNTL2` masks are present. Any merged documentation or validation should avoid treating this chunk as a complete VF7 or VF11 inventory.
- Field names ending in `_MASK` appear both as field names and as macro suffixes, for example `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK__SHIFT` and `...__DLP_ERR_MASK_MASK`. This is awkward but intentional in generated register headers; tooling that tokenizes by suffix must distinguish register/field naming from the final `__SHIFT` or `_MASK` role.
- Some masks cover reserved or unused fields, such as `DEVICE_STATUS2__RESERVED_MASK` and slot capability/control/status2 reserved masks. Consumers should avoid assuming reserved masks are writable feature controls.
- Full-width masks use `0xFFFFFFFFL`. On unusual C environments where `long` width differs, this could affect diagnostics or type promotion, although Linux builds target environments where these generated constants are conventional.
- The repeated VF8/VF9/VF10 layouts suggest invariants that can be diff-checked mechanically; however, this chunk alone cannot prove VF0-VF7 or later VF11+ consistency.

## Unresolved Cross-Chunk References

- VF7 is incomplete in this chunk. Its standard PCI/PCIe/MSI/AER definitions and the first fields of `PCIE_ATS_ENH_CAP_LIST` precede line 36679.
- VF11 is incomplete in this chunk. Lines after 39110 continue the remainder of `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2` and likely continue with `LINK_STATUS2`, slot, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions matching prior VF blocks.
- The register address macros corresponding to these shift/mask macros are not visible in this file slice; any user of these masks must resolve register offsets from companion headers or other chunks.
- No runtime call sites are visible here, so specific AMDGPU code paths that read/write these fields cannot be identified from this chunk alone.


### chunk_df65da8ba316_0017 lines 39111-41540

# Chunk Research: chunk_df65da8ba316_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 39111-41540

## Scope

This chunk is a middle slice of the generated NBIO 7.4 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in PCIe configuration-space registers for SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0`.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2` field list, then covers the rest of VF11's visible PCIe capability and extended capability fields. It includes complete address blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`, `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`, and `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`, and ends near the start of `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` after the first few `VF15_0_STATUS` shift definitions.

The content is data-only. There are no functions, structs, enums, inline helpers, branches, loops, storage definitions, or executable statements.

## APIs And Data Defined

- The public API surface is a dense set of `#define` constants named `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`.
- Each `__SHIFT` macro gives the field's bit offset within its register. Each `_MASK` macro gives the field bit mask, usually with an `L` suffix.
- The chunk defines field metadata for VF11, VF12, VF13, VF14, and the beginning of VF15. The complete VF blocks visible here repeat the same PCI/PCIe configuration shape with only the VF number in the macro prefix changing.
- Standard PCI configuration header fields for VF12-VF14 include vendor/device IDs, command and status bits, revision and class-code bytes, cache-line and latency fields, header/BIST fields, BARs, adapter ID, ROM BAR, capability pointer, interrupt line, and interrupt pin.
- PCIe capability fields include capability list header, `PCIE_CAP`, device capabilities/control/status, link capabilities/control/status, device capability/control/status 2, link capability/control/status 2, and slot capability/control/status 2. These expose fields such as payload size, phantom functions, extended tags, error enables, relax/no-snoop controls, link speed/width, ASPM, read completion boundary, retrain link, common clock, link bandwidth management, completion timeout, atomic op controls, LTR/OBFF, equalization, and compliance controls.
- MSI and MSI-X fields include capability list headers, MSI enable and multi-message controls, 64-bit support and per-vector masking capability, MSI address/data/mask/pending registers, MSI-X table size/function mask/enable bits, and table/PBA BIR plus offset fields.
- Vendor-specific capability fields include enhanced capability list header fields, VSEC ID/revision/length, and two scratch registers.
- Advanced Error Reporting fields include enhanced capability list headers, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs. The error fields cover DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic op egress blocked, and TLP prefix blocked conditions.
- ATS and ARI extended capability fields include capability list headers, ATS queue depth/page-aligned/global-invalidate support, ATS STU and ATC enable, ARI MFVC/ACS function group capability and enable bits, next function number, and function group selection.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by other C code at compile time when building register access expressions, field extraction, or register update values.

The usual consuming flow is:

1. A NBIO implementation includes the generated offset and shift/mask headers for `nbio_7_4`.
2. Register access macros identify a register, while token-pasted field helpers identify the matching `__SHIFT` and `_MASK` constants from this file.
3. Callers read a PCIe/NBIO register value, isolate a field with the mask, shift it to or from bit zero, and then optionally write the modified value back.
4. The resulting hardware behavior is determined outside this file by the NBIO, PCIe, SR-IOV, interrupt, or error-handling code that uses the constants.

Because this is a generated field-definition header, a wrong value affects control flow indirectly: consumers may branch on the wrong status bit, enable the wrong control bit, program an invalid capability field, or clear/mask the wrong error source.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state fields in virtual-function PCI configuration and PCIe capability registers.
- Consumer-visible state includes VF command/status enablement, BAR interpretation, capability-list navigation, PCIe device/link configuration, MSI/MSI-X interrupt setup, AER status and masking, TLP header/prefix error logs, ATS translation-cache enablement, and ARI function-group controls.
- Many fields are write-sensitive hardware controls or write-one-to-clear style status bits in PCIe/AER contexts. The header does not encode access permissions, reset values, or side effects; those must come from the hardware specification and consuming code.
- The repeated VF prefixes are semantically significant. A `VF12` mask with the same numeric value as a `VF14` mask still belongs to a different virtual-function configuration aperture when paired with the matching offset macros.

## Dependencies

- This file depends on the generated NBIO 7.4 register naming contract used throughout AMDGPU. Consumers expect exact macro spelling and suffix conventions for token pasting.
- The matching offset header for this IP, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`, supplies register offsets for the `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. This shift/mask header only defines bit layout within those registers.
- Register access code in the AMDGPU NBIO, PCIe, SR-IOV, interrupt, and error-reporting paths supplies the actual MMIO/config-space read-modify-write helpers. This chunk does not identify a concrete helper by itself.
- The bit definitions follow PCI/PCIe capability layouts for common configuration, MSI/MSI-X, AER, ATS, and ARI capabilities, plus AMD/vendor-specific VSEC scratch fields.
- Neighbor chunks are required to recover complete generated groups for VF11 before line 39111 and VF15 after line 41540.

## Risks And Invariants

- Exact generated values are the primary invariant. A one-bit shift or mask drift can silently corrupt PCIe capability programming or status decoding.
- Macro names are part of the API. Token-pasting users require the `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT` and `...__<FIELD>_MASK` spellings to remain exact.
- The chunk starts mid-register: only four `VF11_0_LINK_CNTL2` mask definitions are visible here, while their corresponding shifts and earlier fields are outside the range. A chunk-local completeness check must not report those as malformed without considering the previous chunk.
- The chunk ends mid-register in `VF15_0_STATUS`: only the first status shifts through `MASTER_DATA_PARITY_ERROR__SHIFT` are visible. The remaining shifts and all masks for that register are outside the range.
- VF12, VF13, and VF14 blocks are highly repetitive. Copying a line between blocks without updating the VF number would compile but expose a misleading symbolic API to consumers.
- Repeated numeric masks across VF instances are expected. Duplicate values are not evidence of aliasing bugs because the register instance is encoded in the macro name and in the corresponding offset header.
- Some masks cover reserved or full-register fields such as slot capability/control/status reserved fields and scratch/TLP log payloads. Consumers must avoid treating reserved masks as permission to write arbitrary bits unless the hardware contract allows it.
- AER status, mask, and severity registers share very similar field names and bit positions. Mixing the `STATUS`, `MASK`, and `SEVERITY` macro families can produce code that compiles while changing error reporting behavior.
- Capability-list `NEXT_PTR` and enhanced-capability `NEXT_PTR` fields have different widths and positions. Generic capability walking code must use the matching field macros for normal versus extended capability headers.

## Unresolved Cross-Chunk References

- The beginning of the VF11 `LINK_CNTL2` definition and any prior VF11 registers are outside this chunk. The visible `XMIT_MARGIN`, `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS` masks need the previous chunk for their shift definitions and full context.
- The rest of the VF15 `STATUS` register and the remainder of the VF15 configuration block are outside this chunk.
- Register offsets, base indices, and address-block placement are not present in this shift/mask header slice; they must be resolved from the matching NBIO 7.4 offset header and adjacent generated chunks.
- Access semantics such as read-only, read-write, write-one-to-clear, sticky status, and reset values are not encoded here.
- The actual AMDGPU code paths that use these macros are outside the chunk, so specific runtime call chains for VF PCIe setup, MSI/MSI-X programming, AER handling, ATS, and ARI control remain unresolved.


### chunk_24a516f3dae1_0018 lines 41541-43918

# Chunk Research: chunk_24a516f3dae1_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 41541-43918

## Scope

This chunk is a generated-style AMD NBIO 7.4 register shift/mask header slice. It contains only C preprocessor constants for hardware register bitfields: no functions, structs, enums, variables, executable statements, locking, validation, or direct MMIO access.

The range starts inside `BIF_CFG_DEV0_EPF0_VF15_0_STATUS`, after the first status shift macros, and continues through the rest of the VF15 PCI configuration-space field definitions. It then covers two PCIe address blocks, `nbio_pcie0_pswusp0_pciedir_p` and the beginning of `nbio_pcie0_pciedir`. The chunk ends at `PCIE_PERF_COUNT0_TXCLK`, before the remaining performance counter register families.

The visible content is organized as register comments and `addressBlock` comments followed by paired field macros:

- `REGISTER__FIELD__SHIFT`: least-significant bit position of a field.
- `REGISTER__FIELD_MASK`: mask for the same field, generally as a 32-bit hexadecimal constant with an `L` suffix.

This chunk contains 2,174 visible `#define` lines. Most complete register groups define an equal number of shift and mask macros, while the chunk boundaries split the first `BIF_CFG_DEV0_EPF0_VF15_0_STATUS` group and the later performance counter sequence.

## APIs

The API surface is the exported macro namespace consumed by AMDGPU NBIO/PCIe register helpers. This slice defines constants for three main hardware surfaces.

The first surface is the `BIF_CFG_DEV0_EPF0_VF15_0_*` PCI configuration-space image for virtual function 15. It includes PCI identity/class/header fields, BARs, subsystem IDs, ROM and capability pointers, interrupt line/pin, PCIe capability registers, device/link capability/control/status registers, MSI and MSI-X capability fields, PCIe vendor-specific enhanced capability fields, Advanced Error Reporting fields, ATS fields, and ARI fields. AER-related groups expose uncorrectable and correctable error status/mask/severity bits, header logs, TLP prefix logs, and AER capability/control metadata.

The second surface is `nbio_pcie0_pswusp0_pciedir_p`, using `PCIEP_*`, `PCIE_TX_*`, `PCIE_RX_*`, `PCIE_FC_*`, `PCIE_LC_*`, `PCIE_LINK_MANAGEMENT_*`, and `PSWUSP0_PCIE_*` prefixes. These macros describe port-side PCIe transmit/receive behavior, credit advertisement and initialization, flow control, error injection, SR-IOV private controls, NAK accounting, link control/training/width/speed, lane equalization, link-management interrupts, L1 PM substate controls, lane ordering, BCH/ECC controls, and 8 GT/s or 16 GT/s equalization coefficient forcing.

The third surface begins `nbio_pcie0_pciedir`, with non-port-prefixed `PCIE_*` macros. It includes reserved/scratch registers, NAK counters, general PCIe control/configuration, transaction tracking address/status, bandwidth by unit ID, RX/TX attribute controls, CI and bus controls, additional link-controller state/status registers, last TLP capture registers, I2C expansion/data registers, hidden config decode controls, CLKREQ mapping, physical-layer control/status, RX advisory drop/unsupported-request policy, SDP control/attribute override fields, and the first TXCLK performance counter controls.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and generated:

1. A `//REGISTER_NAME` or `// addressBlock:` comment identifies the next group.
2. Field `__SHIFT` macros define bit offsets.
3. Matching `_MASK` macros define field masks.
4. Related PCIe blocks are emitted in hardware order: VF PCI config-space, port-side PCIe directory, then common PCIe directory.

Runtime control flow exists only in consuming driver code. That code combines the register address definitions from companion headers with these masks and shifts to compose register writes, extract read values, configure PCIe capabilities, route MSI/MSI-X, manage AER/ATS/ARI state, train and monitor PCIe links, inject or count errors, program flow-control credits, tune equalization, and sample performance counters.

## State And Data Effects

The macros create no mutable software state and have no side effects. They describe hardware state layouts that other code can read or program.

The VF15 BIF configuration fields represent PCI config-space state: command/status bits, revision and class IDs, BAR and ROM base values, subsystem IDs, capability chain pointers, PCIe device/link capability and control fields, MSI/MSI-X table/PBA metadata, AER status/mask/severity/logging state, ATS queue/page/alignment enablement, and ARI function-group metadata.

The `pswusp0_pciedir_p` fields represent PCIe port/link state: request enables, poison and completion behavior, requester IDs, transmit overrides, replay and ACK/NAK handling, advertised and initialized credits for posted/non-posted/completion traffic and VC1, receive credit allocation, physical and transaction error injection controls, SR-IOV privilege behavior, link training state-machine controls, width/speed controls, FTS and L1 PM substate timing, retimer/equalization/coefficient controls, link-management interrupt status/masks, and BCH ECC controls.

The `pciedir` fields represent broader PCIe controller state: control and configuration toggles, timeout and ordering policy, transaction tracking, bandwidth counters, requester/completer attribute overrides, CI slave/master behavior, bus filtering, link-controller state/status registers, captured RX/TX TLP payloads, sideband I2C access, hidden config decode gates, CLKREQ mapping, physical error status, packet drop/UR policy, SDP disconnect/TPH/LTR behavior, and TXCLK performance counter select/count fields.

Full-width fields such as BARs, scratch registers, log registers, last-TLP captures, I2C data, and counter registers use `0xFFFFFFFFL` masks and should be treated as payload fields rather than booleans.

## Dependencies

This chunk depends on the rest of the generated AMD ASIC register header set:

- Register address/offset definitions for these names are in companion NBIO 7.4 headers, not in this `_sh_mask.h` chunk.
- File-level include guards, license/generation metadata, and earlier/later macro families are outside this range.
- AMDGPU register helpers or generated field-table code are expected to combine each `__SHIFT` and `_MASK` pair with matching register addresses.
- Hardware interpretation depends on NBIO/PCIe register specifications and the surrounding AMDGPU driver code that supplies legal values, sequencing, polling, timeout, power-state, and access-type rules.
- The `BIF_CFG_DEV0_EPF0_VF15_0_*` macros are part of a repeated VF configuration-space pattern; earlier chunks contain at least VF14 and the start of VF15, and adjacent chunks may contain other functions or virtual functions.

## Risks And Invariants

- The chunk is not self-contained. It starts after several `BIF_CFG_DEV0_EPF0_VF15_0_STATUS` shift definitions and ends before `PCIE_PERF_COUNT1_TXCLK` and later performance counter groups.
- Exact macro spelling is ABI-like for generated driver code. Renaming, deduplicating across similar VF or PCIe blocks, or converting these macros to another representation would break consumers that rely on preprocessor names.
- Shift/mask pairing is critical. A correct mask with a wrong shift, or mixing fields from similarly named `PCIEP_*`, `PCIE_*`, `PSWUSP0_PCIE_*`, and `BIF_CFG_*` groups, will compile but program the wrong hardware bits.
- Many fields are status, mask, clear, severity, or enable bits for PCIe errors and link-management events. Callers must preserve hardware access semantics such as read-only status, write-one-to-clear, mask-on-write, and severity programming, none of which is encoded by the macro names alone.
- Link training, width, speed, equalization, retimer presence, and coefficient-forcing fields are timing-sensitive and hardware-state-sensitive. Incorrect values can destabilize PCIe link bring-up or recovery.
- Error injection fields are intentionally dangerous. Using the physical or transaction error-injection masks outside controlled test paths can create artificial PCIe faults.
- Repeated credit and flow-control groups distinguish posted, non-posted, completion, and VC1 traffic. Cross-using a mask between these groups may break flow control without a compile-time signal.
- Several fields encode multi-bit values rather than booleans, including payload size, read request size, link speed/width, credits, equalization coefficients, retimer presence, requester IDs, and attribute overrides.
- The `L` suffix and 32-bit hexadecimal widths are part of the generated Linux C style and should be preserved to avoid type and sign-extension surprises in low-level register expressions.

## Unresolved Cross-Chunk References

- Lines before 41541 contain the `BIF_CFG_DEV0_EPF0_VF15_0_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the first `STATUS` field shifts, including `IMMEDIATE_READINESS`, `INT_STATUS`, `CAP_LIST`, `PCI_66_CAP`, `FAST_BACK_CAPABLE`, and `MASTER_DATA_PARITY_ERROR`.
- Lines before 42188 contain the `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` marker for the VF15 config-space block; this chunk only includes its tail.
- Lines after 43918 continue the performance counter section with `PCIE_PERF_COUNT1_TXCLK`, `PCIE_PERF_CNTL_MST_R_CLK`, `PCIE_PERF_COUNT*_*` groups for additional clock domains, and likely the rest of the NBIO 7.4 mask namespace.
- Companion address headers are required to map these field macros to concrete MMIO or config-space offsets.
- Consuming AMDGPU code is required to determine which fields are actively programmed, which are diagnostic-only, and which require special sequencing, locking, polling, or power-domain handling.


### chunk_ae312c418dd7_0019 lines 43919-46501

# Chunk Research: chunk_ae312c418dd7_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 43919-46501

## Scope and Role

This chunk is a generated AMD NBIO 7.4 register-field shift/mask header slice. It contains C preprocessor constants only: `#define` macros for field bit positions (`__SHIFT`) and field masks (`_MASK`). There are no functions, types, variables, branches, loops, calls, or executable control paths in this range.

The range starts in the PCIe performance-counter block at `PCIE_PERF_COUNT1_TXCLK`, then covers PCIe performance selectors/counts, HIP address-translation registers, PRBS test/status counters, software reset controls, clock/power management, SMN/RSMU/LNC/SMU interrupt fields, and PCIe power-gating controls. From line 44617 onward it switches to SR-IOV virtual-function register mask blocks for `DEV0_EPF0_VF0` through `DEV0_EPF0_VF7`. The range ends at the `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` comment, before that register's field macros.

## Visible APIs and Register Surfaces

The exported API surface is the macro namespace used by AMDGPU/NBIO register access code. Visible macro families include:

- `PCIE_PERF_*` selectors and counters for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, SLV_NS_C_CLK, and TXCLK2. Control registers select two events and expose upper counter bytes; count registers expose full 32-bit counter data.
- `PCIE_PERF_CNTL_EVENT0_PORT_SEL` and `PCIE_PERF_CNTL_EVENT1_PORT_SEL` choose per-clock-domain performance ports for event 0 and event 1.
- `PCIE_HIP_REG0` through `PCIE_HIP_REG8` describe HIP APT0/APT1 base/limit, enable, PASID mode, request attribute mode, request I/O mode, and mask fields.
- `PCIE_PRBS_*` covers PRBS clear/polarity, lock/error status, bit-count completion, freerun enable, miscellaneous PRBS mode fields, user pattern, low/high bit counts, and per-lane error counters 0-15.
- `SWRST_*` covers global and endpoint software-reset command/status/control fields, including reconfigure and atomic reset, reset completion/wait state, upstream/downstream link reset modes, port config resets, BIF resets, AXI/PCFG/LNC/monitor/halt/CPM/PHY resets, reset-control enables, atomic enables, write-reset enables, and link-training hold bits.
- `CPM_CONTROL`, `PCIE_PGMST_CNTL`, and `PCIE_PGSLV_CNTL` expose PCIe clock gating, L1/L1.1/L1.2 power gating, latency controls, idle indicators, power-gating hysteresis, firmware exit control, and slave idle hysteresis fields.
- `SMN_APERTURE_ID_A/B`, `RSMU_*`, `RSMU_BIOS_TIMER_*`, `LNCNT_*`, `LNC_*_WACC_REGISTER`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, and `SMU_PCIE_DF_Address` describe SMN aperture IDs, RSMU master/slave behavior, RSMU power gating, BIOS timer programming, LNC counters/weights/accumulators, SMU interrupt status sharing, and a RAS interrupt-control address field.
- `BIF_BX_DEV0_EPF0_VF[0-7]_*` and `RCC_DEV0_EPF0_VF[0-7]_*` define repeated SR-IOV VF register field layouts for MM index/data windows, RCC error/status/configuration, doorbell apertures, BME and atomic error status, HDP coherency flush, GPU HDP flush request/done bits, transaction-pending status, LUT bypass, mailbox buffers/control/interrupts, VM/HV mailbox state, and MSI-X table/PBA fields.

## Control Flow

There is no local software control flow. Runtime behavior is indirect: driver code includes this generated header and uses the macros together with companion register-address macros to compose, mask, update, or decode 32-bit MMIO/SMN register values.

The implied hardware flows are outside this chunk:

- Performance monitoring code selects PCIe event sources and reads counter registers.
- PCIe link/reset-management code programs `SWRST_*` command/control bits and polls `RESET_COMPLETE`, `WAIT_STATE`, or link-reset status bits.
- Clock and power management code enables/disables gating and checks idle status via `CPM_CONTROL`, `PCIE_PGMST_CNTL`, and `PCIE_PGSLV_CNTL`.
- PRBS diagnostics configure test modes, clear counters, poll lock/completion status, and read per-lane error counters.
- SR-IOV PF/VF management code configures per-VF MM apertures, doorbell aperture access, memory size/reserved configuration, IOV function identity, mailbox handshakes, HDP flushes, and MSI-X vectors.

## State and Data Model

All state represented here is hardware register state. The chunk itself has no mutable software state and performs no initialization.

Each `__SHIFT` macro gives the least-significant bit for a field, and each `_MASK` macro gives the occupied bit range in a 32-bit register word. Common field shapes in this chunk are single-bit enables/status flags, multi-bit selectors, full 32-bit data/payload/counter fields, 64-bit values split into high and low registers, clear/status pairs, and per-engine bitmaps.

Important visible state groups are:

- PCIe performance counter state: event 0/1 selection, per-domain port selection, 32-bit counter values, and upper counter fields for several clock domains.
- HIP/APT address state: APT0/APT1 base and limit high/low portions, enable bits, PASID mode, request attribute mode, request I/O mode, and HIP mask bits.
- PRBS diagnostic state: enable/test-mode/data-rate/check-error-mask fields, clear/polarity/freerun controls, lock/error/bit-count status, user pattern, bit-count limits, and 16 error-count registers.
- Reset state: command bits, reset status bits, control-enable bits, atomic-enable bits, write-enable bits, endpoint reset modes, and training-hold bits across ports, BIF, AXI, PCFG, LNC, monitor, halt, CPM, and PHY domains.
- Power and clock state: dynamic clock gates, low-power state gates, latency encodings, idle observations, power-gating enables, hysteresis, and firmware exit behavior.
- RSMU/SMU/LNC state: aperture identifiers, invalid-read/write handling, MAC/PHY power gating, BIOS timer period/clock rate, LNC window/counter/weight/accumulator data, interrupt sharing fields, and RAS interrupt-control address selection.
- Per-VF SR-IOV state: MM index/data aperture fields; invalid SR-IOV register access and doorbell-read status; doorbell aperture enable/base/size/mode; config memory size/reserved data; function identity and IOV enable; BME-low DMA status and clear; unsupported atomic operation status and clear; HDP flush address/request/done bits for CP0-CP9 and SDMA0-SDMA1; BIF master/slave transaction-pending bits; LUT bypass; transmit/receive mailbox payload/control/interrupt fields; compact VM/HV mailbox data/valid/ack/interrupt bits; MSI-X vector address/data/control and pending bits.

## Dependencies

This chunk has no direct compile-time dependency beyond the C preprocessor, but it is meaningful only inside the generated AMD register-header contract:

- Companion NBIO 7.4 address headers provide register offsets for the register names whose bit fields are described here.
- AMDGPU/NBIO code depends on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings when using generated register access helpers.
- The numeric values depend on AMD's ASIC register database. This `_sh_mask` file does not encode reset values, access permissions, enumerated values, side effects, or required programming sequences.
- The repeated VF blocks depend conceptually on SR-IOV virtualization, PF/VF register decoding, mailbox protocol, doorbell routing, HDP flush semantics, and MSI-X table/PBA behavior.
- The reset and power fields depend on PCIe link state, clock-domain state, firmware/SMU coordination, and hardware readiness rules that are not present in this macro-only slice.

## Risks and Invariants

- These macros are hardware ABI metadata. An incorrect shift or mask can write the wrong bit, miss a status bit, clear an unrelated latched field, or corrupt another register field during read-modify-write.
- `__SHIFT` and `_MASK` pairs must stay aligned. A single-bit field at shift `0x10` must have a matching `0x00010000L`-style mask; multi-bit fields must preserve exact width.
- Macro names are API. Renaming or deleting generated names can break consumers even if the numeric values are unchanged.
- Many visible fields look like status/clear pairs, such as BME-low and unsupported atomic error fields. External code must know which bits are read-only, write-one-to-clear, sticky, or edge-sensitive.
- Reset fields are high risk: misprogramming `SWRST_*` can reset BIF, PHY, endpoint, AXI, PCFG, LNC, CPM, or link-training state while the device is active.
- Power/clock gating fields must be sequenced with idle/status checks and firmware coordination. This chunk exposes masks for gates and idle indicators but not the legal transitions.
- PRBS fields are diagnostic/test controls; enabling test modes or changing data rate/check masks on a live link can disrupt normal PCIe traffic.
- SR-IOV per-VF register blocks are highly repetitive. The VF0-VF7 layouts are expected to remain parallel except where the chunk boundary truncates VF7; apparent differences should be verified against adjacent chunks and generated source data before being treated as intentional.
- Doorbell, mailbox, HDP flush, and MSI-X fields affect guest/host communication and interrupt delivery. Incorrect aperture, enable, ack/valid, mask, or pending-bit handling can break VF isolation or lose interrupts.

## Unresolved Cross-Chunk References

- The `PCIE_PERF_COUNT1_TXCLK` register begins at the first visible line of this chunk. Its paired `PCIE_PERF_CNTL_TXCLK` and `PCIE_PERF_COUNT0_TXCLK` definitions are in the previous chunk.
- The `PCIE_PRBS_MISC` block depends on PRBS field meanings and test-mode encodings not present in this `_sh_mask` slice.
- The reset, power-gating, RSMU, SMU, and LNC fields need companion address headers, reset/access metadata, and call sites to determine legal sequencing and side effects.
- The SR-IOV VF repetition visible here starts at VF0 but likely continues after VF7 in later chunks. This chunk ends in the middle of VF7's `BIFDEC2` MSI-X area: vector 0 fields and vector 1 address fields are visible, but `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` field macros, vector 1 control, vector 2 fields, and PBA fields are outside the requested range.
- Register offsets, reset values, enumerated field values, access permissions, and hardware programming order are not present in this `_sh_mask` header and must be resolved from companion generated headers, AMDGPU NBIO/SRIOV call sites, or hardware documentation.


### chunk_4e421c771e89_0020 lines 46502-48482

# Chunk Research: chunk_4e421c771e89_0020

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 46502-48482

## Scope

This chunk is part of a generated AMD NBIO 7.4 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, loops, or runtime side effects in this range.

The API surface is the generated macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a register field.
- `REGISTER__FIELD_MASK`: bit mask for that field.

These macros are hardware contract data for NBIO/BIF/RCC register programming. They are normally consumed with matching register address macros from the companion NBIO offset header and used by AMDGPU code through MMIO access helpers.

## Major Register Groups

### Tail of VF7 GFX MSI-X, lines 46502-46525

The chunk starts in the middle of the `nbio_nbif0_rcc_dev0_epf0_vf7_BIFDEC2` MSI-X block. Visible definitions finish the VF7 graphics MSI-X table:

- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA` exposes the full 32-bit message data field.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_CONTROL` exposes the one-bit vector mask.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT2_ADDR_LO`, `_ADDR_HI`, `_MSG_DATA`, and `_CONTROL` expose the low aligned message address, high message address, message payload, and mask bit for vector 2.
- `RCC_DEV0_EPF0_VF7_GFXMSIX_PBA` exposes pending bits 0-2.

The register comment and earlier fields for VF7 vector 1 are outside this chunk.

### VF8-VF15 repeated SR-IOV virtual-function blocks, lines 46528-48437

Most of the range is a repeated per-VF register pattern for `VF8` through `VF15`. Each VF has the same generated groups under three address-block comments:

- `nbio_nbif0_bif_bx_dev0_epf0_vfN_SYSPFVFDEC`
- `nbio_nbif0_rcc_dev0_epf0_vfN_BIFPFVFDEC1`
- `nbio_nbif0_bif_bx_dev0_epf0_vfN_BIFPFVFDEC1`
- `nbio_nbif0_rcc_dev0_epf0_vfN_BIFDEC2`

For each VF, the `SYSPFVFDEC` group defines indirect MMIO access window fields:

- `MM_INDEX`: `MM_OFFSET` plus the high `MM_APER` aperture bit.
- `MM_DATA`: full 32-bit data payload.
- `MM_INDEX_HI`: full-width high MMIO offset component.

For each VF, the RCC `BIFPFVFDEC1` group defines virtual-function management and SR-IOV status fields:

- `RCC_ERR_LOG`: invalid SR-IOV register access and doorbell read access status bits.
- `RCC_DOORBELL_APER_EN`: one-bit doorbell aperture enable.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full 32-bit configuration values.
- `RCC_IOV_FUNC_IDENTIFIER`: low function identifier bit and high `IOV_ENABLE` bit at bit 31.

For each VF, the BIF `BIFPFVFDEC1` group defines BIF status, doorbell, coherency, flush, mailbox, and VMHV fields:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and its clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported-request atomic error cause bits and matching clear bits for opcode, request-enable-low, length, and non-relaxed fields.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW`: full 32-bit GPA aperture base halves.
- `DOORBELL_SELFRING_GPA_APER_CNTL`: aperture enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL` and `HDP_MEM_COHERENCY_FLUSH_CNTL`: one-bit flush address/control fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: matching CP0-CP9 and SDMA0-SDMA1 request/done bits.
- `BIF_TRANS_PENDING`: master and slave transaction pending bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: one-bit LUT bypass control.
- `MAILBOX_MSGBUF_TRN_DW0` through `_DW3` and `MAILBOX_MSGBUF_RCV_DW0` through `_DW3`: full 32-bit transmit and receive mailbox data dwords.
- `MAILBOX_CONTROL`: transmit valid/ack and receive valid/ack handshake bits.
- `MAILBOX_INT_CNTL`: valid and ack interrupt-enable bits.
- `BIF_VMHV_MAILBOX`: compact VM-to-hypervisor mailbox interrupt-enable, transmit/receive data, valid, and ack fields.

For each VF, the RCC `BIFDEC2` group defines graphics MSI-X table fields:

- `GFXMSIX_VECT0`, `GFXMSIX_VECT1`, and `GFXMSIX_VECT2` address-low, address-high, message-data, and vector-control mask fields.
- `GFXMSIX_PBA` pending bits 0-2.

This repeated structure accounts for nearly all visible macros in the chunk. The field shapes are consistent across VF8, VF9, VF10, VF11, VF12, VF13, VF14, and VF15.

### IOHC interrupt EOI and RAS global status, lines 48439-48480

After the VF15 MSI-X block, the chunk defines global NBIO status/interrupt macros:

- `IOHC_INTERRUPT_EOI`: end-of-interrupt bits for `SMI_EOI`, `SCI_EOI`, and `NMI_EOI`.
- `RAS_GLOBAL_STATUS_LO`: low global RAS status bits for parity corrected/non-fatal/fatal/SERR events, HPLGWA NMI/SCI/SMI, software SMI/SCI/NMI, APML NMI, APML sync flood, pinned sync flood NMI, and private APML sync flood.
- `RAS_GLOBAL_STATUS_HI`: high global RAS status bits for `PCIE0PortAErr` and `NBIF0PortAErr`.

The chunk ends at the file's `#endif`, so it includes the close of the outer include guard but not its opening.

## Control Flow and State

There is no local C control flow. The effective control flow is in external driver code that includes this header, combines masks and shifts with register addresses, and performs MMIO reads or writes.

The represented state is hardware state:

- Per-VF SR-IOV state: invalid register access status, IOV enable, function identifier, config memory size, and reserved config data.
- Doorbell state: doorbell aperture enable, selected-ring GPA aperture base, aperture mode, aperture size, and LUT bypass.
- BIF error/transaction state: BME low tracking, atomic unsupported-request logging/clearing, and master/slave transaction pending bits.
- Coherency/flush state: HDP register/memory flush controls plus request/done bits for CP0-CP9 and SDMA0-SDMA1.
- Mailbox state: transmit/receive dword buffers, valid/ack handshakes, interrupt enables, and VMHV mailbox compact data/handshake fields.
- MSI-X interrupt state: per-vector message address/data/mask bits and pending-bit-array state for graphics MSI-X vectors 0-2.
- Global interrupt/RAS state: IOHC EOI bits and low/high RAS global status indicators.

## Dependencies

- This header depends on the C preprocessor and the include guard opened earlier in `nbio_7_4_sh_mask.h`.
- It is intended to be paired with the matching NBIO 7.4 offset/address header; this chunk supplies shifts and masks but no register addresses.
- The address-block comments identify generated hardware decode regions for NBIO/NBIF0 BIF and RCC virtual-function blocks.
- Runtime consumers must use AMDGPU/NBIO register access helpers and the relevant hardware programming sequence; the macros alone do not encode access width, read/write permissions, reset values, write-one-to-clear semantics, or ordering requirements.
- The repeated VF8-VF15 symbols depend on surrounding chunks for the equivalent VF0-VF7 symbol set and on hardware documentation for semantic interpretation.

## Risks

- This file is generated hardware contract data. Manual changes can compile cleanly while corrupting register programming or interrupt handling.
- Many masks are full-width `0xFFFFFFFFL`, and some fields use bit 31 masks such as `0x80000000L`. Consumers should preserve existing unsigned 32-bit register idioms to avoid signedness or promotion mistakes.
- Some status and clear fields share adjacent registers and naming patterns, especially `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Call sites need hardware knowledge before writing clear bits.
- Doorbell aperture, LUT bypass, HDP flush, mailbox, and MSI-X fields are per-virtual-function. Using the wrong VF macro can route interrupts, doorbells, or mailbox state to the wrong SR-IOV function.
- The repeated generated blocks are highly similar. Search-and-replace edits or generated-code regeneration mismatches could accidentally skew one VF's field layout from the others.
- `IOHC_INTERRUPT_EOI` and `RAS_GLOBAL_STATUS_*` are global-looking symbols immediately after per-VF symbols. Consumers or tooling should not infer they belong to `VF15` merely because they follow the VF15 address block textually.

## Unresolved Cross-Chunk References

- The chunk begins mid-register at `RCC_DEV0_EPF0_VF7_GFXMSIX_VECT1_MSG_DATA`; the comment for that register and earlier VF7 MSI-X vector 0/vector 1 fields are before line 46502.
- Full VF0-VF7 SR-IOV and MSI-X definitions are in earlier chunks and are needed to compare the complete per-VF generated pattern.
- The outer include guard, file provenance, and any generated-header metadata are before this chunk; only the closing `#endif` is visible at line 48482.
- Register address macros are outside this file in the matching NBIO 7.4 offset header.
- Runtime interpretation depends on AMDGPU call sites and hardware documentation outside this generated shift/mask header.

