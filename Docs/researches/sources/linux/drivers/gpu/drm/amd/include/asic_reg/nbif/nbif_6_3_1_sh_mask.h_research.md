# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_29d4b980fdd1_0001: lines 1-2469
- chunk_91f2f10d8646_0002: lines 2470-4904
- chunk_cf9168a09319_0003: lines 4905-7326
- chunk_271b4e8fb55e_0004: lines 7327-9855
- chunk_25cc9f8609da_0005: lines 9856-12259
- chunk_58e81e89b963_0006: lines 12260-14849
- chunk_17943a2b2870_0007: lines 14850-17768
- chunk_2c323bb9a397_0008: lines 17769-20133
- chunk_63a31cb05dcf_0009: lines 20134-22608
- chunk_da39d2d5c55b_0010: lines 22609-25025
- chunk_208bedaf99dd_0011: lines 25026-27562
- chunk_48a7a15f228f_0012: lines 27563-30072
- chunk_1f36e3a32a45_0013: lines 30073-32598
- chunk_cb919714744f_0014: lines 32599-32806

## Synthesized Findings

### chunk_29d4b980fdd1_0001 lines 1-2469

# Chunk Research: chunk_29d4b980fdd1_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`  
Line range: 1-2469

## Scope

This chunk is the opening portion of an AMD NBIF 6.3.1 generated register shift/mask header. It contains the license block, include guard `_nbif_6_3_1_SH_MASK_HEADER`, and 2,123 `#define` entries that expose bit shifts and masks for NBIF PCI/PCIe configuration-space registers. It contains no functions, structs, enums, executable code, or inline helpers.

## APIs and Data Surface

The public surface is a large macro API. Each register field is represented by paired macros named:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk starts with `IRQ_BRIDGE_CNTL` masks in address block `nbif_bif_cfg_dev0_rc_bifcfgdecp`. Those macros cover bridge control bits such as parity response, SERR, ISA/VGA decode, master-abort mode, secondary bus reset, fast back-to-back enable, discard timer fields, and discard-timer SERR enable.

Most of the chunk covers `nbif_bif_cfg_dev0_epf0_bifcfgdecp`, the physical function 0 endpoint function 0 configuration block. It defines masks for conventional PCI configuration registers and many PCIe capabilities:

- Identity and class/header fields: vendor ID, device ID, revision ID, programming interface, subclass, base class, cache line, latency, header type, BIST, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- BAR and ROM fields: six base address registers, ROM enable/validation/base fields, resizable BAR capability/control registers for BAR1-BAR6, and VF resizable BAR capability/control registers.
- Command/status controls: I/O, memory, bus mastering, SERR, interrupt disable, readiness, interrupt status, capability-list presence, parity/abort/system-error status, and DEVSEL timing.
- Power management: PM capability list, PM capability fields, PM status/control, PCIe power budget capability/data, and dynamic power allocation capability/status/control and per-substate power allocation.
- PCIe core capabilities: PCIe capability header, device capability/control/status, link capability/control/status, Device Cap/Control/Status 2, Link Cap/Control/Status 2, Link Control 3, link status for 16GT and 32GT, data-link feature capability/status, and physical-layer 16GT enhanced capability fields.
- Interrupt capabilities: MSI and MSI-X list/control/address/data/mask/pending fields, including 64-bit MSI variants.
- Extended capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, power budget, DPA, secondary PCIe, ACS, PASID, LTR, ARI, SR-IOV, DLF, PHY 16GT, margining, VF resize BAR, and 32GT link capabilities.
- Lane-repeated definitions: 8GT lane equalization controls for lanes 0-15, 16GT lane equalization controls for lanes 0-15, and lane margining control/status pairs for lanes 0-15.
- SR-IOV fields: capability/control/status, initial/total/active VF counts, function dependency link, first VF offset, VF stride, VF device ID, supported/system page size, VF BAR0-BAR5, and VF migration-state array offset.

The final part switches to address block `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` and starts the virtual function 0 macro set. It repeats the conventional config-space, PCIe capability, MSI/MSI-X, vendor-specific, and AER naming pattern with a `BIF_CFG_DEV0_EPF0_VF0_` prefix. This chunk ends in the middle of the VF0 `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` register: lines 2445-2469 define all visible shift macros and the first seven mask macros through `UNEXP_CPL_STATUS_MASK`.

## Control Flow

There is no runtime control flow. Inclusion is controlled only by the normal C preprocessor include guard:

- Lines 22-23 open `_nbif_6_3_1_SH_MASK_HEADER`.
- The guard is not closed in this chunk because the source file continues far beyond line 2469.

Consumers use these constants for compile-time bit extraction and register composition, typically by masking a register value with `*_MASK` and shifting by `*_SHIFT`, or by constructing field values with the same pair.

## State and Semantics

This file does not own mutable state. The macros describe hardware register layout state external to the C program:

- Capability-list and extended-capability macros describe PCI/PCIe configuration-space topology through `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Control macros describe writable bits such as bus mastering, memory enable, link retrain, completion timeout disable, LTR enable, ACS controls, PASID enable, ARI controls, SR-IOV VF enable, MSI/MSI-X enable, and DPA controls.
- Status macros describe hardware/firmware-reported state such as PCI error bits, link training and negotiated speed/width, AER correctable/uncorrectable status, DPA substate status, lane error/parity mismatch, margining status, and 16GT/32GT equalization completion.
- Full-width masks such as `0xFFFFFFFFL` are used for raw register payloads including BARs, serial-number words, header logs, TLP prefix logs, MSI masks/pending bits, and SR-IOV page-size/BAR fields.

## Dependencies

This chunk has no C include dependencies and does not reference symbols from other files. Its practical dependencies are external:

- Companion address/register-definition headers are needed to know register offsets and accessors; this file only provides shifts and masks.
- AMDGPU/DRM code that includes this header depends on exact macro names and bit positions matching the NBIF 6.3.1 hardware specification.
- The generated naming convention is shared with neighboring NBIF headers, so tooling may rely on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pattern.

## Risks and Edge Cases

- The chunk is entirely generated-style preprocessor data. Manual edits risk silent hardware misprogramming because a wrong shift or mask still compiles.
- Many fields are one-bit controls or status bits adjacent to multi-bit fields. Off-by-one shift errors or mismatched mask widths would be hard to catch without register-level validation.
- Some macro names intentionally contain repeated words, such as `...__MSIX_FUNC_MASK_MASK` and `...__RCV_ERR_MASK_MASK`, because the field name itself ends in `MASK`. Consumers must not simplify these names.
- Several lane and BAR groups are repetitive. Copy/paste drift between lane 0-15 or BAR1-BAR6 definitions would produce subtle per-lane/per-BAR behavior differences.
- The chunk boundary splits `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS`; users must combine this report with the next chunk before reasoning about the full VF0 AER status mask set.
- The include guard is opened but not closed in this line range, so this chunk alone is not a complete compilable header excerpt.

## Unresolved Cross-Chunk References

- The remainder of `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` masks continues after line 2469.
- Later VF0 AER registers are expected after the split, likely including uncorrectable error mask/severity, correctable error status/mask, AER capability/control, and log registers following the PF0 pattern visible earlier in this chunk.
- The closing `#endif` for `_nbif_6_3_1_SH_MASK_HEADER` is outside this chunk.
- Register offset definitions, access macros, and call sites that use these masks are outside this file chunk.


### chunk_91f2f10d8646_0002 lines 2470-4904

# Chunk Research: chunk_91f2f10d8646_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 2470-4904

## Scope

This chunk is a middle slice of the generated AMD NBIF 6.3.1 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, include-guard boundaries, or closing `#endif` are visible in this range.

The range defines 2,145 `#define` entries for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*`. The naming convention is the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed mask for that field. The matching register-address constants live in `nbif_6_3_1_offset.h` with `cfg...` names.

## APIs And Data Defined

The chunk exports compile-time field metadata for virtual-function PCI/PCIe configuration blocks:

- It starts inside the `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS` register, containing the trailing uncorrectable-error status masks for receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked.
- It completes the rest of the visible VF0 advanced error reporting tail: uncorrectable error mask, uncorrectable error severity, correctable error status/mask, advanced error capability/control, header log dwords 0-3, TLP prefix log dwords 0-3, ARI enhanced capability list, ARI capability, and ARI control.
- It contains complete repeated address blocks for `nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, `nbif_bif_cfg_dev0_epf0_vf2_bifcfgdecp`, and `nbif_bif_cfg_dev0_epf0_vf3_bifcfgdecp`.
- Each complete VF1/VF2/VF3 block defines PCI configuration header fields: vendor/device IDs, command/status, revision/class/prog interface, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Each complete VF1/VF2/VF3 block defines PCIe capability fields: capability list header, PCIe capability, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI, MSI-X, vendor-specific extended capability fields, AER fields, header/TLP-prefix logs, and ARI fields.
- It starts the `nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp` block and reaches only through the first three `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP` shift definitions.

The full repeated VF1/VF2/VF3 blocks are structurally identical in this range: each has 622 macro definitions. The chunk also contains 162 VF0 macros from the tail of a prior block and 117 VF4 macros from the beginning of the next block.

## Control Flow

There is no runtime control flow in this chunk. The only visible structure is ordered generated macro data grouped by comment headers and address-block comments.

Typical consuming flow is indirect:

1. NBIF 6.3.1 implementation code includes `nbif_6_3_1_offset.h` for register offsets and this header for field masks/shifts.
2. Driver code uses AMDGPU field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or `WREG32_FIELD*` with exact macro names produced by token pasting.
3. The helper expands the selected `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros to construct, update, or decode register values before MMIO/config-space access.

The specific VF configuration macros in this chunk are data contracts for virtual-function PCIe configuration and error-reporting registers; the chunk itself does not decide when a VF is enabled, reset, exposed, masked, or reported.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware-visible PCI/PCIe configuration state for NBIF virtual functions:

- PCI command/status bits cover IO, memory, bus mastering, SERR, interrupt disable, device readiness, abort/error status, parity, and class/header identity fields.
- BAR, ROM, adapter ID, and capability-pointer masks describe the layout of address and identity fields exposed through VF configuration space.
- PCIe capability fields describe payload/read request sizing, FLR capability/initiation, error-reporting enables, link speed/width/training/status, ASPM and clock power management, completion timeout controls, atomic operation capability/control, LTR, OBFF, emergency power reduction, and related feature bits.
- MSI and MSI-X fields describe capability list pointers, message control bits, 32-bit and 64-bit message address/data fields, masks, pending bits, table BIR/offset, and PBA BIR/offset.
- AER fields describe uncorrectable/correctable error status, masks, severities, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ARI fields describe enhanced capability list links, next function number, function-group capabilities, enables, and function-group selection.

Errors in these macros do not corrupt local memory in this header. The practical effect of an incorrect value is that consumers can program or decode the wrong hardware bit, which can misrepresent VF PCIe capabilities, mask or surface the wrong error condition, or configure an interrupt/address/control field incorrectly.

## Dependencies

- Direct C inclusion in this tree is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`, which includes both `nbif/nbif_6_3_1_offset.h` and `nbif/nbif_6_3_1_sh_mask.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies the `cfgBIF_CFG_DEV0_EPF0_VF*_*` register offsets for the registers whose field layouts are defined here. This chunk alone cannot locate the registers.
- Register access depends on AMDGPU register helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings. The macro names are therefore part of the compile-time API, not just documentation.
- The values are generated ASIC contract data for NBIF 6.3.1. Similar VF PCI/PCIe configuration blocks appear elsewhere in this same file and in other ASIC-generation headers, but those are separate hardware maps and should not be assumed interchangeable.
- No specific direct reference to the VF1/VF2/VF3/VF4 field names was found in the brief consumer search beyond inclusion of the header; these constants may be available for generated tables, future consumers, diagnostics, or token-pasted access paths not visible as literal macro names.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently modify or decode an adjacent PCIe configuration bit.
- Macro spelling is an API. Renaming a register or field macro can break token-pasting consumers even if the numeric value is unchanged.
- The repeated VF blocks must remain aligned. VF1, VF2, and VF3 repeat the same field layout; accidental drift between instances would compile but make one virtual function expose or consume a different configuration contract than the others.
- Field widths vary from single bits to full 32-bit payloads. Consumers must not assume all masks are narrow control bits; examples include BARs, message addresses, masks/pending bitmaps, header logs, and TLP prefix logs.
- Several PCIe fields have write-sensitive semantics in hardware, such as status, error, FLR, interrupt, MSI/MSI-X, and AER fields. The header cannot encode access type, write-one-to-clear behavior, reset values, or privilege/virtualization policy.
- This is generated-style hardware data. Manual edits risk diverging from the authoritative register database and from `nbif_6_3_1_offset.h`.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS`, including its comment header and all `__SHIFT` definitions plus the first several masks. This chunk starts at line 2470 with the remaining masks for that same register.
- Earlier chunks also contain the beginning of the VF0 address block, including VF0 PCI header, PCIe capability, MSI/MSI-X, vendor-specific, and AER capability list fields. This chunk only captures VF0's AER/ARI tail.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`, adding `INT_MESSAGE_NUM__SHIFT` and all masks, then continue through the rest of the VF4 PCIe capability, MSI/MSI-X, AER, and ARI groups.
- Later file chunks continue with additional VF address blocks beyond VF4; the full count and shape of all virtual-function blocks cannot be established from this chunk alone.
- Absolute register addresses, base indices, and config-space routing are outside this chunk in the matching offset header and in NBIF driver code.


### chunk_cf9168a09319_0003 lines 4905-7326

# Chunk Research: chunk_cf9168a09319_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 4905-7326

## Scope

This chunk is a generated-style C preprocessor register field header for AMD NBIF 6.3.1 PCIe/BIF configuration space. It contains only `#define` constants and address-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements in this range.

The range starts inside `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`, covers the remainder of VF4's PCIe capability and most of its advanced capability field masks, then emits full config-space mask/shift blocks for `BIF_CFG_DEV0_EPF0_VF5` and `BIF_CFG_DEV0_EPF0_VF6`, and finally emits the beginning through MSI/MSI-X control fields for `BIF_CFG_DEV0_EPF0_VF7`. It stops inside `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL`.

## APIs And Exports

The exported API surface is a large set of preprocessor macros. Each visible register field is represented by one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the field's low-bit position.
- `<REGISTER>__<FIELD>_MASK`, the field's bit mask.

Major macro families visible in this chunk:

- VF4 PCIe capability tail: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- VF4 MSI/MSI-X and enhanced capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`, vendor-specific enhanced capability list/header/scratch registers, PCIe AER enhanced capability list, uncorrectable/correctable error status/mask/severity fields, AER capability/control, header log and TLP prefix log registers, and ARI enhanced capability/cap/control fields.
- VF5 and VF6 complete virtual-function config-space field groups for vendor/device IDs, command/status, revision/class code, cache-line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt/min/max latency bytes, PCIe capability, device/link capability/control/status, second-generation PCIe capability/control/status, MSI, MSI-X, vendor-specific enhanced capability, AER, and ARI fields.
- VF7 config-space field groups from vendor/device IDs through PCIe capability, device/link capability/control/status, second-generation PCIe capability/control/status, MSI registers, `MSIX_CAP_LIST`, and the first four macros of `MSIX_MSG_CNTL`.

Because this header only defines macros, consumers access it by inclusion. There is no linker-visible C symbol or callable API.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors PCI configuration-space layout for repeated SR-IOV virtual functions:

1. Finish the `VF4_PCIE_CAP` field pair that began before this chunk.
2. Define VF4 PCIe capability, MSI/MSI-X, vendor-specific, AER, and ARI field masks/shifts.
3. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp` and emit the VF5 config-space register field layout.
4. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf6_bifcfgdecp` and emit the VF6 config-space register field layout.
5. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf7_bifcfgdecp` and emit the VF7 layout through the partial MSI-X message-control register.

Runtime code elsewhere will combine `_MASK` and `__SHIFT` macros to pack, unpack, preserve, or test PCIe config/MMIO register values. This chunk does not show reads, writes, polling, locking, sequencing, or error handling.

## State And Data Model

The represented state is hardware register bit layout for NBIF PCIe configuration registers, not software-owned mutable state.

- The repeated prefixes `BIF_CFG_DEV0_EPF0_VF4`, `VF5`, `VF6`, and `VF7` encode virtual-function-specific PCI config register views under device 0 / endpoint function 0.
- Standard PCI config registers include ID, command/status, class/revision, BARs, ROM base, interrupt line/pin, and capability pointers. Most simple data fields are full-width or byte/word fields with shift zero.
- PCIe capability fields model advertised and controlled device/link behavior: payload size, phantom functions, extended tags, error reporting enables, FLR, link speed/width, ASPM/PM controls, retrain/link-disable bits, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, emergency power reduction, DRS, and link equalization/status bits.
- MSI/MSI-X fields model interrupt capability list entries, enable bits, multi-message capability/enables, 64-bit MSI address/data fields, per-vector masking/pending state, MSI-X table size/function mask/enable, and table/PBA BAR indicator plus offset fields.
- AER fields model uncorrectable and correctable error status, masks, and severity classification. Visible uncorrectable fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, TLP prefix blocked, and poisoned TLP egress blocked. Correctable fields include receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory nonfatal, correctable internal error, and header log overflow.
- Full-width log and scratch registers use masks such as `0xFFFFFFFFL` with shift zero; parsers should treat these as intentional data fields rather than missing subfield detail.
- Some field names naturally end in `MASK`, producing macros with names like `...__DLP_ERR_MASK_MASK`. This is part of the generated naming scheme for a register field named `DLP_ERR_MASK`, not a duplicate suffix bug by itself.

The chunk mutates no state. Hardware state changes only when downstream driver code writes the corresponding registers using these masks.

## Dependencies

This chunk depends on surrounding file context for:

- The file-level include guard and any license/generated-file metadata outside the requested range.
- Register address definitions in companion NBIF generated headers. This file supplies field masks and shifts only, not the register offsets or access paths.
- Consistent generated naming across adjacent chunks for `VF0`-`VF7` and possibly later virtual-function blocks.
- AMDGPU/NBIF and PCIe/SR-IOV driver code that includes this header and uses the exact macro names while accessing config-space or MMIO registers.
- The hardware register specification or generator inputs that establish the authoritative field positions and masks. No generator source or reset/default-value metadata is visible here.

There are no local type, function, include, or library dependencies inside the chunk.

## Risks And Invariants

- Boundary integrity matters. Line 4905 is the final `__SHIFT` macro for `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`; the preceding `VERSION`, `DEVICE_TYPE`, and `SLOT_IMPLEMENTED` shift macros are before this chunk. Line 7326 is only `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL__MSIX_TABLE_SIZE_MASK`; the matching `MSIX_FUNC_MASK_MASK` and `MSIX_EN_MASK` macros follow outside this chunk.
- Each field's mask and shift must remain synchronized. A typo can compile cleanly while corrupting PCI config register packing/unpacking.
- VF5 and VF6 are full repeated layouts and should stay structurally aligned with each other and with adjacent VF blocks unless hardware intentionally differs. VF4 and VF7 look incomplete here because of chunk boundaries, not necessarily because the source layout is incomplete.
- AER and status fields may have write-one-to-clear or hardware-updated behavior in consumers. This header does not encode access semantics, so callers must rely on PCIe/NBIF code and hardware docs before writing status bits.
- Reserved or absent bit positions are implicit gaps in the masks. Writers should preserve unknown bits during read-modify-write operations unless the broader driver has explicit reset/programming rules.
- Macros with repeated `MASK` tokens are vulnerable to naive name parsers that strip only one suffix and misidentify the logical field name.
- Manual edits to generated register headers are high risk: misaligned VF register definitions can break SR-IOV virtual-function enumeration, FLR, link management, interrupt delivery, or PCIe error reporting at runtime without causing compile failures.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP` is in the previous chunk, including several shift macros and likely the capability-list block immediately before it.
- The rest of `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`, vendor-specific, AER, ARI, and any following VF7 fields are in the next chunk.
- Earlier chunks are needed to verify the full VF4 standard config-space fields and to compare VF4's complete layout against VF5/VF6.
- Later chunks are needed to confirm whether VF7 continues to match the VF5/VF6 AER and ARI patterns.
- Register offsets, reset values, access permissions, and read/write side effects are outside this mask header range.
- Actual driver call sites are outside this chunk, so this report cannot identify which macros are used during initialization, SR-IOV enablement, interrupt setup, FLR handling, link training, or AER servicing.


### chunk_271b4e8fb55e_0004 lines 7327-9855

# Chunk Research: chunk_271b4e8fb55e_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 7327-9855

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header slice. It contains preprocessor-only register-field metadata: no C functions, structs, enums, storage definitions, or runtime statements. The range covers 2,110 `#define` entries across roughly 392 register groups.

The chunk starts in the tail of the `BIF_CFG_DEV0_EPF0_VF7` PCI configuration field definitions, immediately after the missing `MSIX_MSG_CNTL` shifts and `MSIX_TABLE_SIZE` mask. It then covers the full `nbif_bif_cfg_dev0_epf1_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF1`, several `BIF_BX` and `RCC_*` address blocks, most of the `nbif_bif_bx_BIFDEC1` block, and ends in the first two shift definitions of `RCC_DEV0_0_RCC_BACO_CNTL_MISC`.

## APIs And Data Defined

The public API surface is the conventional generated register-field contract used by AMDGPU headers:

- For each field, `<REGISTER>__<FIELD>__SHIFT` gives the bit start.
- For each field, `<REGISTER>__<FIELD>_MASK` gives the packed mask.
- These names are consumed by token-pasting helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, and by direct bit operations with `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

The visible macro families are:

- `BIF_CFG_DEV0_EPF0_VF7_*` tail fields for MSI-X table/PBA placement, vendor-specific extended capability headers, AER uncorrectable/correctable status, mask, severity, header logs, TLP prefix logs, and ARI capability/control. This is only the end of the VF7 block; the VF7 standard config-space and early MSI/MSI-X fields are outside this chunk.
- `BIF_CFG_DEV0_EPF1_*` fields for one complete endpoint function config-space block. It includes standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, ROM BAR, interrupt line/pin), PCI PM capability fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific fields, device serial number, AER, resizable BAR, power budget, dynamic power allocation, secondary PCIe, lane equalization for lanes 0-15, ACS, PASID, LTR, ARI, SR-IOV, and VF resizable BAR fields.
- `BIF_BX_PF0_*` indirect index/data fields for MM and RSMU access in the `nbif_bif_bx_pf_SYSPFVFDEC` block. These define 31-bit index/address fields, write-enable behavior, indirect access flags, and 32-bit data payload masks.
- `BIF_BX0_PCIE_*`, `BIF_BX0_*_SCRATCH_*`, `BIF_BX0_GFX_MMIOREG_CAM_*`, `BIF_BX0_DRIVER_SCRATCH_*`, `BIF_BX0_FW_SCRATCH_*`, and `BIF_BX0_SBIOS_SCRATCH_*` fields in the `nbif_bif_bx_SYSDEC` block. These describe indirect PCIe index/data windows, BIOS/SBIOS/driver/firmware scratch registers, and graphics MMIO register CAM address/remap/control fields.
- `RCC_DWN_DEV0_0_*`, `RCC_DWNP_DEV0_0_*`, and `RCC_EP_DEV0_0_*` fields covering downstream, downstream-port, and endpoint-side PCIe control/status/strap registers. These include link/control fields, retry/timeout/error controls, LTR message fields, DPA substate power allocation, interrupt status/clear/enable bits, requester ID fields, and RX/TX control bits.
- `BIF_BX0_*` fields in the `nbif_bif_bx_BIFDEC1` block. These include BIF straps, MM indirect-access control, bus control, scratch registers, reset enables, interrupt control, CLKREQ pad control, feature-control bits, HDP atomic limits, doorbell control and interrupt control, framebuffer read/write enable, RAS interrupt vector selection, VF master/slave transaction pending bitmaps, BACO control and exit timers, memory-type control, HDP flush remap addresses, BIF ring buffer control/pointers/writeback address fields, mailbox index, MP1 interrupt state, and pad controls.
- A small opening of `RCC_DEV0_0_*` in `nbif_rcc_dev0_BIFDEC1`: `RCC_ERR_INT_CNTL__INVALID_REG_ACCESS_IN_SRIOV_INT_EN` and the first two shifts for `RCC_BACO_CNTL_MISC`.

The paired offset declarations are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`. Examples visible there include `cfgBIF_CFG_DEV0_EPF1_COMMAND` at `0x0004`, `cfgBIF_CFG_DEV0_EPF1_PCIE_ACS_CAP` at `0x02a4`, `cfgBIF_CFG_DEV0_EPF1_PCIE_SRIOV_CONTROL` at `0x0338`, `cfgBIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR1_CNTL` at `0x04c8`, `regBIF_BX0_PCIE_INDEX` at `0x000c`, `regBIF_BX0_PCIE_DATA` at `0x000d`, `regBIF_BX0_INTERRUPT_CNTL` at `0x00f1`, `regBIF_BX0_INTERRUPT_CNTL2` at `0x00f2`, `regBIF_BX0_BIF_DOORBELL_INT_CNTL` at `0x00fe`, `regBIF_BX0_BIF_FB_EN` at `0x0100`, `regBIF_BX0_BACO_CNTL` at `0x010b`, `regBIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` at `0x012d`, `regBIF_BX0_REMAP_HDP_REG_FLUSH_CNTL` at `0x012e`, `regBIF_BX0_BIF_RB_CNTL` at `0x012f`, and `regBIF_BX0_MAILBOX_INDEX` at `0x0135`.

## Control Flow

There is no direct control flow in this header chunk. The control-flow impact comes from C files that include `nbif_6_3_1_sh_mask.h` and use these macros to compose register values before MMIO reads/writes.

Visible consumers in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` include:

- `nbif_v6_3_1_remap_hdp_registers()` writes `regBIF_BX0_REMAP_HDP_MEM_FLUSH_CNTL` and `regBIF_BX0_REMAP_HDP_REG_FLUSH_CNTL`, whose address fields are defined in this chunk.
- `nbif_v6_3_1_mc_access_enable()` writes `regBIF_BX0_BIF_FB_EN` with `BIF_BX0_BIF_FB_EN__FB_READ_EN_MASK` and `BIF_BX0_BIF_FB_EN__FB_WRITE_EN_MASK` to enable or disable framebuffer read/write access.
- `nbif_v6_3_1_ih_control()` writes `regBIF_BX0_INTERRUPT_CNTL2`, reads `regBIF_BX0_INTERRUPT_CNTL`, updates `IH_DUMMY_RD_OVERRIDE` and `IH_REQ_NONSNOOP_EN`, and writes the register back.
- `nbif_v6_3_1_get_pcie_index_offset()` and `nbif_v6_3_1_get_pcie_data_offset()` return offsets for `regBIF_BX0_PCIE_INDEX`/`DATA` or PF0 RSMU index/data windows depending on IP version.
- `nbif_v6_3_1_set_ras_err_event_athub_irq_state()` updates `BIF_BX0_BIF_DOORBELL_INT_CNTL__RAS_ATHUB_ERR_EVENT_INTERRUPT_DISABLE`.
- `nbif_v6_3_1_handle_ras_err_event_athub_intr_no_bifring()` reads `BIF_BX0_BIF_DOORBELL_INT_CNTL__RAS_ATHUB_ERR_EVENT_INTERRUPT_STATUS`, sets the corresponding clear bit, and invokes the RAS global ISR path.

Similar BIF_BX0 field use appears in neighboring NBIO/NBIF implementations such as `nbio_v4_3.c`, `nbio_v7_2.c`, `nbio_v7_9.c`, and `rascore/ras_nbio_v7_9.c`, showing that these generated names are part of a shared register-programming pattern across AMD NBIO generations.

## State And Data Effects

The chunk itself has no mutable state. In consumers, the macros define the exact bits used to access hardware state:

- EPF1 PCI config fields describe software-visible PCI identity, command/status enablement, BAR apertures, MSI/MSI-X programming, PCIe link/device controls, AER error state, ACS/PASID/LTR/ARI capability/control, SR-IOV VF layout, and VF resizable BAR controls.
- AER fields group status, mask, severity, first-error pointer, ECRC controls, multi-header logging controls, TLP header logs, and TLP prefix logs. Incorrect use can change error reporting, masking, or diagnosis behavior.
- ACS, PASID, ARI, SR-IOV, and VF resizable BAR fields affect virtualization/isolation semantics and the PCIe configuration surface exposed to PF/VF software.
- `BIF_BX0_BIF_FB_EN` controls whether NBIF permits framebuffer reads and writes.
- `BIF_BX0_INTERRUPT_CNTL` and `BIF_BX0_INTERRUPT_CNTL2` affect interrupt handling, dummy reads, non-snoop request behavior, and the dummy-read address.
- `BIF_BX0_BIF_DOORBELL_CNTL` and `BIF_BX0_BIF_DOORBELL_INT_CNTL` describe doorbell self-ring, translation checking, monitor, status, clear, enable, and disable bits, including RAS controller and ATHUB error-event interrupts.
- `BIF_BX0_BACO_CNTL` and `BIF_BX0_BIF_BACO_EXIT_TIMER*` define BACO enable, dummy enable, power-off, reset-interrupt mask, mode, RCU config-done, power-good, auto-exit, and several exit-timing fields.
- `BIF_BX0_BIF_RB_*` fields define BIF ring buffer enablement, size, writeback, translation, overflow clearing, base, read pointer, write pointer, and writeback address state.
- `RCC_EP_DEV0_0_EP_PCIE_TX_LTR_CNTL` fields can affect LTR message behavior; `nbif_v6_3_1_program_ltr()` consumes this register's masks outside this header chunk's runtime context.

## Dependencies

- The generated naming convention is a hard dependency. `REG_SET_FIELD(value, BIF_BX0_INTERRUPT_CNTL, IH_REQ_NONSNOOP_EN, x)` expects exactly `BIF_BX0_INTERRUPT_CNTL__IH_REQ_NONSNOOP_EN_MASK` and `BIF_BX0_INTERRUPT_CNTL__IH_REQ_NONSNOOP_EN__SHIFT`.
- Register addresses and base indices are not in this file; they are provided by `nbif_6_3_1_offset.h`.
- Driver consumers depend on AMDGPU SOC15 MMIO helpers and on hardware IP-version branching in files such as `nbif_v6_3_1.c`.
- The PCI config-space `cfgBIF_CFG_DEV0_EPF1_*` masks depend on conventional PCI/PCIe capability layout. Many registers have 8-bit or 16-bit masks while others are 32-bit config DWORD fields.
- The chunk is contiguous with earlier and later portions of the same generated header. Several register groups at both boundaries are incomplete in this requested line range.

## Risks And Invariants

- Shift/mask consistency is the primary invariant. A field's mask must cover the same bit range implied by its shift and width, or token-pasting helpers will silently corrupt neighboring bits.
- Many fields are security- or isolation-sensitive: `COMMAND` bus mastering/memory-space bits, ACS controls, PASID controls, SR-IOV controls, VF BARs, doorbell translation/self-ring bits, and invalid SR-IOV register access interrupts.
- Several masks occupy high bits, including `0x80000000L` fields such as timeout/auto-exit/overflow controls. These must remain unsigned-safe in call sites that combine or compare `u32` values.
- PCIe AER status, mask, and severity registers repeat similar field names with different suffixes. Mixing status, mask, and severity macros would compile but program the wrong register semantics.
- EPF1 MSI/MSI-X fields include overlapping offsets in the offset header for 32-bit and 64-bit MSI layouts. The masks in this chunk are correct only when paired with the intended config-space interpretation.
- Repeated lane equalization fields for lanes 0-15 must stay structurally identical except for the lane number; hand edits risk lane-specific drift.
- `BIF_BX0_BIF_DOORBELL_INT_CNTL` combines status bits, clear bits, enable bits, and disable bits in one register. Read-modify-write consumers must avoid preserving stale clear bits or accidentally disabling interrupt delivery.
- `BIF_BX0_BIF_RB_CNTL` combines enable, size, writeback, arbitration, FLR reset behavior, and overflow clear. Consumers need to treat write-one-to-clear or pulse-style bits carefully if the hardware defines them that way.
- This is a generated header. Cosmetic renames or value reformatting can break generated-code parity and out-of-tree code even when numeric values appear equivalent.

## Unresolved Cross-Chunk References

- Lines before 7327 contain the start of `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL` and the early VF7 PCI/MSI definitions. This chunk begins with only the trailing `MSIX_FUNC_MASK_MASK` and `MSIX_EN_MASK`.
- The full `BIF_CFG_DEV0_EPF0_VF7` block begins in earlier chunks; only its tail is visible here.
- Lines after 9855 contain the masks for `RCC_DEV0_0_RCC_BACO_CNTL_MISC` and the rest of the `nbif_rcc_dev0_BIFDEC1` block. This chunk ends after the two `RCC_BACO_CNTL_MISC` shifts and before their masks.
- The include guard, license preamble, and top-level generated-file context are outside this range.
- Hardware semantics such as exact reset values, access types, write-one-to-clear behavior, and whether a field is PF-only/VF-visible are not encoded in this shift/mask header.
- The source generator or register database that produced these constants is not present in the chunk, so this report can validate local structure and consumer patterns but not the upstream reason for each field.


### chunk_25cc9f8609da_0005 lines 9856-12259

# Chunk Research: chunk_25cc9f8609da_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 9856-12259

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header segment. It contains 2,156 preprocessor `#define` entries and address-block comments, with no functions, types, executable statements, or include directives. The chunk begins in the tail of `RCC_DEV0_0_RCC_BACO_CNTL_MISC` masks, then covers several register groups:

- `RCC_DEV0_0_*` root/route/config control registers for VDM, PCIe margining, GPU IOV, console IOV, peer ranges, bus controls, host bus number capture, peer framebuffer offsets, requester ID restore, LTR, and multi-host arbitration.
- `nbif_rcc_dev0_epf0_BIFDEC2` MSI-X vector table style macros for EPF0 graphics MSI-X vectors and PBA.
- `nbif_rcc_strap_BIFDEC1` strap fields for global RCC straps, port straps, and EPF0/EPF1 function straps.
- `nbif_bif_bx_pf_BIFPFVFDEC1` PF0 fields for BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush controls, GPU HDP flush request/done bits, transaction pending status, and PF mailbox buffers/control/interrupts.
- `nbif_rcc_dev0_epf0_BIFPFVFDEC1` EPF0 PF/VF decode fields for RCC error logging, doorbell aperture enable, config memory size, reserved config, and IOV function identification.
- `nbif_gdc_GDCDEC` and `nbif_gdc_s2a_GDCS2A_DEC` GDC arbitration, clock/power gating, ATDMA, S2A doorbell entry controls, common doorbell control, and NBIF graphics doorbell status.
- Start of `nbif_bif_cfg_dev0_epf2_bifcfgdecp`, defining PCI config-space field masks for EPF2 from vendor/device IDs through PCIe capabilities, MSI/MSI-X, vendor-specific capability headers, and part of AER uncorrectable error status/mask.

## APIs

The API surface is entirely macro-based. Each register field is exposed as:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the raw bitmask with an `L` integer suffix.

Consumers combine these with register addresses from companion `*_d.h` headers and AMDGPU register helpers. The common usage pattern is to extract a field with `(value & FIELD_MASK) >> FIELD__SHIFT`, or build a register value by shifting and masking a field value. This header itself does not provide read/write helpers or encode/decode functions.

The visible macro namespaces imply hardware-facing APIs for:

- PCIe root/control behavior: payload/read request size overrides, root error logging, completion handling, requester IDs, bus numbers, peer routing ranges, and link controls.
- PCIe and platform capabilities: VDM support, margining capabilities, LTR, MSI/MSI-X, PCIe device/link capabilities, AER status and masking.
- Virtualization and IOV: GPU HostVM enable, console IOV mode, VF offset/stride, GPUIOV region fields, IOV function IDs, mailbox fields, and doorbell aperture controls.
- Doorbell and coherency flows: HDP coherency flush request/done bits, S2A doorbell entry controls, graphics doorbell status, and PF self-ring GPA aperture.
- Strap-derived configuration: device, port, function, BAR, link, capability, and feature defaults sampled from strap registers.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A consuming C source includes this generated mask header.
2. The compiler expands the requested field macros into integer constants.
3. Runtime control flow lives in the caller that reads or writes the corresponding MMIO/config register.

The order inside the file is still meaningful for research because it follows address-block/register ordering. This chunk crosses address-block boundaries at lines 10140, 10200, 10958, 11198, 11220, 11311, and 11630. The beginning and end are partial register groups: line 9856 starts after the `RCC_BACO_CNTL_MISC` field shifts, and line 12259 cuts off before the complete `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` field set is finished.

## State

The state represented here is hardware register state, not C memory state. Important state surfaces include:

- Root/config state: `RCC_DEV0_0_RCC_RESET_EN`, `RCC_DEV0_0_RCC_VDM_SUPPORT`, margining parameter controls, GPUIOV/HostVM/console IOV controls, peer register ranges, bus controls, config aperture sizing, XDMA bounds, bus number lists, peer framebuffer offsets, dev/function lists, link controls, requester ID restore, LTR, and MH arbitration.
- MSI-X state: EPF0 graphics MSI-X vector address/data/control fields and PBA bits.
- Strap state: `RCC_STRAP0_*` fields carry sampled hardware defaults for BIF/RCC features, port/link behavior, advertised PCIe capabilities, BAR sizing, MSI/MSI-X properties, ACS/ATS/PASID/PRI-like feature exposure, and EPF0/EPF1 function defaults.
- PF/VF and mailbox state: PF0 BME status, atomic error log fields, doorbell GPA aperture bounds/enables, HDP coherency request/done state, transaction pending indication, mailbox transmit/receive DWORDs, mailbox control bits, mailbox interrupt control, and VMHV mailbox bits.
- GDC/S2A state: GDC queue arbitration, clock/power gating controls, page-gating master/slave controls, ATDMA controls, S2A doorbell target/source/enables for entries 0 through 15, common doorbell controls, and NBIF graphics doorbell status.
- EPF2 PCI config state: standard PCI command/status/header/BAR/ROM/capability fields, PM capability/status, PCIe capability/device/link controls, PCIe 2.0+ capability/control/status, MSI and MSI-X capability state, vendor-specific capability headers/scratch registers, and AER uncorrectable error status/mask bits through `UNCORR_INT_ERR_MASK_MASK` at the chunk end.

## Dependencies

- This file depends on consumers knowing the matching register address definitions, usually from the sibling NBIF ASIC register definition header. The masks alone do not identify MMIO offsets.
- The macro naming convention is generated and must remain synchronized with AMD hardware XML/register databases and with companion headers for the same ASIC/IP revision.
- AMDGPU code that manipulates PCIe, SR-IOV/IOV, doorbells, mailbox, HDP flush, GDC, and capability advertisement likely depends on these exact names and bit positions.
- PCI/PCIe semantics are external dependencies for many fields: command/status bits, MSI/MSI-X capability layout, link/device capability/control/status, LTR, AER, and vendor-specific enhanced capability layout.
- Virtualization paths depend on the PF/VF mailbox, function ID, doorbell aperture, GPUIOV, HostVM, console IOV, and strap fields being interpreted consistently across driver, firmware, and hardware.

## Risks

- Boundary risk: the first two lines are only `RCC_BACO_CNTL_MISC` masks; their matching shifts are in the previous chunk. The final register group, `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`, is incomplete in this chunk and continues later.
- Width/sign risk: masks use an `L` suffix, including 32-bit-high masks such as `0xE0000000L`, `0xFFFFFFFFL`, and `0x80000000L`. On platforms where `long` width differs, consumers should use the kernel's existing unsigned register helper conventions rather than relying on signed arithmetic.
- Bitfield pairing risk: many fields appear as shift/mask pairs with mechanically related names. A typo or generated mismatch between a shift and mask would silently corrupt register programming. No validation exists in this header.
- Hardware behavior risk: macros for reset, bus-master status, requester ID restore, HDP coherency flush, mailbox interrupts, doorbell apertures, and AER masks affect ordering, visibility, interrupt routing, and error reporting. Incorrect caller-side use can create hangs, missed interrupts, stale memory visibility, or hidden PCIe errors.
- Strap interpretation risk: strap fields look like static defaults, but consumers may treat them as policy inputs for advertised capabilities or feature enables. Misinterpreting a strap bit can expose unsupported PCIe/IOV features or suppress required ones.
- Repetition risk: S2A doorbell entries 0 through 15 are mostly repeated layouts. Caller loops or generated tables must keep entry indexes aligned with the right macro names and hardware doorbell slots.

## Unresolved Cross-Chunk References

- The enclosing `RCC_DEV0_0_RCC_BACO_CNTL_MISC` register starts before line 9856; its shifts and comment header are outside this chunk.
- The complete `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` definition continues after line 12259, so later fields such as remaining uncorrectable-mask bits are not visible here.
- Register addresses, reset values, access permissions, and any read/write side effects are not in this `*_sh_mask.h` chunk. They must be resolved from companion generated register headers or hardware documentation.
- The EPF2 PCI config-space block begins here but likely continues into later chunks for correctable error, AER control, and further enhanced capability fields.
- Actual call sites that use these macros are outside this file. Driver behavior around HDP flushes, mailbox protocol, IOV setup, doorbell routing, and PCIe capability programming requires cross-reference against AMDGPU source files that include this header.


### chunk_58e81e89b963_0006 lines 12260-14849

# Chunk Research: chunk_58e81e89b963_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 12260-14849

## Scope

This chunk is part of a generated AMDGPU NBIF 6.3.1 register shift/mask header. It contains only C preprocessor constants: register-field `__SHIFT` values and bitfield `MASK` values. There are no functions, structs, enums, storage definitions, or executable control flow in this range.

The visible line range starts in the middle of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`, continues through later EPF2 PCIe extended capability field definitions, covers the full `BIF_CFG_DEV0_EPF3_*` PCI configuration-space field set, then defines several RCC/PFC NBIF address blocks and the beginning of a PCIe MSI-X table block up to the shift macro for vector 54 control.

## APIs And Exports

The exported API is the macro namespace itself. Driver code can include this header and use these constants to compose, extract, or test NBIF register fields with the usual AMD register helpers.

Main macro families visible here:

- `BIF_CFG_DEV0_EPF2_PCIE_*`: tail of endpoint function 2 PCIe AER uncorrectable error mask plus AER severity, correctable error status/mask, AER capability control, header/TLP prefix logs, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI capability/control field constants.
- `BIF_CFG_DEV0_EPF3_*`: endpoint function 3 PCI configuration and PCIe capability field constants, including vendor/device IDs, command/status, BARs, ROM, interrupt registers, vendor capability, PM capability/status, PCIe capability, device/link capability/control/status, MSI/MSI-X capability, vendor-specific extended capability, AER status/mask/severity/logging, BAR enhancement, power budget, DPA, ACS, PASID, and ARI.
- `RCC_DEV0_1_RCC_*`: RCC root/control block constants for VDM support, bus control, feature controls, link controls, requester ID restore, LTR switch control, multi-hop arbitration, and margining parameters.
- `RCC_EP_DEV0_1_*`: endpoint-side RCC/PCIe constants for scratch/control, interrupt enable/status, RX/TX controls, hidden-register decode gates, LTR, straps, DPA, PME, requester ID, AER/error controls, and link-speed straps.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*`: downstream/downstream-port constants for reserved/scratch/control, config, RX, bus, hidden-register decode, strap, error, link-speed/link-control, multi-function strap, and endpoint LTR message capture fields.
- `RCC_PFC_AMDGFX_*` and `RCC_PFC_AMDGFXAZ_*`: PFC LTR, PME restore, sticky AER/header restore, and auxiliary power override constants for two function-specific PFC blocks.
- `PCIEMSIX_VECT0_*` through partial `PCIEMSIX_VECT54_*`: MSI-X table vector fields for address low/high, message data, and control mask bit.

Macro naming follows the generated convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The `_MASK_MASK` spelling on fields such as `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK__MC_BLOCKED_TLP_MASK_MASK` is intentional: the register is named `...ERR_MASK` and the field is also named `..._MASK`.

## Control Flow

There is no runtime control flow. The chunk's "flow" is a declarative register map ordered by hardware block:

1. Continue EPF2 PCIe AER mask/severity and downstream PCIe extended capabilities.
2. Start the `nbif_bif_cfg_dev0_epf3_bifcfgdecp` address block and define EPF3 PCI/PCIe configuration-space fields from basic header fields through PCIe extended capabilities.
3. Define RCC port decode blocks for device 0, endpoint, downstream, downstream-port, and PFC variants.
4. Start the `nbif_pciemsix_0_usb_MSIXTDEC` address block and enumerate MSI-X table vectors sequentially.

Consumers impose any actual control flow by reading or writing registers, then applying these masks/shifts.

## State And Data Model

This range models hardware register state as bit positions and bit masks. Most registers are 16-bit or 32-bit PCI/PCIe fields represented with `L`-suffixed integer constants. The state categories visible include:

- PCIe AER state: uncorrectable/correctable status, masks, severity policy, first-error pointer, ECRC controls, header logs, TLP prefix logs, and sticky restore fields.
- PCIe capability state: device/link capabilities, link control/status, link speed/equalization, completion timeout, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix support, FRS, DRS, and ARI/PASID/ACS capabilities.
- Addressing/resource state: BAR size capability/control, ROM base/validation fields, MSI/MSI-X message address/data/mask/pending fields, requester ID restore.
- Power management state: PM capability/status/control, PME, power budget, DPA latency/substate allocation, PFC LTR and auxiliary power fields.
- RCC policy state: decode-to-hidden-register enables for Gen2 through Gen5, RX/TX error ignore/disable bits, link speed straps, VDM support, lane/link width and link configuration controls, feature disables, and margining controls.
- MSI-X table state: each vector has low address bits starting at bit 2, full high address and message data fields, and a control `MASK_BIT` at bit 0.

There is no owned mutable software state in this header; all state is external hardware or PCI configuration state interpreted by users of the macros.

## Dependencies

The chunk depends on the rest of the generated NBIF header for include guards, earlier address definitions, and adjacent field constants. It also depends semantically on AMDGPU register access helpers elsewhere in the driver tree, which normally combine register offsets from companion headers with these shift/mask constants.

Important local dependencies:

- The EPF2 block begins before line 12260. This chunk only includes the final four mask values of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`; earlier fields such as DLP, surprise down, poisoned TLP, flow control, completion timeout, and other AER mask bits are in the previous chunk.
- The EPF3 register field definitions likely pair with EPF3 register offset constants in a sibling `*_offset.h` file or earlier generated sections.
- The `addressBlock:` comments identify hardware blocks (`nbif_bif_cfg_dev0_epf3_bifcfgdecp`, `nbif_rcc_dev0_RCCPORTDEC`, `nbif_rcc_ep_dev0_RCCPORTDEC`, `nbif_rcc_dwn_dev0_RCCPORTDEC`, `nbif_rcc_dwnp_dev0_RCCPORTDEC`, `nbif_rcc_pfc_amdgfx_RCCPFCDEC`, `nbif_rcc_pfc_amdgfxaz_RCCPFCDEC`, `nbif_pciemsix_0_usb_MSIXTDEC`) but do not themselves define base addresses.
- The MSI-X vector block continues after this chunk. Line 14849 includes only `PCIEMSIX_VECT54_CONTROL__MASK_BIT__SHIFT`; its matching mask and vectors 55 onward are unresolved here.

## Risks And Edge Cases

- Because the file is generated and extremely repetitive, manual edits are high risk. A one-bit shift or mask error would silently misprogram PCIe/NBIF behavior.
- Boundary risk is present in this chunk: it starts and ends mid-register. Any merged report must not describe `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` or `PCIEMSIX_VECT54_CONTROL` as fully contained in this range.
- Some masks are full-width (`0xFFFFFFFFL`) and some are narrow PCI config fields (`0xFFFFL`, `0x00FFL`, etc.). Consumers must use the proper register width and access path.
- The `L` suffix assumes the usual kernel C integer handling for these generated constants. Code that casts or shifts without matching AMDGPU helper conventions could hit signedness/width issues on unusual expressions.
- Register and field names encode similar words repeatedly, especially `MASK_MASK` and duplicated EPF2/EPF3 capability blocks. Text-based refactors or search-and-replace are easy to misapply across functions or blocks.
- MSI-X vector generation is patterned; this chunk shows vectors 0 through 53 complete and vector 54 incomplete. Tools validating vector table coverage must account for following chunks.

## Unresolved Cross-Chunk References

- Previous chunk: beginning of `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` and earlier EPF2 PCIe config/capability fields.
- Previous chunk or file prologue: include guard, license, generation context, and any helper macro assumptions.
- Companion generated files: register offsets and base addresses for all field masks in this `*_sh_mask.h` header.
- Following chunk: `PCIEMSIX_VECT54_CONTROL__MASK_BIT_MASK`, vectors 55 onward, and any later address blocks or closing include guard.


### chunk_17943a2b2870_0007 lines 14850-17768

# Chunk Research: chunk_17943a2b2870_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 14850-17768

## Scope

This chunk is a generated-style NBIF 6.3.1 register field mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,016 `#define` entries for bit positions and masks. Macro names follow the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these macros with matching register address macros from `nbif_6_3_1_offset.h`.

## APIs And Data Defined

The first and largest part of the chunk exports MSI-X table field metadata for `PCIEMSIX_VECT54_CONTROL` and vectors `PCIEMSIX_VECT55` through `PCIEMSIX_VECT255`. For each complete vector in this chunk, the API exposes:

- `*_ADDR_LO__MSG_ADDR_LO`: low message-address bits, shifted by 2 and masked with `0xFFFFFFFC`.
- `*_ADDR_HI__MSG_ADDR_HI`: high 32 message-address bits.
- `*_MSG_DATA__MSG_DATA`: full 32-bit MSI-X message data.
- `*_CONTROL__MASK_BIT`: bit 0 mask control for the MSI-X vector entry.

After vector 255, the chunk defines several non-vector address blocks:

- `nbif_rcc_pfc_usb_RCCPFCDEC` and `nbif_rcc_pfc_pd_controller_RCCPFCDEC`: identical PFC field layouts for USB and PD-controller blocks. These cover LTR snoop and non-snoop latency value/scale/requirement fields, PME restore enable/status/sent flags, sticky restore status bits for PCIe errors, restored TLP header/prefix payload words, and auxiliary power override fields.
- `nbif_pciemsix_0_usb_MSIXPDEC`: `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a full 32-bit `MSIX_PENDING_BITS` field. Together these describe the pending-bit-array view for 256 MSI-X vectors.
- `nbif_rcc_shadow_reg_shadowdec`: shadow command, BAR, bridge-control, and SUC indexed-data fields: `SHADOW_COMMAND`, `SHADOW_BASE_ADDR_1`, `SHADOW_BASE_ADDR_2`, `SHADOW_IRQ_BRIDGE_CNTL`, `SUC_INDEX`, and `SUC_DATA`.
- `nbif_bif_swus_SUMDEC`: `SUM_INDEX`, `SUM_DATA`, and `SUM_INDEX_HI` fields for indexed SUM access.
- `nbif_rcc_strap_rcc_strap_internal`: `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`, comment-only placeholders for DEV1/DEV2 port straps, and the first shift definitions for `RCC_STRAP1_RCC_BIF_STRAP0`.

The DEV0 strap macros describe hardware-configured PCIe capability and identity fields: device/subsystem/vendor IDs, ARI/ACS/AER enablement, completion-abort and error-reporting policy, max payload/link width, ECRC, extended tag and format support, generation compliance/enables through Gen5, L0s/L1 latency, LTR/MSI/power-management/OBFF capability, lane equalization presets for 16 GT/s and 32 GT/s, ACS P2P behavior, power-budget table bytes, routing and reset timing, alternate protocol data, DOE/CTO/correctable-error capabilities, and downstream bus/device/function numbering.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow only indirectly through code that includes this header and conditionally programs, reads, or decodes hardware registers.

Typical consuming flow:

1. NBIF 6.3.1 code includes `nbif_6_3_1_offset.h` for register offsets and `nbif_6_3_1_sh_mask.h` for field masks/shifts.
2. Driver code uses register helper macros or explicit mask/shift operations to assemble MMIO register values.
3. Hardware state is read, written, or decoded via the corresponding NBIF register address.

The MSI-X vector and PBA blocks would usually be consumed as indexed table-like hardware state. The PFC, shadow/SUC/SUM, and strap blocks are regular register field descriptions with no visible sequencing in this file.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. It describes mutable hardware state:

- MSI-X vector state: message address, message data, and per-vector mask bit for vectors 54-255, plus PBA pending bits for all 256 vectors.
- PFC state: latency tolerance reporting, PME restore state, restored PCIe error-status bits, captured TLP header/prefix words, and auxiliary power override state for USB and PD-controller NBIF blocks.
- Shadow/SUC/SUM state: command/BAR/bridge shadow fields and indexed access windows whose actual side effects depend on the register access path outside this chunk.
- Strap state: latched PCIe identity, feature, link, error-handling, reset, ACS, power-budget, and protocol capability configuration for RCC DEV0 plus the beginning of BIF-wide strap definitions.

Because this is compile-time macro data, local memory safety is not a concern. The practical failure mode is hardware misprogramming or decode mistakes in consumers when a mask, shift, suffix, or paired offset is wrong.

## Dependencies

- The matching address and base-index constants live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`. For this slice, that file supplies offsets such as `regPCIEMSIX_VECT255_*`, `regRCC_PFC_USB_RCC_PFC_*`, `regSHADOW_COMMAND`, `regSUM_INDEX_HI`, `regRCC_STRAP1_RCC_DEV0_PORT_STRAP*`, and `regRCC_STRAP1_RCC_BIF_STRAP0`.
- Consumers depend on AMDGPU/NBIF register access helpers that expect the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling.
- The MSI-X vector macros depend on the repeated table layout established in earlier chunks for vectors 0-54; this chunk continues that pattern through vector 255.
- The PFC USB and PD-controller blocks duplicate the same field layout under different register prefixes. Any generated-code validation should compare values across those prefixes while preserving the distinct register names.
- Similar PFC, MSI-X, shadow, SUM/SUC, and strap blocks appear in other ASIC-generation headers, but these NBIF 6.3.1 values are hardware-specific and should not be normalized against another generation without the register database.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong mask or shift can silently target the wrong hardware bit.
- Macro spelling is part of the API. Token-pasting helpers and generated register tables can break if a register or field suffix is renamed even when the numeric value is unchanged.
- Repeated MSI-X vector definitions must remain instance-aligned. Vectors 55-255 share the same four-register layout; vector 54 is only partially present in this chunk because the line range starts at its control mask.
- `ADDR_LO` masks intentionally exclude bits 0-1 via shift `0x2` and mask `0xFFFFFFFC`, while `ADDR_HI` and `MSG_DATA` are full-width fields. Consumers should not treat all vector fields as low-bit flags.
- PBA pending-bit registers are full 32-bit bitmaps. PBA register number maps to 32 MSI-X vector pending bits; using the wrong PBA index would report or clear the wrong vector group.
- Strap fields are latched hardware configuration. Treating strap macros like ordinary runtime controls may be misleading unless the consuming code knows the register is writable or shadowed for this ASIC.
- The chunk ends mid-register for `RCC_STRAP1_RCC_BIF_STRAP0`, so chunk-local completeness checks must not report missing masks as an internal inconsistency.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the heading and earlier field definitions for `PCIEMSIX_VECT54_CONTROL`; this chunk starts at only `PCIEMSIX_VECT54_CONTROL__MASK_BIT_MASK`.
- Earlier chunks define MSI-X vectors 0-54 and likely the start of the `nbif_pciemsix_0_usb_MSIXTDEC` address block. This chunk only completes the tail of that table.
- Lines after this chunk complete `RCC_STRAP1_RCC_BIF_STRAP0`, adding the remaining shift entries and all mask entries for the register, then continue into later BIF strap registers.
- The absolute MMIO offsets and base indices are not in this file; they must be resolved through `nbif_6_3_1_offset.h`.
- Comment-only placeholders for `RCC_DEV1_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP14` have no field macros in this chunk. It is unresolved whether those device strap registers are intentionally empty, reserved, or defined elsewhere.
- Runtime users of these exact field macros were not identified in this chunk. The visible direct cross-reference is the generated companion offset header rather than C call sites.


### chunk_2c323bb9a397_0008 lines 17769-20133

# Chunk Research: chunk_2c323bb9a397_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 17769-20133

## Scope

This chunk is a data-only slice of the generated NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD GPU NBIF/NBIO code. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts inside the existing `RCC_STRAP1_RCC_BIF_STRAP0` register definition, continues through strap, reset, interrupt, D-state, power-gating, DMA/SDP/SMN, performance, atomic-error, and PASID-error register fields, and ends inside the `BIF_PASID_ERR_CLR` register definition. The chunk includes 2,178 `#define` lines.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` constants give the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` constants give the raw bit mask for the same field.
- Consumers typically pair these macros with register offset macros from `nbif_6_3_1_offset.h` and field helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, or `WREG32_FIELD15_PREREG`.

Major visible register groups include:

- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`: BIF strap controls for PCIe generation disable/kill bits, expansion ROM/VGA/BIOS pins, SWUS aperture configuration, error-ignore behavior, DLF/PHY margining, vlink timing, power-break behavior, production mode, partition capability bits, and related reserved fields.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, and `RCC_DEV0_EPF2/3/4/5/6_STRAP*`: endpoint/function strap fields for device IDs, subsystem IDs, revision IDs, function class codes, MSI/MSI-X, PASID, ATS/PRI, atomics, slot/power-management capability, poisoned advisory reporting, auxiliary power, and similar PCIe capability exposure for PF/function variants.
- `nbif_bif_rst_bif_rst_regblk`: reset-control fields in `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, per-PF FLR reset controls, interrupt status/mask registers, D-state values, D3Hot-to-D0 reset controls, and USB/SHUB reset coupling.
- `nbif_bif_misc_bif_misc_regblk`: miscellaneous NBIF controls including ROM/strap BIOS control, scratch and interrupt-line registers, outstanding VC allocation, BIFC miscellaneous controls, BME error logging, LC timers, DMA attribute overrides, SDP disconnect controls, PASID checking, ATHUB activity behavior, performance counters, register-interface error policy, power-gating controls, SMN master endpoint behavior, self-ring settings, strap write control, pending checks, GMI weighted-round-robin weights, power-break request, atomic error logs, DMA MP4 errors, and PASID error log/clear fields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence runtime behavior only when included by C code that reads, writes, or updates NBIF registers.

The typical consuming flow is:

1. A NBIF/NBIO implementation includes `nbif_6_3_1_offset.h` and this matching `nbif_6_3_1_sh_mask.h`.
2. Code selects a register offset macro such as `regBIFC_MISC_CTRL0`, `regHARD_RST_CTRL`, or `regBIF_PASID_ERR_LOG`.
3. Field helper macros paste the register and field names into this header's `SHIFT` and `MASK` constants.
4. The helper masks and shifts caller-provided values, performs MMIO read/modify/write operations, or extracts field values from MMIO reads.

Because the constants are compile-time data, a bad bit position or mask does not change C control flow directly. It redirects the bit-level effect of later hardware accesses, which can change reset sequencing, PCIe capability reporting, power-state transitions, error logging, interrupt masking, PASID handling, or performance counter behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines the bit layout used by later code to interpret and modify hardware state.

Hardware state affected by consumers includes:

- Strap-derived configuration for NBIF, PCIe endpoint functions, SR-IOV/GPUIOV, PASID/ATS/PRI, MSI/MSI-X, ROM/VGA exposure, and generation/link behavior.
- Reset and recovery state for hard reset, RSMU soft reset, self soft reset, FLR, D3Hot-to-D0 reset, link reset, and per-PF reset interrupt status/masks.
- D-state and power-management state for device functions, port D-state acknowledgement, NBIF power gating, idleness counters, and power-break status/request handling.
- Error status/logging state for BME-low conditions, unsupported/poisoned/atomic transaction cases, DMA MP4 errors, PASID errors, SMN error-response data forcing, and register-interface error policy.
- Interconnect and request handling state for DMA attributes, SDP disconnect hysteresis, GSI/GMI/HRP behavior, outstanding virtual-channel allocation, GMI WRR weights, self-ring settings, and MMIO/DMA performance counters.

Several fields are clear-on-write or clear-control style by name, especially `CLEAR_*` fields in BME and atomic error logs and `BIF_PASID_ERR_CLR`. Consumers must treat these as side-effecting hardware controls rather than ordinary persistent configuration bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header with the matching offset header and uses the generated macros through SOC15 register-access helpers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies the corresponding `reg*` register offsets and `*_BASE_IDX` values. For this chunk's visible registers, many matching offsets are in the `RCC_STRAP1`, `nbif_bif_rst`, and `nbif_bif_misc` regions of that file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes the NBIF 6.3.1 offset header; any use of field-level NBIF macros from display code would need this shift/mask header or an equivalent include path.
- The macros depend on AMD register helper conventions from the amdgpu codebase, especially token-pasting helpers that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Field semantics depend on the ASIC register database that generated this file. The source database is not present in the chunk, so this report infers behavior from names and surrounding generated structure.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong hardware field while preserving compilation.
- Macro names are part of the API. Renaming, changing suffix order, or normalizing inconsistent-looking names can break token-pasting users.
- Some field names contain `MASK` as part of the hardware field name, producing macros such as `*_MASK__SHIFT` and `*_MASK_MASK`. These are intentional generated names and should not be simplified by string-based cleanup tools.
- Repeated per-function blocks must remain aligned. PF/function-specific groups for DEV0 F0-F6 often have the same bit layout with only the function suffix changed; copy/paste or regeneration drift can target the wrong function.
- Some comment-only register headings appear with no fields in this chunk, for example several strap placeholders. Tools that infer register completeness from comments alone may overcount usable APIs.
- Clear bits and log/status bits should not be treated like ordinary writable configuration. Misusing `CLEAR_*`, PASID clear, FLR status/mask, or atomic-error log fields can hide diagnostic state or acknowledge hardware conditions prematurely.
- This is not a standalone semantic unit: it starts after earlier `RCC_STRAP1_RCC_BIF_STRAP0` field definitions and ends before the full `BIF_PASID_ERR_CLR` field list.

## Unresolved Cross-Chunk References

- Lines before 17769 contain the start of `RCC_STRAP1_RCC_BIF_STRAP0`, including its comment heading and early shift definitions. This chunk only sees the last four shift fields and the mask list for that register.
- Lines after 20133 contain the remaining `BIF_PASID_ERR_CLR` fields and subsequent NBIF register definitions, so the clear-register API is incomplete in this requested range.
- The matching offsets and base indexes for these registers are in `nbif_6_3_1_offset.h`, outside this source chunk. Absolute MMIO addresses cannot be derived from this chunk alone.
- Actual read/write call sites, synchronization requirements, and hardware sequencing rules are outside this header, primarily in NBIF/NBIO implementation files and shared amdgpu SOC15 register helpers.
- The generated register database is not visible, so reserved fields, gaps, repeated layouts, and ASIC-specific strap meanings cannot be independently validated from this chunk alone.


### chunk_63a31cb05dcf_0009 lines 20134-22608

# Chunk Research: chunk_63a31cb05dcf_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 20134-22608

## Scope

This chunk is a generated-style AMD NBIF 6.3.1 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, loops, branches, or runtime statements in this range.

The range starts in the middle of `BIF_PASID_ERR_CLR`, after its register comment and after the `DEV0_F0` shift. It ends in the middle of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, after shifts through `RSVD_ENG5` and before the rest of that register's shifts and all local masks. Chunk-local analysis therefore has incomplete register groups at both boundaries.

Within the requested lines there are 2,137 `#define` directives: 1,077 visible shift macros and 1,060 visible mask macros. The mismatch is expected from the partial first and last registers.

## APIs and Register Surfaces

The API exposed by this chunk is the generated macro namespace used by AMDGPU NBIF/NBIO code. Field macros follow the usual form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are intended to be paired with matching register offset macros from `nbif_6_3_1_offset.h` and consumed through direct bit operations or helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.

Major register surfaces visible in this chunk:

- PASID and virtual-wire control tail: the end of `BIF_PASID_ERR_CLR`, `NBIF_VWIRE_CTRL`, SMN and SDP virtual-wire voltage-change disable/reset/trigger controls, posted/block-level controls, and LCLK clock/deep-sleep controls.
- SMN master and endpoint transaction controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2` define arbitration, zero-byte-enable behavior, posted-mask behavior, and multi-transaction-ID disable fields for upstream and downstream paths.
- SHUB timeout detection and sync flood surfaces: `NBIF_SHUB_TODET_*` registers expose client control/status and sync-flood bits.
- BIFC fabric and A2S controls: SDP/GMI/SST pool credit allocation, early wakeup, MMIO/DMA performance high-half counters, common count enable/FSM/value, A2S SDP port controls, software controls, miscellaneous parity or credit controls, and tag allocation registers.
- `nbif_bif_ras_bif_ras_regblk`: `BIFL_RAS_CENTRAL_CNTL`, `BIFL_RAS_CENTRAL_STATUS`, four RAS leaf control/status register pairs, IOHUB RAS interrupt control, and virtual-wire reporting from IOHUB.
- RCC downstream/downport/endpoint blocks: `RCC_DWN_DEV0_*`, `RCC_DWNP_DEV0_*`, and `RCC_EP_DEV0_*` registers cover PCIe scratch/control/config/bus/RX/TX/LTR/DPA/PME/strap/error/speed/link fields for the dev0 path.
- `nbif_rcc_dev0_BIFDEC1`: RCC error interrupt, BACO control, reset enable, VDM support, margining parameters, GPUIOV and host VM enablement, console IOV layout, peer register and framebuffer ranges, bus/config aperture controls, XDMA address fields, feature controls, bus number lists, host bus capture, dev/function lists, link controls, requester ID restore, LTR switch control, and MH arbitration.
- `nbif_bif_bx_SYSDEC`: BIF_BX1 PCIe index/data windows, SBIOS/BIOS/driver/firmware scratch registers, legacy RLC/VCE/UVD interrupt placeholders, GFX MMIO register CAM address/remap arrays, CAM completion controls, and scratch register banks.
- `nbif_bif_bx_pf_SYSPFVFDEC`: PF1 MMIO and RSMU indirect index/data windows.
- `nbif_bif_bx_BIFDEC1`: BIF_BX1 strap, MM indirect access, bus control, reset, interrupt control, clock request pad control, feature control, HDP atomic control, doorbell controls, FB enable, interrupt control, VF transaction pending, BACO control, BACO exit timers, memory type control, VF register-write/doorbell/FB enable and status bitmaps, HDP remap controls, BIF ring-buffer controls, mailbox index, MP1 interrupt control, pad controls, PCIe parameter save/restore, and S5 memory power controls.
- `nbif_bif_bx_pf_BIFPFVFDEC1`: PF1 BME status, atomic error log, self-ring doorbell aperture base/control, HDP coherency flush/invalidate controls, and the beginning of PF1 GPU HDP flush request engine bitmap.

## Control Flow

There is no executable control flow in this chunk. The only ordering is textual and generated: register comments precede groups of shift macros and mask macros, and `// addressBlock:` comments divide hardware register blocks.

The implicit consuming flow is:

1. A source file includes `nbif_6_3_1_offset.h` and this `nbif_6_3_1_sh_mask.h` header.
2. Driver code names a register field through token-pasting helpers or direct constants.
3. A value is shifted by the `__SHIFT` macro and constrained or extracted with the matching `_MASK` macro.
4. Hardware behavior occurs only when downstream code uses the computed value in MMIO, SMN, PCIE, or SOC15 reads/writes.

In-tree context visible outside this chunk shows `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly including this header with the matching offset header. Related NBIO-version implementations use the same macro families for framebuffer access enablement, interrupt control, indirect PCIe/RSMU access offsets, self-ring doorbell aperture programming, HDP flush offsets, and RAS status handling.

## State Model

This chunk describes hardware register bit layout, not software-owned state.

- Virtual-wire state includes enable/disable bits, reset delay counts, posted behavior, block levels, voltage-change set disable/reset/trigger bits, and write-trigger disable bits across SMN and SDP paths.
- Clock and power state includes NBIF LCLK MGCG enable/mode/hysteresis/disables, SRAM fine-grain clock gating, LCLK deep-sleep enables, deep-sleep allowance for ATHUB/USB, and deep-sleep timer fields.
- SMN and BIFC transport state includes arbitration, byte-enable handling, posted behavior, transaction-ID behavior, pool credit allocations, early wakeup enablement, common performance counters, A2S control fields, and tag allocation counters.
- RAS state includes central error-event/intr/link-disable controls, central status bits, leaf-level interrupt/stall/fatal/nonfatal/correctable controls, leaf status mirrors, and IOHUB RAS interrupt or virtual-wire indications.
- PCIe/RCC state includes endpoint/downstream bus controls, config controls, RX/TX/LTR and DPA fields, error control/status bits, link speed/control settings, requester IDs, bus number routing, peer memory ranges, GPUIOV/console IOV windows, host VM enablement, margining parameters, feature toggles, BACO/reset controls, and VDM support.
- BIF_BX1 system state includes indirect PCIe access windows, BIOS/SBIOS/driver/firmware scratch storage, GFX MMIO CAM mappings, interrupt control, doorbell controls and interrupts, FB enablement, VF resource enable/status bitmaps, ring-buffer base/read/write pointers, mailbox selection, pad controls, save/restore scratch state, and S5 memory power state.
- PF1 state includes self-ring doorbell aperture base/control, BME and atomic error logging, HDP coherency flush/invalidate trigger addresses, and per-engine GPU HDP flush request bits visible at the end of the chunk.

Many fields are bitmaps or repeated arrays: virtual-wire sets 0-9, RAS leaves 0-3, DPA power allocation entries 0-7, peer windows 0-3, BIOS/SBIOS/driver/FW scratch registers 0-15, CAM entries 0-7, VF bitmaps up to VF30/VF31 depending on field family, and HDP flush engines CP0-CP9/SDMA0-SDMA1 plus reserved engine bits.

## Dependencies

Direct dependencies are preprocessor-level:

- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies `reg*`, `mm*`, or `smn*` register addresses and base-index macros for the fields described here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header and the matching offset header for NBIF 6.3.1 device support.
- AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, `WREG32_PCIE`, `RREG32_PCIE`, and `SOC15_REG_OFFSET` depend on exact macro spelling for token-pasted field and register names.
- Similar NBIO implementations, especially `nbio_v7_11.c`, show how visible families like `BIF_BX1_BIF_FB_EN`, `BIF_BX1_INTERRUPT_CNTL`, `BIF_BX_PF1_DOORBELL_SELFRING_GPA_APER_*`, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` are used in runtime code.
- RAS handling in related code reads `BIFL_RAS_CENTRAL_STATUS`, extracts `BIFL_RasContller_Intr_Recv`, writes status back to clear latched conditions, and sends interrupt EOI through separate IOHC registers.

Visible address-block transitions:

- `nbif_bif_ras_bif_ras_regblk` begins at line 20650.
- `nbif_rcc_dwn_dev0_BIFDEC1` begins at line 20885.
- `nbif_rcc_dwnp_dev0_BIFDEC1` begins at line 20938.
- `nbif_rcc_ep_dev0_BIFDEC1` begins at line 20987.
- `nbif_rcc_dev0_BIFDEC1` begins at line 21214.
- `nbif_bif_bx_SYSDEC` begins at line 21505.
- `nbif_bif_bx_pf_SYSPFVFDEC` begins at line 21781.
- `nbif_bif_bx_BIFDEC1` begins at line 21801.
- `nbif_bif_bx_pf_BIFPFVFDEC1` begins at line 22542.

## Risks and Edge Cases

- The first visible lines are a partial `BIF_PASID_ERR_CLR` group. `PASID_ERR_CLR_DEV0_F0__SHIFT` and the register comment are in the previous chunk, while the masks for F0-F6 are visible here.
- The last visible register, `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, is incomplete. The chunk includes shifts for CP0-CP9, SDMA0-SDMA1, and RSVD_ENG0-RSVD_ENG5 only; later reserved-engine shifts and all masks continue after line 22608.
- Numeric full-width masks such as `0xFFFFFFFFL` appear for data/scratch/address fields. They describe layout, not access safety; write semantics still depend on the hardware register contract.
- Several status registers are likely write-one-to-clear or write-back-to-clear in downstream code, especially RAS central/leaf status and error log/status registers. Incorrect use can lose diagnostics or fail to acknowledge hardware interrupts.
- Doorbell, HDP flush, FB enable, reset, BACO, IOV, and VF enable/status fields directly affect memory visibility, interrupt delivery, virtualization isolation, and power-state transitions when used by runtime code.
- Repeated bitmaps and arrays are prone to off-by-one or copy/paste mistakes in consumers: VF enable/status macros omit or include different top VF indices by register family, and HDP flush request/done bitmaps must line up with engine IDs.
- Register names ending in generic words like `STATUS`, `CNTL`, `DATA`, `ADDR`, or `MASK` must not be normalized or renamed; generated helper macros rely on exact token spelling.
- Manual edits are high risk because this is a generated hardware header. Numeric equality is not enough if macro names change, since in-tree helpers token-paste register and field identifiers.

## Unresolved Cross-Chunk References

- The beginning of `BIF_PASID_ERR_CLR`, including its comment and `PASID_ERR_CLR_DEV0_F0__SHIFT`, is before line 20134.
- The preceding PASID error log and atomic/DMA error log context is outside this chunk, so the relationship between PASID status and clear fields must be merged from the previous chunk.
- The complete `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` field list continues after line 22608, including additional reserved engine shifts and the matching masks.
- The corresponding `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` register appears after this chunk and is needed to understand request/done handshakes used by HDP flush code.
- Register offsets, base indices, defaults, reset values, and access type metadata are not present in this `*_sh_mask.h` slice; they must be resolved from companion generated NBIF 6.3.1 headers or the hardware register database.
- Runtime semantics for virtual-wire voltage-change handshakes, RAS clearing, RCC PCIe link/error handling, GPUIOV/VF isolation, BACO transitions, ring-buffer operation, pad controls, and HDP coherency flushes are implemented in other AMDGPU/NBIO code and cannot be proven from this macro-only chunk alone.


### chunk_da39d2d5c55b_0010 lines 22609-25025

# Chunk Research: chunk_da39d2d5c55b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 22609-25025

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header fragment. It exposes C preprocessor constants only: every register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, types, storage definitions, inline helpers, or executable control flow in this range.

The chunk starts inside the `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` definition and ends inside `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, so both boundary registers require adjacent chunks for complete field coverage.

## API Surface

The public API is the macro namespace consumed by AMDGPU/NBIF register access code. Callers combine these constants with register address definitions from companion headers to construct read/modify/write values, extract fields, poll status bits, and clear sticky hardware status.

Major macro families visible in this chunk:

- `BIF_BX_PF1_*`: PF1 HDP flush request/done, BIF transaction pending, transmit/receive mailbox buffers, mailbox control/interrupt enables, and VM-HV mailbox fields.
- `RCC_STRAP2_RCC_BIF_STRAP*`: strap fields for global BIF behavior, including PCIe generation disables, ROM/VGA/aperture controls, SWUS aperture controls, link/reset behavior, error filtering, power-management behavior, and simulation or compliance bits.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`: device 0 port strap fields covering port identity, physical/link capabilities, lane width, speed, ASPM/LTR/PM behavior, DPC/AER/ACS/ARI/PASID-related capabilities, BAR and access behavior, and port clock/power/reset policy.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: endpoint function strap fields for device/function IDs, revision IDs, function enables, subsystem IDs, MSI/MSI-X/PME/FLR/atomic/ATS/ACS/AER/PASID/resize BAR support, BAR aperture sizing, doorbell and SR-IOV VF aperture sizing, VF protection, GPUIOV VSEC revision, and related PCIe capability exposure.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*`: SION scheduler/credit constants for DMA and host paths. These define 64-bit burst-target/time-slot/credit-allocation fields split into low/high 32-bit registers across command classes `CL0` through `CL3` for DMA and `CL0` through `CL1` for host, plus control registers for virtual channels, weights, accumulation, priorities, and flush/block behavior.
- `GDC1_*`: GDC interface, queue arbitration, clock-gating, S2A misc, early wakeup, power-gating master/slave, and ATDMA misc controls.
- `GDCSOC_*`: RAS control/status constants for central status, error response control, leaf control/status, and leaf2 miscellaneous controls.
- `SHUB_*`: reset control constants for PF FLR reset, VPU/GFX driver reset, link reset, hard/soft reset, SDP port reset, and reset trailing/misc behavior.
- `GDC_S2A1_S2A_DOORBELL_*`: sixteen repeated S2A doorbell entry control registers and common/status registers. Each port entry exposes enable, AWID, fence, range offset, range size, 64-bit support disable, range-offset deduction, drop enable, and high address nibble fields.
- `A2S_*`: A2S static virtual channel, tag allocation, weighted round-robin, chain behavior, and response priority controls.
- `HST_CLK0_*`, `DMA_CLK0_*`, and `NIC400_1_*`: syshub direct reset-on-FLR/link-reset controls and NIC400 outstanding transaction override bits.
- `BIF_BX_DEV0_EPF0_VF0_*`: VF0 BME status, atomic unsupported-request logging, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, and partial GPU HDP flush request/done definitions.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names an address block or register.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks for the same fields.

Client code supplies the actual control flow by using these macros in register read/write sequences. Typical inferred flows include requesting an HDP flush and polling the corresponding done bit, writing mailbox payload DWORDs and toggling valid/ack bits, clearing logged BME/atomic status with clear bits, programming doorbell aperture and S2A range fields, or programming reset/strap-derived behavior during device initialization.

## State Modeled

The macros describe hardware register state, not software-owned state. State categories visible in this range include:

- HDP coherency flush state: CP0-CP9, SDMA0-SDMA1, and reserved engine bits for request and completion registers.
- Mailbox state: transmit and receive payload DWORDs, valid/ack handshake bits, interrupt enables, and compact VM-HV mailbox data/valid/ack fields.
- PCIe strap and capability state: boot/strap-controlled feature exposure for global BIF, port, endpoint function 0/function 1, SR-IOV/VF resources, BAR sizing, reset capabilities, power-management, and error-reporting behavior.
- Fabric scheduling state: SION and A2S virtual channel selection, time-slot and burst-target values, pool credit allocation, priority, and weighted scheduling fields.
- GDC power/reset/RAS state: clock/power gating, early wakeup, reset target selection, RAS interrupt/mask/poison/sticky status, and error response behavior.
- Doorbell routing state: per-port S2A doorbell acceptance, address range, AWID, fence generation, dropping, and 64-bit support controls.
- VF0 state: bus-master-enable low detection, unsupported atomic operation logging/clearing, doorbell self-ring GPA aperture base/size/mode, and VF-local HDP flush controls.

## Dependencies

This header fragment depends on the C preprocessor and on the naming conventions of generated AMD ASIC register headers. It is not self-sufficient for register access:

- Register address/offset macros are expected from companion `nbif_6_3_1_*_d.h` or related NBIF headers.
- Consumers need low-level AMDGPU MMIO/SMN helpers to apply these masks and shifts to hardware registers.
- The field meanings depend on NBIF, GDC, SHUB, SION, A2S, RCC strap, PCIe capability, RAS, SR-IOV, and doorbell hardware contracts.
- Several `0xFFFFFFFFL` masks expose full 32-bit payload words and rely on callers to understand split low/high 64-bit register pairs.

## Risks

- Boundary incompleteness: line 22609 begins after the first part of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`; line 25025 ends before all `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE` masks are shown.
- Generated macro drift is high impact. A wrong bit position or mask could expose the wrong PCIe capability, misconfigure doorbell routing, fail to flush HDP coherency, mishandle reset, or suppress/report incorrect RAS status.
- Many strap fields are security- or isolation-sensitive, especially SR-IOV/VF aperture sizing, VF register protection, PASID/ATS/ACS/AER, GPUIOV, BAR sizing, and doorbell controls.
- Sticky status and clear-bit pairs share a register in several places. Callers must avoid read/modify/write patterns that accidentally write clear bits or drop status.
- The SION, A2S, GDC, and doorbell repeated register patterns make copy/paste or generator errors difficult to spot manually because adjacent entries differ mostly by index.
- Empty comment-only register headings such as `RCC_STRAP2_RCC_DEV0_EPF1_STRAP20`, `RCC_STRAP2_RCC_DEV0_EPF1_STRAP21`, and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP7` indicate registers with no fields emitted in this chunk, or fields outside the chunk/generator scope. Consumers should not infer usable bit definitions from the heading alone.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `BIF_BX_PF1_GPU_HDP_FLUSH_REQ`, including the register heading and early shift fields before line 22609.
- Previous chunk also contains nearby PF1 HDP coherency control definitions preceding the PF1 flush request family.
- Next chunk is needed for the remaining `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE` mask fields after line 25025 and any following VF0 BIF/mailbox definitions.
- Whole-file synthesis should reconcile this chunk with companion address-definition headers to map these shift/mask names to concrete register offsets and with source users to distinguish read-only status bits, write-one-to-clear bits, strap readbacks, and writable programming fields.


### chunk_208bedaf99dd_0011 lines 25026-27562

# Chunk Research: chunk_208bedaf99dd_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 25026-27562

## Scope

This chunk is a middle slice of the generated NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bit positions and bit masks in NBIF virtual-function and RCC register blocks. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, after the first part of that register's shift definitions. It then completes the visible VF0 tail, covers full repeated definitions for `VF1` through `VF7`, and ends inside the early `VF8` block at `BIF_BX_DEV0_EPF0_VF8_BIF_ATOMIC_ERR_LOG`. The next chunk continues with the rest of VF8.

Visible address blocks include:

- `nbif_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`, `nbif_bif_bx_dev0_epf0_vf1_SYSPFVFDEC`, through `nbif_bif_bx_dev0_epf0_vf7_SYSPFVFDEC`.
- `nbif_rcc_dev0_epf0_vf0_BIFPFVFDEC1`, `nbif_rcc_dev0_epf0_vf1_BIFPFVFDEC1`, through `nbif_rcc_dev0_epf0_vf7_BIFPFVFDEC1`.
- `nbif_rcc_dev0_epf0_vf0_BIFDEC2`, `nbif_rcc_dev0_epf0_vf1_BIFDEC2`, through `nbif_rcc_dev0_epf0_vf7_BIFDEC2`.
- The beginning of `nbif_bif_bx_dev0_epf0_vf8_BIFPFVFDEC1`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Lines 25026-27562 contain 2,066 `#define` directives. The visible slice has 1,021 `__SHIFT` occurrences and 1,077 `_MASK` occurrences; the mismatch is expected because the chunk starts and ends mid-register.
- `VF1` through `VF7` each contribute the same repeated register-field shape. `VF0` is only the tail of its block, and `VF8` is only the beginning of its block.
- The generated constants use long integer mask literals with the `L` suffix, such as `0xFFFFFFFFL`, `0x80000000L`, and narrow masks such as `0x00000001L`.

Major visible register families are:

- HDP coherency and flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`. Flush request/done registers expose bit positions for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits `RSVD_ENG0` through `RSVD_ENG19`.
- BIF status and error logging: `BIF_BME_STATUS` has `DMA_ON_BME_LOW` and `CLEAR_DMA_ON_BME_LOW`; `BIF_ATOMIC_ERR_LOG` has unsupported-request atomic error status bits plus corresponding clear bits.
- Doorbell self-ring aperture programming: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `DOORBELL_SELFRING_GPA_APER_BASE_LOW`, and `DOORBELL_SELFRING_GPA_APER_CNTL` define full-width base fields plus enable, mode, and size fields.
- Transaction-pending state: `BIF_TRANS_PENDING` exposes master and slave pending bits.
- Mailbox data and handshaking: transmit and receive message buffer data words `MAILBOX_MSGBUF_TRN_DW0` through `DW3`, `MAILBOX_MSGBUF_RCV_DW0` through `DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`.
- VF MMIO indirection: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` define offset, aperture, high-offset, and data fields for the per-VF `SYSPFVFDEC` block.
- RCC VF controls: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- Graphics MSI-X table/PBA fields: `GFXMSIX_VECT0` through `GFXMSIX_VECT3` address low/high, message data, vector control mask bit, and `GFXMSIX_PBA` pending bits.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time register metadata consumed by C code through token-pasting field helpers.

The typical consuming flow is:

1. A driver source includes `nbif_6_3_1_offset.h` and `nbif_6_3_1_sh_mask.h`.
2. Register access code reads or writes an NBIF/RCC register using an offset macro from the offset header.
3. Field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or `WREG32_FIELD15_PREREG` paste the register and field names into the corresponding `__SHIFT` and `_MASK` constants from this header.
4. The resulting bit operations prepare values for MMIO writes or decode values from MMIO reads.

Incorrect values in this chunk can therefore alter runtime behavior indirectly by setting, clearing, or interpreting the wrong hardware bits for SR-IOV virtual functions, doorbell apertures, HDP flush signaling, mailbox handshakes, MSI-X vector state, or RCC configuration state.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register fields that consumers use to affect NBIF virtual-function state.
- State reachable through consumers includes BME/DMA enable status, atomic error latches and clear bits, doorbell aperture base and enable state, HDP coherency flush request/done state, BIF transaction-pending status, PF/VF mailbox validity and acknowledgement state, MMIO index/data aperture state, RCC SR-IOV/doorbell/memsize reporting, and MSI-X vector/PBA state.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` form a request/completion relationship at the hardware-register level. The macros do not implement polling, but consumers can use the matching engine bit positions to request and observe flush completion.
- The repeated `VF1`-`VF7` blocks are intentionally isomorphic. A mismatch in one instance's mask or shift would be hard to detect at compile time because the macro names remain valid.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header with `nbif_6_3_1_offset.h` and uses the generated field macros for NBIF setup paths such as revision ID extraction, MC access, doorbell aperture control, and doorbell range programming.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`; for the same VF register names it supplies `reg...` offsets and base indexes, while this chunk supplies the field layout.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes `nbif_6_3_1_offset.h`; field-level use of this mask header is not visible there, but any shared NBIF register tables depend on the same generated register naming contract.
- Register access relies on AMDGPU helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Other NBIO/NBIF generated headers expose similar VF register shapes for related IP versions; they are comparison points but not substitutes for the NBIF 6.3.1 contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly while corrupting hardware programming.
- Field names are part of the API. Token-pasting consumers depend on exact register names, field names, and suffix conventions.
- The repeated VF blocks must remain synchronized unless the hardware register database intentionally differentiates a VF instance.
- Full-width masks such as `0xFFFFFFFFL` and top-bit masks such as `0x80000000L` should retain their unsigned hardware meaning when consumed by C expressions. Callers must avoid sign-extension assumptions when values are promoted.
- Clear bits in `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG` are distinct from status bits. Treating clear masks as status masks, or writing status masks where clear masks are required, can leave latches uncleared or clear unintended state.
- Mailbox valid/ack fields encode a handshake. Consumers must preserve the transmit/receive directionality implied by `TRN_*` and `RCV_*`.
- MSI-X vector address low fields start at shift `0x2` with mask `0xFFFFFFFCL`, so consumers must preserve the alignment semantics rather than treating the low address as an arbitrary 32-bit value.
- The chunk starts and ends mid-register. Any local validator that expects every register to have complete shift/mask pairs will report false positives unless it accounts for cross-chunk continuation.
- Manual edits are high risk because this is a generated ASIC register header; changes should normally come from the authoritative register database or a narrowly justified hardware fix.

## Unresolved Cross-Chunk References

- Lines before 25026 contain the opening part of `BIF_BX_DEV0_EPF0_VF0_GPU_HDP_FLUSH_DONE`, including the earlier shift definitions for `CP0` through `RSVD_ENG13`.
- Lines after 27562 continue `BIF_BX_DEV0_EPF0_VF8_BIF_ATOMIC_ERR_LOG`, including the remaining masks and the rest of the VF8 register group.
- The full VF series likely continues beyond this chunk into later virtual-function instances; this chunk alone only covers complete `VF1`-`VF7` definitions plus partial `VF0` and `VF8`.
- Absolute register addresses require `nbif_6_3_1_offset.h` and the SOC15 base-address machinery; this chunk only provides field positions and masks.
- Runtime semantics for how often these VF fields are read or written are implemented outside this header in NBIF/NBIO, SR-IOV, mailbox, doorbell, MSI-X, and HDP flush paths.
- The generator source or hardware register database that explains block ordering, reserved-engine fields, and any VF-instance exceptions is not present in this chunk.


### chunk_48a7a15f228f_0012 lines 27563-30072

# Chunk Research: chunk_48a7a15f228f_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 27563-30072

## Scope

This chunk is a middle slice of a generated AMD NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bitfield positions and masks, focused on SR-IOV virtual-function register blocks under `BIF_BX_DEV0_EPF0_VF*` and `RCC_DEV0_EPF0_VF*`.

The range is data-only header content. It defines no functions, structs, enums, inline helpers, or executable statements. It starts inside the `VF8_BIF_ATOMIC_ERR_LOG` mask list and ends inside the `VF15` mailbox message-buffer receive definitions, before `VF15_MAILBOX_CONTROL`.

Visible coverage:

- Tail of the VF8 BIF/RCC block, beginning with two `BIF_ATOMIC_ERR_LOG` clear masks and then covering VF8 doorbell, HDP flush, mailbox, MM index/data, RCC config, and GFX MSI-X fields.
- Complete repeated blocks for VF9 through VF14.
- Beginning of the VF15 BIF block through `MAILBOX_MSGBUF_RCV_DW3`.

The chunk contains 2,072 `#define` lines and 382 comment/address-block lines. The visible virtual-function identifiers are VF8 through VF15.

## APIs And Data Defined

The API surface is a set of public preprocessor macros consumed by AMDGPU NBIF code and generated register helpers. Each register field generally has paired symbols:

- `<REGISTER>__<FIELD>__SHIFT`, holding the bit position.
- `<REGISTER>__<FIELD>_MASK`, holding the bit mask as a 32-bit hex literal with an `L` suffix.

Major BIF field families visible in this chunk:

- `BIF_BME_STATUS`: exposes `DMA_ON_BME_LOW` and its clear bit for complete VF9-VF15 blocks; VF8's opening fields are in the previous chunk.
- `BIF_ATOMIC_ERR_LOG`: exposes unsupported-request atomic error status bits for opcode, request-enable low, length, and non-relaxed ordering, plus clear bits at positions `0x10` through `0x13`.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW` and `DOORBELL_SELFRING_GPA_APER_CNTL`: define the self-ring doorbell GPA aperture base and control fields, including enable, mode, and size.
- `HDP_*_COHERENCY_*_CNTL`: define single-bit flush/invalidate request fields for register and memory coherency.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: define a 32-bit engine bitmap with CP0-CP9, SDMA0-SDMA1, and reserved engine bits RSVD_ENG0-RSVD_ENG19.
- `BIF_TRANS_PENDING`: defines master and slave transaction-pending status bits.
- `MAILBOX_MSGBUF_TRN_DW0..DW3` and `MAILBOX_MSGBUF_RCV_DW0..DW3`: define full-width `MSGBUF_DATA` fields for transmit and receive message-buffer doublewords.
- `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX`: visible for VF8-VF14, defining valid/ack handshakes, interrupt enables, and compact VM/HV mailbox data/status fields. VF15 versions continue after this chunk.
- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: visible for VF8-VF14, defining indexed MMIO access offset, aperture select, data, and high offset fields.

Major RCC field families visible in this chunk:

- `RCC_ERR_LOG`: invalid register access and doorbell read-access status bits.
- `RCC_DOORBELL_APER_EN`: doorbell aperture enable bit.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width configuration fields.
- `RCC_IOV_FUNC_IDENTIFIER`: function identifier bit and high `IOV_ENABLE` bit.
- `GFXMSIX_VECT0..VECT3_ADDR_LO/HI`, `MSG_DATA`, and `CONTROL`: MSI-X vector address, data, and mask-bit fields.
- `GFXMSIX_PBA`: pending-bit array fields. In this NBIF 6.3.1 chunk, each visible PBA block exposes pending bits 0 and 1.

## Control Flow

There is no runtime control flow in this chunk. The only operation performed by the source text is macro substitution during preprocessing.

The implied consuming flow is:

1. A C source such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes `nbif_6_3_1_offset.h` and this matching `nbif_6_3_1_sh_mask.h`.
2. Driver code names a register offset macro from the offset header, then uses matching `__SHIFT` and `_MASK` symbols from this header through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15_PREREG`, `RREG32_SOC15`, or `WREG32_SOC15`.
3. The helper masks and shifts values into or out of MMIO register words.

Although this chunk has no branches, bad data here can affect later control decisions in consumers. For example, incorrect pending, valid, ack, flush-done, MSI-X mask, or SR-IOV status masks could make driver code believe a hardware event is complete, pending, enabled, or disabled when the hardware register says otherwise.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware state layout for NBIF virtual-function registers.

State described by this chunk includes:

- Virtual-function bus-master-enable status and clear bits.
- Atomic operation unsupported-request error logging and clear bits.
- Per-VF self-ring doorbell aperture base, enable, mode, and size.
- HDP register/memory coherency flush and invalidate request/done state.
- GPU HDP flush request and completion bitmaps across CP, SDMA, and reserved engines.
- BIF master/slave transaction-pending flags.
- Per-VF mailbox transmit and receive payloads, valid/ack handshake bits, interrupt controls, and VM/HV compact mailbox fields.
- Indexed MMIO access state via MM index, data, and high-index registers.
- RCC SR-IOV access error status, doorbell aperture enablement, configured memory size, IOV function identity, and MSI-X vector/PBA state.

The repeated VF layout is itself an invariant: VF9 through VF14 expose the same field structure, and VF8/VF15 are partial only because this chunk begins and ends mid-block.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes this header directly, together with `nbif_6_3_1_offset.h`.
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies `reg...` register addresses and `*_BASE_IDX` values for the same register names. This chunk supplies only field layout, not register addresses.
- AMDGPU register helpers from the broader driver, including SOC15 read/write and field helper macros, depend on exact naming conventions: register-token plus field-token must match the generated macro names here.
- Similar generated NBIO/NBIF headers define neighboring ASIC revisions and related blocks. They are useful for comparison but are not interchangeable contracts for NBIF 6.3.1.
- Hardware semantics are external to the header. This file encodes generated register database facts, while actual behavior depends on the NBIF/RCC hardware implementation and the driver code that reads or writes these fields.

## Risks And Invariants

- Exact numeric fidelity is critical. A wrong shift or mask can silently corrupt MMIO field extraction or update operations.
- Name fidelity is also critical. Consumers use token-pasting helper patterns, so renaming a macro or changing field/register spelling can break compilation even if the value is unchanged.
- Each mask must align with its corresponding shift. The chunk repeatedly pairs single-bit masks such as `0x00000001L` with shift `0x0`, full-width masks with shift `0x0`, high mailbox/status masks with shifts such as `0x17` through `0x19`, and GPU HDP engine bitmap masks with shifts `0x0` through `0x1f`.
- The VF blocks are repetitive but not safe to hand-edit by copy/paste. A wrong VF number in a macro name would compile as a distinct symbol but describe the wrong virtual-function register field.
- Some fields are operational handshakes or clear-on-write style bits, such as mailbox valid/ack fields and atomic-error clear fields. Misusing their masks can clear or acknowledge the wrong condition.
- MSI-X address low fields intentionally start at shift `0x2` with mask `0xFFFFFFFCL`, implying alignment. Treating those fields as full-width address lows would include reserved low bits.
- The chunk is not independently complete: VF8 lacks the beginning of its BIF block in this range, and VF15 lacks the later mailbox, MM, and RCC definitions here.

## Unresolved Cross-Chunk References

- Lines before 27563 contain the beginning of the VF8 block, including the `VF8_BIF_BME_STATUS` definitions and most of `VF8_BIF_ATOMIC_ERR_LOG`.
- Lines after 30072 continue the VF15 block, starting with `BIF_BX_DEV0_EPF0_VF15_MAILBOX_CONTROL` at line 30073, then mailbox interrupt, VM/HV mailbox, MM index/data, RCC config, and GFX MSI-X fields.
- The file-level include guard, license, earlier PF/VF blocks, later VF blocks, and closing `#endif` are outside this chunk.
- The offset/base-index pairing for every register must be verified against `nbif_6_3_1_offset.h`; this chunk alone cannot resolve absolute MMIO addresses.
- Runtime call sites that program VF-specific mailbox, doorbell, HDP flush, or MSI-X fields are outside this generated header and must be inspected in AMDGPU NBIF/SR-IOV code to determine which of these VF8-VF15 fields are actively used.


### chunk_1f36e3a32a45_0013 lines 30073-32598

# Chunk Research: chunk_1f36e3a32a45_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 30073-32598

## Scope

This chunk is a late slice of the generated NBIF 6.3.1 shift/mask header. It defines C preprocessor constants for NBIF/RCC hardware register bitfields, using the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The range is data-only header content. It contains no functions, structs, enums, conditionals, loops, or executable statements. The visible content has 2,071 `#define` lines: 1,041 shift macros and 1,030 mask macros. The mismatch is caused by the requested range ending inside the `VF23_GPU_HDP_FLUSH_DONE` register group.

The chunk covers the tail of virtual function 15, complete repeated blocks for virtual functions 16 through 22, and the beginning of virtual function 23. The visible address-block comments include `nbif_bif_bx_dev0_epf0_vf*_BIFPFVFDEC1`, `nbif_bif_bx_dev0_epf0_vf*_SYSPFVFDEC`, `nbif_rcc_dev0_epf0_vf*_BIFPFVFDEC1`, and `nbif_rcc_dev0_epf0_vf*_BIFDEC2` for the covered VF instances, with VF15 and VF23 truncated by the chunk boundaries.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU/NBIO register access code. Each macro supplies either a bit offset or bit mask for packing, extracting, or updating fields in NBIF/RCC MMIO registers.

Visible `BIF_BX_DEV0_EPF0_VF15` content starts mid-instance and includes:

- `MAILBOX_CONTROL` handshaking fields: `TRN_MSG_VALID`, `TRN_MSG_ACK`, `RCV_MSG_VALID`, and `RCV_MSG_ACK`.
- `MAILBOX_INT_CNTL` interrupt enables for valid and ack events.
- `BIF_VMHV_MAILBOX` fields for VM/HV transmit and receive data, valid/ack bits, and transmit-ack/receive-valid interrupt enables.
- `SYSPFVFDEC` indirect MMIO access helpers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC SR-IOV/error/configuration fields and MSI-X vector table fields under `RCC_DEV0_EPF0_VF15_*`.

For each complete VF16 through VF22 block, the BIF-side definitions include:

- Bus-master/atomic status registers: `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`, including clear bits for logged atomic errors.
- Doorbell select-ring GPA aperture registers: high/low base and control fields for enable, mode, and size.
- HDP coherency flush controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`.
- Transaction pending state via `BIF_TRANS_PENDING`.
- Four transmit and four receive mailbox message-buffer dwords, each exposing a full-width `MSGBUF_DATA` field.
- Mailbox control, mailbox interrupt control, and VM/HV mailbox fields.
- `SYSPFVFDEC` MMIO index/data fields: `MM_OFFSET`, `MM_APER`, `MM_DATA`, and `MM_OFFSET_HI`.

For each complete VF16 through VF22 block, the RCC-side definitions include:

- `RCC_ERR_LOG` status bits for invalid SR-IOV register access and doorbell read access.
- `RCC_DOORBELL_APER_EN` doorbell aperture enable.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED` full-register fields.
- `RCC_IOV_FUNC_IDENTIFIER` fields for function identity and IOV enable.
- Four MSI-X vectors, each with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` fields.
- `GFXMSIX_PBA` pending-bit fields for the visible MSI-X pending array.

The VF23 content begins a new `BIFPFVFDEC1` block and includes `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell aperture base/control fields, HDP coherency flush controls, complete `GPU_HDP_FLUSH_REQ` masks/shifts, and only the first shift macros of `GPU_HDP_FLUSH_DONE` through `SDMA0`.

## Control Flow

There is no runtime control flow in this chunk. The constants affect control flow only indirectly through consumers that include the header and use token-pasted shift/mask names while reading or writing MMIO registers.

Typical consuming flow is:

1. `nbif_6_3_1_sh_mask.h` is included with the matching offset header.
2. Register helper macros paste register and field names into the `__SHIFT` and `_MASK` symbols defined here.
3. Driver code uses the shift/mask pairs to encode field values before writes, or to isolate and shift field values after reads.
4. Higher-level NBIO/SR-IOV, doorbell, HDP flush, mailbox, and MSI-X logic observes hardware status or programs hardware state through those computed MMIO values.

Because these are compile-time constants, a bad value usually does not alter local C control-flow structure. Instead, it causes later hardware programming or status reads to act on the wrong bit positions.

## State And Data Effects

This chunk has no mutable software state and performs no direct I/O. Its constants describe mutable hardware state outside the C header.

The described hardware state includes:

- Per-VF bus-master-enable and atomic error status, including write-clear style fields named `CLEAR_*`.
- Per-VF doorbell aperture enable, mode, size, and base-address fields.
- Per-VF HDP coherency flush request/done bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engine bits 0 through 19.
- Per-VF master/slave transaction pending status.
- Per-VF mailbox payload buffers, valid/ack handshakes, interrupt enables, and VM/HV mailbox data/control bits.
- Per-VF indirect MMIO index/data access state through `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC-side SR-IOV error status, doorbell aperture enable, configuration memory size/reserved registers, IOV function identifier, MSI-X vector address/data/control fields, and MSI-X pending bits.

The repeated VF16-VF22 macro blocks are intentionally instance-specific even though their field layouts are identical. The instance prefix determines which virtual function's hardware state a consumer targets.

## Dependencies

- Direct known include user for this shift/mask header:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`
- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, supplies register addresses/base indices paired with these bitfield layouts. It is included by both `amdgpu/nbif_v6_3_1.c` and `display/dc/resource/dcn401/dcn401_resource.c`.
- Consumers generally rely on exact generated symbol spelling. Register helper macros in AMDGPU/NBIO code combine offset macros, shift macros, and mask macros to perform `RREG32`/`WREG32` style MMIO access.
- The hardware register database or generator that produced this file is not present in the chunk. The generated naming, field widths, and repeated VF instance layout are therefore external contracts.

## Risks And Invariants

- Shift and mask pairs must stay aligned. A field definition is valid only when both macros describe the same bit range.
- Exact names are ABI-like within the driver source. Renaming or re-prefixing symbols such as `BIF_BX_DEV0_EPF0_VF20_GPU_HDP_FLUSH_REQ__SDMA0_MASK` can break token-pasting users or silently bind the wrong virtual function.
- Repeated VF blocks are easy to copy incorrectly. A wrong VF number in an otherwise valid macro name can compile but target the wrong virtual function's doorbell, mailbox, HDP flush, or MSI-X state.
- Full-register masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require width-safe unsigned operations in consumers.
- Status, clear, ack, pending, and interrupt-enable fields are behaviorally sensitive. Misprogramming fields named `CLEAR_*`, `*_ACK`, `*_PENDING`, `*_VALID`, or `*_INT_EN` can lose hardware events, fail to clear error state, or leave mailbox handshakes stuck.
- MSI-X vector fields split low address, high address, data, and control state. Incorrect masks can misroute interrupts or leave vectors masked/unmasked incorrectly.
- The file is generated; manual formatting or local edits in one instance block can obscure whether the repeated VF blocks still match the hardware source data.

## Unresolved Cross-Chunk References

- Lines before 30073 contain earlier `VF15_BIFPFVFDEC1` fields, including BME/atomic, doorbell, HDP flush, transaction pending, and mailbox message-buffer definitions. This chunk begins at `VF15_MAILBOX_CONTROL`, so VF15 is not complete here.
- The address-block comment for the VF15 `BIFPFVFDEC1` section is outside this chunk; only later VF15 register comments and following address-block comments are visible.
- Lines after 32598 contain the rest of `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`, including remaining shift macros and all masks for that register, plus later VF23 mailbox, SYSPFVFDEC, and RCC sections.
- Earlier and later chunks are required to confirm the complete VF15 and VF23 generated patterns and to compare them against the complete VF16-VF22 pattern in this range.
- The matching offset header is required to map these shift/mask constants to absolute MMIO register offsets; this chunk only describes bit layout.


### chunk_cb919714744f_0014 lines 32599-32806

# Chunk Research: chunk_cb919714744f_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 32599-32806

## Scope

This chunk is the final section of the generated NBIF 6.3.1 shift/mask header. It contains preprocessor constants for bit positions and masks for VF23 BIF/RCC registers, then closes the `_nbif_6_3_1_SH_MASK_HEADER` include guard with `#endif`.

There are no C functions, structs, enums, storage objects, inline helpers, runtime branches, or executable statements in this range. The API surface is entirely `#define` constants grouped by register comment markers.

The chunk starts in the middle of `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`: the register comment and earlier `CP0` through `SDMA0` shift constants are before line 32599. From there it covers transaction-pending status, VF mailbox buffers and handshakes, indirect MM index/data access registers, RCC VF error/config registers, four GFX MSI-X vector entries, the MSI-X pending-bit array, and the header terminator.

## APIs And Data Defined

The visible macro pattern is:

- `BIF_BX_DEV0_EPF0_VF23_<REGISTER>__<FIELD>__SHIFT`: field bit offset for a BIF VF23 register.
- `BIF_BX_DEV0_EPF0_VF23_<REGISTER>__<FIELD>_MASK`: field mask for the same BIF VF23 register field.
- `RCC_DEV0_EPF0_VF23_<REGISTER>__<FIELD>__SHIFT`: field bit offset for an RCC VF23 register.
- `RCC_DEV0_EPF0_VF23_<REGISTER>__<FIELD>_MASK`: field mask for the same RCC VF23 register field.

Register groups visible in this chunk:

- `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE`: completion bits for HDP flush engines. Visible lines include the `SDMA1` shift, reserved engine shifts 0-19, and masks for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines 0-19.
- `BIF_BX_DEV0_EPF0_VF23_BIF_TRANS_PENDING`: two single-bit status fields for master and slave BIF transaction-pending state.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_MSGBUF_TRN_DW0` through `DW3`: four 32-bit transmit message-buffer data words.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_MSGBUF_RCV_DW0` through `DW3`: four 32-bit receive message-buffer data words.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_CONTROL`: transmit-valid, transmit-ack, receive-valid, and receive-ack handshake bits at bit positions 0, 1, 8, and 9.
- `BIF_BX_DEV0_EPF0_VF23_MAILBOX_INT_CNTL`: interrupt-enable bits for mailbox valid and ack events.
- `BIF_BX_DEV0_EPF0_VF23_BIF_VMHV_MAILBOX`: compact VM/HV mailbox control with transmit/receive interrupt enables, 4-bit transmit and receive message data fields, valid bits, and ack bits.
- `BIF_BX_DEV0_EPF0_VF23_MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: indirect MMIO index/data fields, including low 31-bit offset, high 32-bit offset, full 32-bit data, and the high-bit aperture selector.
- `RCC_DEV0_EPF0_VF23_RCC_ERR_LOG`: invalid SR-IOV register access and doorbell read access status bits.
- `RCC_DEV0_EPF0_VF23_RCC_DOORBELL_APER_EN`: single-bit doorbell aperture enable.
- `RCC_DEV0_EPF0_VF23_RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width 32-bit configuration fields.
- `RCC_DEV0_EPF0_VF23_RCC_IOV_FUNC_IDENTIFIER`: function identifier at bit 0 and IOV enable at bit 31.
- `RCC_DEV0_EPF0_VF23_GFXMSIX_VECT0` through `VECT3`: MSI-X vector table fields for low address bits 31:2, high address, message data, and the per-vector mask bit.
- `RCC_DEV0_EPF0_VF23_GFXMSIX_PBA`: pending-bit array fields for pending bits 0 and 1.

Within the requested range there are 159 `#define` lines: 74 shift constants and 89 mask constants. The count is intentionally unbalanced because the first register is split across the chunk boundary; earlier shift constants for the `GPU_HDP_FLUSH_DONE` fields are outside this range.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor also has no conditional logic inside the requested range beyond the final unconditional `#endif` that terminates the file-level include guard opened earlier in the header.

The only meaningful ordering is generated register-map order:

1. Finish the `GPU_HDP_FLUSH_DONE` field layout started before this chunk.
2. Define VF23 BIF transaction status and mailbox data/control fields.
3. Switch to the `nbif_bif_bx_dev0_epf0_vf23_SYSPFVFDEC` address block and define indirect MM index/data field layouts.
4. Switch to the `nbif_rcc_dev0_epf0_vf23_BIFPFVFDEC1` address block and define RCC error, doorbell, memory-size, reserved, and IOV identifier field layouts.
5. Switch to the `nbif_rcc_dev0_epf0_vf23_BIFDEC2` address block and define MSI-X vector table and PBA field layouts.
6. Close the header guard.

Runtime sequencing such as polling flush completion, checking transaction-pending status, acknowledging mailbox messages, programming MSI-X entries, or preserving reserved bits is implemented by consumers that combine these macros with register offsets and MMIO helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write registers, allocate memory, mutate driver state, take locks, or emit code by itself.

The constants indirectly describe hardware state that consumers may access:

- HDP flush completion state per command processor engine, SDMA engine, and reserved engine slot.
- BIF master/slave outstanding-transaction status.
- VF transmit and receive mailbox payload words and valid/ack handshakes.
- VM/HV mailbox interrupt-enable, message-data, valid, and ack state.
- Indirect MMIO index/data selection state for the VF23 system PF/VF decode block.
- RCC SR-IOV invalid-access and doorbell-read error status.
- Doorbell aperture enablement and reported/configured memory-size fields.
- VF identity/IOV-enable reporting.
- MSI-X vector address, message data, vector mask, and pending bits for the VF23 GFX MSI-X table.

Wrong values here would normally compile cleanly but can cause hardware-visible misprogramming: polling the wrong completion bit, failing to detect pending BIF traffic, corrupting mailbox handshakes, enabling or disabling the wrong interrupt path, or writing an incorrectly aligned MSI-X message address.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies the matching register offsets and base indices. The matching offsets show these BIF VF23 mailbox/status registers at base index 2, the `MM_INDEX`/`MM_DATA` indirect registers at base index 0, and the RCC GFX MSI-X table/PBA registers at base index 3.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes both `nbif_6_3_1_offset.h` and this shift/mask header. That C file uses the generated register macros through AMDGPU register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, and `REG_SET_FIELD`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes `nbif_6_3_1_offset.h` for DCN 4.0.1 resource register address construction; it does not include this shift/mask header in the visible include list.
- AMDGPU register helper macros depend on the naming convention that pairs `reg<REGISTER>` offset macros with `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` field macros.
- The sibling generated header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` contains closely matching VF23 BIF/mailbox/MSI-X field definitions. One visible difference is that its `RCC_DEV0_EPF0_VF23_GFXMSIX_PBA` has pending bits 0-3, while this NBIF 6.3.1 chunk exposes only pending bits 0-1.
- Hardware register metadata or the generator that produced this header is an external dependency. This chunk records bit positions and masks but not reset values, read/write permissions, write-one-to-clear behavior, volatility, timing requirements, or legal value ranges beyond mask width.

## Risks And Invariants

- Boundary risk: `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE` starts before line 32599. A per-chunk audit that expects every field to have both visible shift and mask definitions will incorrectly flag this register unless it reads the previous chunk.
- The `GPU_HDP_FLUSH_DONE` field layout is a dense 32-bit bitmap. The visible masks imply `CP0` through `CP9` occupy bits 0-9, `SDMA0` and `SDMA1` occupy bits 10-11, and reserved engines 0-19 occupy bits 12-31. Consumers must keep this aligned with the preceding `GPU_HDP_FLUSH_REQ` layout.
- Mailbox data words are full 32-bit fields, but the mailbox control and interrupt registers use sparse single-bit handshakes. Accidentally using a data mask on a control register, or mixing transmit and receive ack/valid bits, would produce silent protocol failures.
- `BIF_VMHV_MAILBOX` has multi-bit message-data fields at bits 8-11 and 16-19 plus one-bit valid/ack flags. Callers must shift and mask the 4-bit payload values before composing register writes.
- `MM_INDEX` splits the indirect offset and aperture selector into `MM_OFFSET_MASK` and `MM_APER_MASK`; overwriting bit 31 while updating the offset can redirect accesses to the wrong aperture.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED` are full-width masks. Full-register writes through these macros would need hardware-specific access permission knowledge that is not represented in this header.
- MSI-X low address fields intentionally mask off bits 1:0 (`MSG_ADDR_LO_MASK` is `0xFFFFFFFC` and shift is 2). Consumers must preserve PCI/MSI-X address alignment and must combine low and high address fields correctly.
- MSI-X vector entries 0-3 repeat the same field layout. Copy/paste or generated-name errors can target the wrong vector index while still compiling.
- The NBIF 6.3.1 PBA exposes only `MSIX_PENDING_BITS_0` and `MSIX_PENDING_BITS_1` in this chunk. Consumers or cross-family code assuming four pending bits, as seen in the sibling NBIO 2.3 header, may read nonexistent fields for this ASIC register map.
- The final `#endif` closes the entire header guard. Any chunk-level extraction or generated merge must preserve the earlier opening guard and must not add extra trailing declarations after the guard close.

## Unresolved Cross-Chunk References

- The `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_DONE` comment and the shifts for `CP0` through `SDMA0` are before line 32599.
- The corresponding `BIF_BX_DEV0_EPF0_VF23_GPU_HDP_FLUSH_REQ`, HDP coherency flush control, doorbell self-ring aperture, BIF BME status, and atomic error definitions are in the previous chunk region.
- The file-level license, include guard opening, and all earlier NBIF/RCC/VF register families are outside this requested range.
- Register addresses, base indices, and address-block base information are in `nbif_6_3_1_offset.h`, not in this shift/mask chunk.
- Actual consumers that poll HDP flush done, service VF mailboxes, handle RCC SR-IOV errors, or program MSI-X vectors are not defined here. This chunk only provides the field constants they would use.
- Hardware semantics for sticky status, clear behavior, write protection, reset defaults, and required ordering are not encoded in these macros.

