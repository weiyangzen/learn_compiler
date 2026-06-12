# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_df3dcac2a5ae_0001: lines 1-2469
- chunk_74db2e500e26_0002: lines 2470-4903
- chunk_fbf3357c6a39_0003: lines 4904-7365
- chunk_30ab5ada57d7_0004: lines 7366-9842
- chunk_180bd1d23be7_0005: lines 9843-12291
- chunk_67e121b267bc_0006: lines 12292-14761
- chunk_4f2755d2e60a_0007: lines 14762-17205
- chunk_3bf6b4dbb289_0008: lines 17206-19683
- chunk_3111135e6774_0009: lines 19684-22141
- chunk_5f991d99b51c_0010: lines 22142-24697
- chunk_054a4bb1bd8d_0011: lines 24698-27129
- chunk_e5fcd235abdb_0012: lines 27130-29605
- chunk_1650d81ba8dc_0013: lines 29606-32057
- chunk_09df5ccc8d89_0014: lines 32058-34511
- chunk_1d97c955fc73_0015: lines 34512-36956
- chunk_e885f1c66c7e_0016: lines 36957-39403
- chunk_10a86f9c2bd0_0017: lines 39404-41852
- chunk_c297c4d2069b_0018: lines 41853-44302
- chunk_4086e9f2212c_0019: lines 44303-46752
- chunk_c6a251ac9de4_0020: lines 46753-49214
- chunk_0f2b73c6c60d_0021: lines 49215-51647
- chunk_9c242d1ee5df_0022: lines 51648-54043
- chunk_6813a8024a50_0023: lines 54044-56584
- chunk_f8133e0c9431_0024: lines 56585-57899

## Synthesized Findings

### chunk_df3dcac2a5ae_0001 lines 1-2469

# Chunk Research: chunk_df3dcac2a5ae_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 1-2469

## Scope and Role

This chunk begins the generated NBIO 7.11.0 register shift/mask header for AMDGPU. It contains the copyright/license prologue, the include guard `_nbio_7_11_0_SH_MASK_HEADER`, and preprocessor constants for register fields in three address blocks:

- `nbio_iohub_nb_nbcfg_nb_cfgdec`, covering NB PCI configuration decode fields from `NB_VENDOR_ID` through `NB_DEVICE_ID_W`.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, covering the full visible root-complex PCI/PCIe configuration space for device 0 from basic PCI header fields through PCIe RTR timing data.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, beginning the parallel device 1 root-complex configuration mask set and continuing through `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` at the chunk boundary.

The file is declarative. It defines no C functions, structs, enums, variables, inline helpers, or executable control flow. Its API surface is the set of `#define` names that pair each hardware bitfield with a `__SHIFT` value and a `MASK` value.

## Visible APIs and Entry Points

- The public API is macro-only. Every register field follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, using hexadecimal integer constants suffixed with `L`.
- The NB config decode block exposes PCI identity and bridge-control masks, including `NB_VENDOR_ID`, `NB_DEVICE_ID`, `NB_COMMAND`, `NB_STATUS`, class/header/cache/latency fields, subsystem IDs, capability pointer, `NB_PCI_CTRL`, scratch registers `NBCFG_SCRATCH_0` through `_4`, `NB_PCI_ARB`, DRAM base, and `NB_INDEX_DATA_MUTEX0/1`.
- The device 0 root-complex block exposes conventional PCI type-1 configuration fields: vendor/device IDs, command/status, revision/class codes, BARs, bus-number/latency routing, I/O and memory windows, ROM base, interrupt line/pin, bridge control, power-management capability, PCIe capability, slot/root controls, and MSI/SSID/MSI-map capabilities.
- Device 0 also exposes extended PCIe capabilities: vendor-specific capability, virtual channel capability and VC0/VC1 resource registers, device serial number, advanced error reporting, TLP header/prefix logs, secondary PCIe capability, lane equalization registers for lanes 0-15, ACS, data link feature, 16 GT/s PHY/link/equalization status, margining controls/status for lanes 0-15, and RTR timing registers.
- The device 1 block starts the same generated layout as device 0. In this chunk it reaches through the first virtual-channel resource control register; later device 1 VC resource status, VC1, AER, equalization, margining, and RTR definitions are outside the line range.
- These macros are intended to be consumed with AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`, which rely on exact register-name and field-name spelling.

## State and Data Model

- There is no runtime state in this chunk. The constants model hardware register layout: bit offsets are represented by `__SHIFT`, and bit masks represent field width and location.
- Register width varies by the hardware-defined field: many PCI config fields are 8-bit or 16-bit masks (`0xFFL`, `0xFFFFL`), while full dword data and log registers use `0xFFFFFFFFL`.
- Naming encodes hierarchy and instance identity. `BIF_CFG_DEV0_RC_*` and `BIF_CFG_DEV1_RC_*` are separate macro namespaces for two root-complex device/function configuration regions.
- The dev0/dev1 repeated lane definitions encode per-lane state as independent registers rather than arrays. Examples include 8 GT/s lane equalization, 16 GT/s lane equalization, and PCIe margining lane control/status for lanes 0-15.
- Capability-list macros expose PCI/PCIe linked-list metadata fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; the actual register offsets live in the sibling `nbio_7_11_0_offset.h` header.

## Control Flow

- No control flow is implemented here. Inclusion of the header simply makes the preprocessor constants available to compilation units.
- The implicit usage pattern in consuming code is read/modify/write: read a register using an offset macro from `nbio_7_11_0_offset.h`, extract or modify a field using the matching shift/mask macro from this header, then write the register back when needed.
- Capability traversal and PCIe state interpretation happen in consumers, not in this header. This chunk only gives the bit positions needed for those operations.

## Dependencies

- This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`, which provides register addresses and base-index macros such as `regNB_NBCFG0_NB_PCI_CTRL`, `regNB_NBCFG0_NB_PCI_ARB`, and `regNB_NBCFG0_NB_INDEX_DATA_MUTEX0/1`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes both `nbio_7_11_0_offset.h` and this mask header. That file uses the broader NBIO 7.11 register definition set with SOC15 and PCIE-port access helpers.
- The macros depend on the AMDGPU register helper convention that a register token and field token can be recombined into generated mask/shift names. A spelling change in either this header or consuming code breaks macro expansion at compile time.
- The layout mirrors PCI/PCIe architectural register definitions, but the generated names are AMD-specific and tied to NBIO 7.11.0 hardware.

## Risks and Invariants

- The constants must match silicon documentation exactly. A wrong shift or mask can silently program the wrong bit, misreport PCIe link state, corrupt MSI/MSI-map setup, alter bridge routing, or break error handling.
- Some masks share overlapping-looking address semantics in PCI configuration space, especially MSI 32-bit versus 64-bit message data/address fields. Correct interpretation depends on the capability mode selected by hardware and software.
- Many fields are status or write-one-to-clear in PCIe/AER contexts. This header does not encode access semantics, so consumers must know whether a field is read-only, sticky, W1C, or read/write.
- The dev0 and dev1 blocks are largely duplicated. Manual edits are risky because a dev0/dev1 mismatch may compile cleanly while targeting only one function incorrectly.
- The line range ends inside the dev1 block, so any analysis of `BIF_CFG_DEV1_RC_*` is incomplete unless later chunks are consulted.
- Full-dword masks use signed-looking `L` suffixed constants such as `0xFFFFFFFFL`. In kernel C this is common for generated headers, but consumers should avoid assumptions about signedness and should use unsigned register variables.
- Reserved fields are given explicit masks in some PCIe capability registers. Using those masks for writes can violate reserved-bit preservation unless consumers perform read/modify/write carefully.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but its closing `#endif` is far beyond line 2469.
- Device 1 root-complex definitions continue after the chunk boundary. The next visible register after this chunk is `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_STATUS`, followed by further VC, AER, lane equalization, ACS/DLF/16GT/margining/RTR definitions analogous to device 0.
- Later address blocks in the same generated header are not visible here, so this chunk does not cover all NBIO 7.11 mask macros used by `nbio_v7_11.c`.
- Register address macros are external to this file in `nbio_7_11_0_offset.h`; this chunk cannot by itself map a field mask to an MMIO/config-space offset.
- Access policy, locking, reset sequencing, and register side effects are all implemented by consuming AMDGPU code and hardware documentation, not by this macro header.


### chunk_74db2e500e26_0002 lines 2470-4903

# Chunk Research: chunk_74db2e500e26_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 2470-4903

## Scope

This chunk is a generated NBIO 7.11 shift/mask header slice. It contains C preprocessor bitfield constants for PCI/PCIe root-complex configuration-space registers under `BIF_CFG_DEV1_RC_*` and `BIF_CFG_DEV2_RC_*` names. The range starts in the middle of the `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` block, finishes the visible `DEV1_RC` extended capability sequence, switches at line 3387 to address block `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, and then covers `DEV2_RC` from base PCI configuration fields through the start of lane margining.

The range is data-only header content. It has no structs, enums, functions, inline helpers, executable statements, includes, or include-guard boundaries. Within the requested lines there are 2,144 `#define` lines: 1,071 `__SHIFT` constants and 1,073 `_MASK` constants. The imbalance is expected because the chunk starts and ends inside register blocks. There are 288 register/address-block comment markers.

## APIs And Data Defined

- The public API surface is macro pairs named like `BIF_CFG_DEV2_RC_LINK_STATUS__LINK_SPEED__SHIFT` and `BIF_CFG_DEV2_RC_LINK_STATUS__LINK_SPEED_MASK`.
- `__SHIFT` macros provide bit positions for named fields. `_MASK` macros provide already-shifted masks, mostly with the `L` suffix expected by AMDGPU register helper macros.
- These constants are not standalone register addresses. The paired offset header, `nbio_7_11_0_offset.h`, supplies related `regBIF_CFG_DEV1_RC0_*` and `regBIF_CFG_DEV2_RC0_*` offsets. Consumers combine an offset macro with the shift/mask macros here.
- The visible `DEV1_RC` content covers virtual-channel resource status/control, device serial number, advanced error reporting, AER header/TLP-prefix logs, secondary PCIe capability, equalization controls for lanes 0-15, ACS, data link feature, 16GT PHY/link status, 16GT lane equalization, PCIe margining for lanes 0-15, and RTR data.
- The `DEV2_RC` block begins at a new address block and includes base PCI bridge configuration fields: vendor/device ID, command/status, class/revision, BARs, bus numbering, IO/memory/prefetchable limits, capability pointer, ROM, interrupt fields, bridge control, and extended bridge control.
- The `DEV2_RC` PCIe capability content includes power management, PCIe device/link/slot/root capability and control/status fields, `DEVICE_CAP2` / `DEVICE_CNTL2` / `LINK_CAP2` / `LINK_CNTL2` / `LINK_STATUS2`, MSI, SSID, MSI map, vendor-specific extended capability, virtual channels, serial number, AER, secondary PCIe, equalization, ACS, data link feature, 16GT PHY/link fields, and margining lane controls through `LANE_11_MARGINING_LANE_CNTL`.
- Repeated lane groups are intentionally regular. Standard equalization lane controls expose downstream/upstream port receiver presets and preset hints. 16GT lane controls expose `PORT_TX_PRESET` and `PORT_RX_PRESET_HINT`. Margining control/status groups expose receiver number, margin type, usage model, and payload fields.

## Control Flow

There is no runtime control flow in this chunk. The generated macros affect runtime behavior indirectly through compile-time token pasting:

1. A NBIO 7.11 source file includes `nbio_7_11_0_offset.h` and this shift/mask header.
2. Runtime code selects a register offset such as a `regBIF_CFG_DEV*_RC0_*` macro from the offset header.
3. Code reads or writes the register through AMDGPU MMIO/PCIe helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, or `WREG32_PCIE_PORT`.
4. Field extraction or update helpers paste `reg##__##field##__SHIFT` and `reg##__##field##_MASK` to use the macros in this chunk.

The chunk therefore controls bit slicing for PCIe root-complex configuration state. Incorrect definitions could affect link capability/status decoding, bridge command/status handling, MSI programming, virtual-channel setup, AER status/mask/severity handling, ACS policy bits, equalization diagnostics, 16GT status interpretation, and margining command/status handling.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- It describes hardware register state for NBIO 7.11 root-complex configuration blocks for device 1 and device 2.
- Status-style fields include PCI status bits, PCIe device/link/slot/root status bits, VC negotiation status, AER uncorrectable/correctable/root error status, lane error status, 16GT link/parity status, and margining lane status.
- Control-style fields include PCI command bits, bridge control, power-management control/status bits, PCIe device/link/slot/root control, MSI control and data fields, virtual-channel resource control, AER masks/severity/ECRC controls, ACS controls, equalization presets, 16GT controls, and margining lane controls.
- Capability-style fields expose negotiated or static hardware features, including PCIe device/link/slot/root capabilities, VC capabilities, AER capabilities, ACS capabilities, data-link feature capabilities, 16GT link capability, and margining port capability.
- Full-width diagnostic words such as serial-number DWORDs, AER header logs, and TLP-prefix logs use 32-bit masks and zero shifts.

## Dependencies

- Direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both the offset and shift/mask headers, and display resource files `dcn35_resource.c` and `dcn351_resource.c`, which include the offset header.
- The paired register offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. Its root-complex offsets use `regBIF_CFG_DEV1_RC0_*` and `regBIF_CFG_DEV2_RC0_*` spellings while this header's field names use `BIF_CFG_DEV1_RC_*` and `BIF_CFG_DEV2_RC_*`.
- AMDGPU token-pasting helpers in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` define `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, all of which require the exact `reg__field__SHIFT` and `reg__field_MASK` naming convention used here.
- Similar CGS helpers in `sources/linux/drivers/gpu/drm/amd/include/cgs_common.h` define `CGS_REG_FIELD_SHIFT`, `CGS_REG_FIELD_MASK`, `CGS_REG_SET_FIELD`, and `CGS_REG_GET_FIELD`.
- Runtime access depends on AMDGPU register access wrappers and SOC15 addressing macros outside this header. This chunk only supplies the field layout, not access type, reset value, write-one-to-clear behavior, or side-effect semantics.
- Adjacent generated NBIO 7.11 header chunks define the missing beginning/end of the cut register blocks and the rest of the file's address blocks.

## Risks And Invariants

- Exact generated-register-map fidelity is the key invariant. A wrong shift or mask compiles cleanly but extracts, clears, or sets the wrong hardware bits.
- Each field normally requires a consistent pair: `REG__FIELD__SHIFT` must agree with `REG__FIELD_MASK`. This chunk has unmatched-looking counts only because it starts and ends inside register definitions.
- Token spelling is part of the API. Changing underscores, `DEV1`/`DEV2` prefixes, `RC` naming, field names, or suffixes can break token-pasting consumers or make them target a different register family.
- `DEV1_RC` and `DEV2_RC` layouts are highly repetitive but not interchangeable. Copying a field between device blocks or from another NBIO version can silently encode a different root-complex capability.
- AER status, mask, and severity registers intentionally reuse nearly identical field names with different semantic suffixes. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` fields can invert reporting or severity behavior.
- Status fields in this header do not encode write semantics. Some hardware status bits may be write-one-to-clear or hardware-owned; the presence of a mask does not make ordinary read/modify/write safe.
- Multiword logs and serial numbers have 32-bit masks. Users must handle ordering and capture rules elsewhere; this header does not describe when the hardware snapshots log words.
- The line-range boundaries are not standalone. The first visible lines are only masks for `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL`, whose shifts begin before this chunk, and the final visible lines are only part of `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV1_RC_PCIE_VC0_RESOURCE_CNTL` is before line 2470. This report only sees its trailing mask macros and the following status block.
- The earlier portion of `DEV1_RC` base PCI and PCIe capability definitions is outside this range, so this chunk cannot fully describe device 1 root-complex configuration.
- `DEV2_RC_LANE_11_MARGINING_LANE_CNTL` continues after line 4903, followed by its status block and later lane margining definitions. This chunk only captures the beginning of that register.
- The matching numeric offsets, base indices, and address-space selection live in `nbio_7_11_0_offset.h`; this chunk has only field-level masks and shifts.
- Hardware access properties, reset values, reserved-bit requirements, and side effects are not visible in this generated mask header.
- Actual runtime call sites for most specific root-complex fields are outside the requested range; consumers may use generic AMDGPU field helpers without references visible in this chunk.


### chunk_fbf3357c6a39_0003 lines 4904-7365

# Chunk Research: chunk_fbf3357c6a39_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 4904-7365

## Scope

This chunk is a generated-style slice of the AMD NBIO 7.11.0 register shift/mask header. It is C preprocessor data only: no functions, structs, enums, globals, inline helpers, conditionals, or executable statements appear in the requested line range.

The range contains 2,131 `#define` lines: 1,065 field `__SHIFT` macros and 1,066 field `_MASK` macros. The one-extra mask count is explained by chunk boundaries: line 4904 starts inside `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`, after two shifts for that register, and line 7365 ends one line before the final `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK`.

The visible content covers:

- The tail of DEV2 root-complex PCIe lane margining and reset-time-reporting capability definitions.
- A complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block for DEV0 EPF0 PCI/PCIe config-space field definitions.
- One standalone `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` enhanced-capability list definition.
- The start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, through most of `BIF_CFG_DEV0_EPF1_LINK_STATUS2`.

## APIs And Data Defined

The public API surface is the macro namespace consumed by AMDGPU/NBIO register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask of a field.
- Register names encode PCIe config hierarchy, function identity, and capability type, for example `BIF_CFG_DEV0_EPF0_DEVICE_CNTL2__LTR_EN_MASK` or `BIF_CFG_DEV0_EPF1_LINK_STATUS__CURRENT_LINK_SPEED_MASK`.

Visible DEV2 root-complex definitions:

- `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL` starts mid-register; visible fields include `LANE_11_USAGE_MODEL`, `LANE_11_MARGIN_PAYLOAD`, and all four masks for receiver number, margin type, usage model, and margin payload.
- `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_STATUS` through `BIF_CFG_DEV2_RC_LANE_15_MARGINING_LANE_STATUS` define per-lane receiver-number, margin-type, usage-model, and margin-payload status fields.
- `BIF_CFG_DEV2_RC_PCIE_RTR_ENH_CAP_LIST`, `BIF_CFG_DEV2_RC_RTR_DATA1`, and `BIF_CFG_DEV2_RC_RTR_DATA2` define Reset Time Reporting enhanced-capability metadata plus reset, data-link-up, FLR, D3hot-to-D0, and valid fields.

Visible DEV0 EPF0 definitions cover a full PCI/PCIe endpoint-function config-space map:

- Standard PCI header fields: vendor ID, device ID, command, status, revision/programming/class codes, cache line, latency, header type, BIST, BAR1-BAR6, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor and power-management capabilities: vendor cap list, adapter ID write fields, PMI capability list, PMI capability fields, and PMI status/control fields.
- PCI Express base capability: PCIe cap list/capability fields, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X capabilities: cap-list pointers, MSI message control/address/data/mask/pending fields including 64-bit variants, and MSI-X table/PBA/message-control fields.
- PCIe vendor-specific and virtual-channel enhanced capabilities: enhanced-capability list/header fields, vendor-specific data words, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields.
- Device serial number and Advanced Error Reporting: enhanced-capability metadata, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log dwords, and TLP prefix logs.
- Resizable BAR and power-management extensions: BAR1-BAR6 capability/control fields, power-budgeting data select/data/capability, Dynamic Power Allocation capability/status/control, and DPA substate power-allocation registers 0-7.
- Secondary PCIe, lane equalization, and access-control/IOMMU-related capabilities: link control 3, lane error status, per-lane equalization control for lanes 0-15, ACS capability/control, ATS capability/control, Page Request Interface control/status/capacity/allocation, PASID capability/control, multicast capability/control/address/receive/block registers, LTR capability, and ARI capability/control.
- SR-IOV fields: SR-IOV enhanced-cap list, capability, control, status, initial/total/active VF counts, function dependency link, first VF offset, VF stride, VF device ID, supported/system page sizes, and VF BAR0-BAR5 fields.
- Data Link Feature and 16 GT/s PHY capabilities: DLF capability/status, 16GT enhanced-cap list, 16GT link cap/control/status, parity-mismatch status, and 16GT per-lane equalization control for lanes 0-15.
- Lane Margining: margining enhanced-cap list, port capability/status, and per-lane lane-margining control/status fields for lanes 0-15.
- VF resizable BAR and Reset Time Reporting: VF BAR1-BAR6 cap/control fields, RTR enhanced-cap list, and RTR data fields.

The standalone `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` defines capability ID, version, and next-pointer fields for a GPU I/O virtualization vendor-specific enhanced capability.

Visible DEV0 EPF1 definitions start a second endpoint-function config-space map. They mirror the early EPF0 standard and PCIe capability shape through:

- Standard PCI header fields from vendor ID through max latency.
- Vendor cap, adapter ID write, and PMI capability/status-control fields.
- PCIe capability, device cap/control/status, link cap/control/status, device cap/control/status 2, link cap 2, link control 2, and most of link status 2.

## Control Flow

There is no runtime control flow in this chunk. The apparent order is generated register-map order:

1. Finish an already-open DEV2 root-complex lane-margining sequence for lanes 11-15.
2. Define DEV2 root-complex Reset Time Reporting enhanced-capability fields.
3. Enter the DEV0 EPF0 config-space address block.
4. Walk standard PCI header, legacy capability list, PCIe base capability, and many PCIe enhanced capabilities for EPF0.
5. Emit a GPU I/O virtualization vendor-specific enhanced-capability-list definition.
6. Enter the DEV0 EPF1 config-space address block and begin the same standard/PCIe capability progression.

Runtime sequencing lives in consumers that include this header with the matching offset header and then use register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `REG_GET_FIELD`, `REG_SET_FIELD`, or direct mask/shift operations.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or perform I/O.

The constants indirectly describe fields that consumers may use to program or inspect NBIO PCIe state. Misprogramming through these fields can affect PCI command/status behavior, BAR decode, MSI/MSI-X setup, PCIe link speed/width/power management, error reporting, LTR, ATS/PASID/PRI, SR-IOV VF exposure, virtual channels, resizable BARs, dynamic power allocation, lane equalization, lane margining, and reset-time-reporting behavior.

Several fields are status or capability descriptors rather than mutable controls. Examples include `*_STATUS`, `*_CAP`, `*_CAP_LIST`, `*_ENH_CAP_LIST`, lane equalization status, error status, link status, and margining status fields. Other fields are controls or enables, including PCI command bits, PMI status/control bits, device/link control bits, ACS/ATS/PASID/PRI control fields, SR-IOV control fields, MSI/MSI-X enable or mask bits, and lane margining control payloads. The header itself does not encode read-only, write-one-to-clear, sticky, or side-effect semantics.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes both `nbio/nbio_7_11_0_offset.h` and this `nbio/nbio_7_11_0_sh_mask.h`, making these macros part of the NBIO 7.11.0 AMDGPU register contract.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h` provides the matching register offsets and base-index macros. This chunk supplies field-level shifts and masks only.
- Common AMDGPU register helper macros combine offset names and field names through token pasting. For example, `REG_SET_FIELD(value, REGISTER, FIELD, new_value)` depends on `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` being spelled exactly as generated here.
- The ABI-like source for these numeric constants is generated ASIC register metadata outside this repository slice. This header alone cannot prove silicon-level correctness.
- Linux PCI/PCIe core concepts provide the semantic frame for many visible fields, but this file does not call PCI core APIs; it only names hardware-backed PCI configuration fields.

## Risks And Invariants

- The central invariant is exact field pairing: every complete field definition should have a matching `__SHIFT` and `_MASK` macro with the same register and field tokens. Token-pasted consumers can fail compilation on spelling drift and can silently corrupt register values on numeric drift.
- Boundary risk: the chunk starts inside `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL`. `LANE_11_RECEIVER_NUMBER__SHIFT` and `LANE_11_MARGIN_TYPE__SHIFT` are immediately before the range, while their masks are inside the range.
- Boundary risk: the chunk ends inside `BIF_CFG_DEV0_EPF1_LINK_STATUS2`. The `DRS_MESSAGE_RECEIVED__SHIFT` is visible, but its mask is one line after the requested range.
- EPF0 and EPF1 names are highly repetitive. Copy or generator errors that swap `EPF0` and `EPF1`, omit the function qualifier, or misalign a repeated field can compile but target the wrong PCI function's configuration layout.
- Lane-based definitions for equalization and margining are also highly repetitive. Lane-number mismatches are especially easy to miss because most masks and shifts are identical across lanes.
- Many visible fields are PCIe link-training, equalization, lane-margining, error-reporting, reset-time, and virtualization controls/status bits. Incorrect constants here could cause link retraining failures, bad diagnostics, incorrect VF exposure, broken MSI/MSI-X setup, malformed error handling, or power-management/link-state issues.
- BAR, VF BAR, MSI address/data, device serial number, and log registers span multiple dwords or low/high halves. Consumers must pair the correct registers and field widths; this shift/mask slice does not express cross-register assembly rules.
- Capability-list `NEXT_PTR` fields create linked PCI/PCIe capability chains. Bad values or wrong masks could make capability discovery skip, loop, or misidentify capabilities, but chain validity is outside this macro-only chunk.

## Unresolved Cross-Chunk References

- The earlier part of `BIF_CFG_DEV2_RC_LANE_11_MARGINING_LANE_CNTL` is before line 4904, including two missing shift macros required for a complete field pair.
- DEV2 root-complex margining definitions for lanes 0-10, plus the address-block comment that introduced the DEV2 RC group, are before this chunk.
- `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK` is at line 7366, just after the requested range.
- The rest of the DEV0 EPF1 capability map, beginning with `BIF_CFG_DEV0_EPF1_MSI_CAP_LIST`, follows this chunk.
- Any later DEV0 EPF1 enhanced capabilities, later endpoint functions, final include guard closure, and file-level trailer are outside this range.
- Matching register offsets, SOC15 base-index definitions, and MMIO/PCI config access paths are in `nbio_7_11_0_offset.h` and AMDGPU runtime code, not in this chunk.
- Actual hardware sequencing for enabling MSI/MSI-X, changing PCIe link settings, programming SR-IOV, using ATS/PASID/PRI, resizing BARs, running lane equalization/margining, and clearing/logging AER state is implemented in consumer code and hardware documentation outside this header slice.


### chunk_30ab5ada57d7_0004 lines 7366-9842

# Chunk Research: chunk_30ab5ada57d7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

Line range: 7366-9842

## Scope

This chunk is a generated AMD NBIO 7.11.0 register bitfield slice. It contains preprocessor constants only: 2,119 `#define` entries describing `_SHIFT` and `_MASK` values for 352 visible register names. There are no C functions, structs, enums, storage definitions, or executable control-flow constructs in this line range.

The chunk starts in the middle of the `BIF_CFG_DEV0_EPF1_LINK_STATUS2` register: line 7366 provides only `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK`, while the corresponding field shifts and earlier masks are in the previous chunk. It ends in the middle of `BIF_CFG_DEV2_EPF0_HEADER`: lines 9841-9842 provide the two shift constants, while its mask constants continue after this chunk.

## APIs and Exports

The exported interface is a macro namespace for register field extraction and construction. Consumers combine a register offset from the paired `nbio_7_11_0_offset.h` header with these `_SHIFT` and `_MASK` constants, normally through AMDGPU helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, manual `(value & MASK) >> SHIFT`, or masked writes.

Visible exported macro groups include:

- `BIF_CFG_DEV0_EPF1_*` field constants for the latter part of endpoint function 1 configuration space.
- `BIF_CFG_DEV0_EPF2_*` field constants for endpoint function 2 configuration space, beginning at address block `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` on line 8762.
- `BIF_CFG_DEV2_EPF0_*` field constants for the beginning of device 2 endpoint function 0 configuration space, beginning at address block `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` on line 9771.

The macros follow the file-wide naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask value.
- Register comments such as `//BIF_CFG_DEV0_EPF2_DEVICE_CNTL` separate fields by hardware register but are not compiled symbols.

## Register Families Covered

For `BIF_CFG_DEV0_EPF1`, this chunk covers MSI/MSI-X, vendor-specific PCIe extended capability fields, device serial number, AER status/mask/severity/capability/log fields, resizable BAR controls, power budgeting, dynamic power allocation, secondary PCIe capability fields, lane equalization, ACS/ATS/PASID/page-request/multicast/LTR/ARI/SR-IOV/DLF/16GT PHY/margining/VF resizable BAR/RTR fields.

For `BIF_CFG_DEV0_EPF2`, this chunk starts from conventional PCI config header fields: vendor/device IDs, command/status, revision/class/cache/latency/header/BIST, base address registers, subsystem IDs, ROM base, capability pointer, interrupt/min-grant/max-latency, vendor and PMI capability blocks, PCIe capability/device/link/device2/link2 blocks, MSI/MSI-X, SATA capability and indirect data/index fields, vendor-specific PCIe capability fields, AER fields, resizable BAR, power budget, DPA, ACS, PASID, ARI, and RTR.

For `BIF_CFG_DEV2_EPF0`, this chunk includes only the beginning of the config header: vendor/device IDs, command/status, revision/interface/class/cache/latency, and the two shift constants for `HEADER`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative: register comment, field shifts, then field masks. That ordering matters for human review and generated-header diffing, but the C preprocessor exposes all macros globally after inclusion.

At runtime, control flow belongs to consumers such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio_7_11_0_offset.h` and this mask header. This chunk supplies constants used by those consumers to encode/decode hardware register fields.

## State Model

No software state is allocated or mutated here. The represented state is hardware state in NBIO/PCIe configuration registers:

- Capability-list metadata and next pointers.
- MSI/MSI-X interrupt enable, address, data, mask, and pending state.
- PCIe AER status, mask, severity, ECRC, and TLP/header log state.
- Link training/equalization, 16GT PHY, lane margining, and lane error state.
- ACS, ATS, PASID, SR-IOV, ARI, LTR, multicast, page request, DPA, and RTR capability/control/status state.
- BAR and VF BAR sizing/control state.
- Conventional PCI config header identity, class, command/status, BAR, ROM, interrupt, and capability-pointer state.

The constants do not say which fields are read-only, write-1-to-clear, sticky, strap-derived, or side-effecting. That behavior must be inferred from hardware specifications or consumer code outside this chunk.

## Dependencies

This header has a local include guard `_nbio_7_11_0_SH_MASK_HEADER` and no `#include` dependencies of its own. It depends structurally on the matching offset header because masks and shifts need a register address symbol from `nbio_7_11_0_offset.h` to be useful.

Known direct include site for this specific mask header:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.

The display resource files for DCN 3.5/3.5.1 include the matching offset header but not this mask header in the inspected tree, so this chunk's macros appear primarily tied to NBIO 7.11 AMDGPU register programming paths.

## Risks

- Boundary incompleteness: the first and last logical registers are split across chunk boundaries. A merged report should connect `BIF_CFG_DEV0_EPF1_LINK_STATUS2` with the previous chunk and `BIF_CFG_DEV2_EPF0_HEADER` with the next chunk.
- Macro mismatch risk: generated `_SHIFT` and `_MASK` constants must match the paired offset/default headers and hardware register specification. A single incorrect mask can silently corrupt neighboring bits during `REG_SET_FIELD` operations.
- Name collision risk is controlled by long register prefixes, but the macros are global preprocessor symbols once included.
- Width/sign risk is low but present: masks use `L` suffixes and include 8-, 16-, and 32-bit values. Consumers must use suitably wide unsigned types when shifting or masking.
- Hardware side effects are not documented here. AER status/log fields, MSI/MSI-X control, BAR controls, SR-IOV, ACS, PASID, and DPA fields can affect interrupt routing, PCIe error reporting, resource sizing, isolation, or power behavior when written by consumer code.
- Repetition risk: many EPF0/EPF1/EPF2 blocks share near-identical field layouts. Manual patches to generated headers are error-prone and should be avoided in favor of regenerating from the authoritative register database.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF1_LINK_STATUS2`: this chunk contains only the final `DRS_MESSAGE_RECEIVED_MASK`; the register's comment, shifts, and earlier masks are before line 7366.
- `BIF_CFG_DEV0_EPF1` start: this chunk begins partway through the endpoint-function-1 configuration-space block. Earlier conventional PCI/PCIe capability fields are in previous chunks.
- `BIF_CFG_DEV0_EPF2` continuation: this chunk includes a substantial but not complete EPF2 block. Additional EPF2 capabilities may continue after line 9842 only if they occur after the visible `DEV2_EPF0` transition in later chunks.
- `BIF_CFG_DEV2_EPF0_HEADER`: this chunk ends after `HEADER_TYPE__SHIFT` and `DEVICE_TYPE__SHIFT`; `HEADER_TYPE_MASK`, `DEVICE_TYPE_MASK`, `BIST`, BARs, adapter ID, and later DEV2/EPF0 fields continue in the next chunk.
- Whole-file integration with `nbio_7_11_0_offset.h` and any default-value header is outside this chunk and should be verified at merged-report time.


### chunk_180bd1d23be7_0005 lines 9843-12291

# Chunk Research: chunk_180bd1d23be7_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 9843-12291

## Scope

This chunk is part of a generated AMD NBIO 7.11.0 shift/mask header. It contains C preprocessor constants only: there are no functions, structs, inline helpers, branches, loops, or runtime side effects in this line range.

The visible API surface is the register-field macro convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

Within the requested lines there are 2,138 `#define` macros covering 309 visible register names. They are split between 1,418 `BIF_CFG_DEV2_EPF0_*` macros and 720 `BIF_CFG_DEV0_EPF4_*` macros. The line range starts mid-register with the mask half of `BIF_CFG_DEV2_EPF0_HEADER` and ends after `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CAP`; the following `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL` register starts on the next line outside this chunk.

## Major Register Groups

### DEV2 EPF0 PCI configuration continuation, lines 9843-10290

The chunk begins with the remaining masks for `BIF_CFG_DEV2_EPF0_HEADER`, then covers a conventional PCI/PCIe endpoint function configuration layout for `DEV2_EPF0`:

- Base PCI identity and resource fields: `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- Vendor and power-management capability fields: `VENDOR_CAP_LIST`, `ADAPTER_ID_W`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability and link/device control fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, address/data/mask/pending registers for 32-bit and 64-bit MSI layouts, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- SATA-style capability and indirect data port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, and `SATA_IDP_DATA`.

These macros expose bit positions for common PCI command/status flags, payload and request sizes, error reporting enables, link speed/width, ASPM, link training state, slot/electromechanical fields, atomic operations, TPH/LTR/OBFF, MSI vector layout, and MSI-X table/PBA descriptors.

### DEV2 EPF0 extended capabilities, lines 10319-11472

The `DEV2_EPF0` section continues into extended PCIe capability blocks:

- Vendor-specific extended capability: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, and two scratch registers.
- Virtual-channel capability and resource controls: `PCIE_VC_ENH_CAP_LIST`, port VC capability/control/status, and VC0/VC1 resource capability/control/status.
- Advanced Error Reporting: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability control, header logs, and TLP prefix logs.
- BAR enhanced capability: `PCIE_BAR_ENH_CAP_LIST` plus `PCIE_BAR1_CAP/CNTL` through `PCIE_BAR6_CAP/CNTL`.
- Power and dynamic power allocation: `PCIE_PWR_BUDGET_ENH_CAP_LIST`, power-budget select/data/capability fields, `PCIE_DPA_ENH_CAP_LIST`, `DPA_CAP`, latency indicator, status, control, and substate power allocation registers 0 through 7.
- Secondary PCIe capability and lane equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, and `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL`.
- Isolation and address-space features: ACS capability/control, PASID capability/control, LTR capability, ARI capability/control, and Data Link Feature capability/status.
- 16 GT/s physical-layer capability: `PCIE_PHY_16GT_ENH_CAP_LIST`, `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, parity mismatch status registers, and lane 0 through lane 15 16 GT/s equalization controls.
- PCIe margining and readiness-time reporting: margining enhanced capability, port cap/status, lane 0 through lane 15 margining control/status pairs, RTR enhanced capability, and `RTR_DATA1/2`.

This is the densest part of the chunk. It describes status and control fields for PCIe error containment, link training, lane equalization, margining, ACS/PASID/ARI/LTR negotiation, BAR sizing metadata, and power management capability reporting.

### DEV0 EPF4 PCI configuration start, lines 11473-12291

Line 11473 starts a new generated address-block comment, `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, and the macros switch to `BIF_CFG_DEV0_EPF4_*`.

Visible `DEV0_EPF4` groups mirror the earlier endpoint-function layout but only through the beginning of the enhanced BAR block within this chunk:

- PCI identity and command/status fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR, subsystem, ROM, capability pointer, and interrupt fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- Vendor and PM capability fields: `VENDOR_CAP_LIST`, `ADAPTER_ID_W`, `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe device/link capabilities and controls: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X and SATA capability fields: the same message, mask, pending, table, PBA, SATA cap, and IDP fields visible for `DEV2_EPF0`.
- Vendor-specific and AER fields: vendor-specific extended capability, AER capability, uncorrectable/correctable status and masks, severity control, header logs, and TLP prefix logs.
- BAR enhanced capability through `PCIE_BAR6_CAP`. The control fields for BAR6 begin after the requested line range.

## Control Flow and State

There is no C control flow in this chunk. Runtime control flow is entirely external: AMDGPU code includes this header, combines these shifts/masks with register offsets, and uses register access helpers such as `RREG32*`, `WREG32*`, `REG_SET_FIELD`, and `REG_GET_FIELD`.

The represented state is hardware configuration space and PCIe capability state, not software-owned memory:

- Configuration state: command enables, BAR sizing/control, ROM base, subsystem IDs, MSI/MSI-X table configuration, power-management controls, ACS/PASID/ARI/DLF enables, VC resource controls, DPA controls, and lane/margining controls.
- Status state: PCI status/error bits, link status/training bits, AER uncorrectable/correctable status, VC negotiation and arbitration status, MSI pending bits, DPA status, data-link feature status, parity mismatch status, lane error status, margining status, and readiness-time validity.
- Descriptor or metadata state: capability IDs, versions, next pointers, MSI/MSI-X vector and table metadata, BAR supported-size fields, AER header/TLP-prefix logs, vendor-specific scratch fields, and PCIe link/device capability values.

## Dependencies

- This chunk depends on the outer include guard and generated-file context from earlier in `nbio_7_11_0_sh_mask.h`.
- It is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`, which supplies register addresses such as `regBIF_CFG_DEV0_EPF4_0_*`; this file supplies only field shifts and masks.
- The matching NBIO 7.11.0 runtime consumer in this repository is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio_7_11_0_offset.h` and `nbio_7_11_0_sh_mask.h`. That C file primarily uses other NBIO fields in the same generated headers; the macros in this chunk are part of the same public register definition surface.
- Display resource code under `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/` and `dcn351/` includes the NBIO 7.11.0 offset header but not this mask header in the visible include search.
- Semantic interpretation depends on the PCI/PCIe configuration-space contract and AMD NBIO hardware documentation. The macro names identify fields but do not encode access type, reset value, write-one-to-clear behavior, or hardware sequencing requirements.

## Risks

- This is generated hardware contract data. Manual changes can break PCIe configuration, interrupt delivery, error reporting, link training, or capability discovery while still compiling cleanly.
- Several masks use bit 31, for example `0x80000000L`, and many masks cover 32-bit fields. Consumers should continue using unsigned 32-bit register values and existing AMDGPU bitfield helpers to avoid signedness or truncation mistakes.
- The same macro style is used for read-only capability bits, writable control bits, sticky status bits, and log registers. Call sites must know the register access semantics externally.
- AER, ACS, PASID, ARI, DPA, margining, 16 GT/s equalization, FLR, and D3/D0 timing fields can affect reliability, isolation, peer-to-peer routing, error containment, and PCIe link behavior. Incorrect writes may cause device reset, failed training, hidden errors, or broken interrupt routing.
- The `DEV2_EPF0` and `DEV0_EPF4` sections are highly repetitive but not guaranteed to be interchangeable. Copying offsets or field names between endpoint functions without checking the matching offset header can target the wrong function or capability instance.
- Chunk-local processing is risky because the range starts and ends on partial register boundaries.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV2_EPF0_HEADER__HEADER_TYPE__SHIFT`, `BIF_CFG_DEV2_EPF0_HEADER__DEVICE_TYPE__SHIFT`, and the `//BIF_CFG_DEV2_EPF0_HEADER` comment are immediately before line 9843.
- Earlier `DEV2_EPF0` PCI identity fields such as vendor/device ID, command/status, revision/class, cache-line, and latency are outside this chunk.
- `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL` starts at line 12292 after this chunk, and subsequent `DEV0_EPF4` power-budget/DPA/secondary/ACS/PASID/LTR/ARI/DLF/16GT/margining/RTR definitions likely continue in later chunks.
- Register addresses and base-index definitions are outside this mask header in the matching NBIO 7.11.0 offset header.
- Runtime access semantics and sequencing are unresolved from this generated header alone and must be inferred from AMDGPU call sites plus hardware documentation.


### chunk_67e121b267bc_0006 lines 12292-14761

# Chunk Research: chunk_67e121b267bc_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 12292-14761

## Scope

This chunk is a generated NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,139 `#define` entries across 322 register comment blocks. The macro convention is the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field's low bit, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these field definitions with the matching register-address constants in `nbio_7_11_0_offset.h`.

## APIs And Data Defined

The exported API is a compile-time bitfield map for NBIO/BIF PCI configuration registers.

- The chunk starts inside the `BIF_CFG_DEV0_EPF4` PCIe extended capability area. It includes the tail of BAR6 control and then power-budget, dynamic power allocation, ACS, PASID, ARI, and reset-time-reporting fields.
- Full `addressBlock` sections are present for `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`. Each section describes a PCI config-space function layout for `BIF_CFG_DEV2_EPF3` and `BIF_CFG_DEV2_EPF4`.
- The `DEV2_EPF3` and `DEV2_EPF4` blocks include standard PCI identity and header fields: vendor/device IDs, command/status, revision/class code, cache/latency/header/BIST, BAR1-BAR6, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list fields.
- The same full blocks include PCI power-management, PCIe capability, device/link capability and control/status, second-generation PCIe device/link capability and control/status, MSI, MSI-X, SATA capability/IDP registers, vendor-specific extended capabilities, advanced error reporting, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, and reset-time-reporting fields.
- The chunk ends in a partial `nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp` section. Visible `BIF_CFG_DEV2_EPF5` fields cover identity/header/BAR/capability-pointer basics, power-management capability/status, PCIe capability, device capability/control/status, and the beginning of `LINK_CAP`.

The repeated `DEV2_EPF3`, `DEV2_EPF4`, and `DEV2_EPF5` layouts are part of the public macro surface. Even when field layouts match across endpoint functions, the function suffix in each macro name selects a distinct hardware configuration-space register.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through C code that tests, sets, clears, or decodes hardware register fields.

Typical consuming flow:

1. NBIO 7.11 implementation code includes `nbio_7_11_0_offset.h` for register addresses and `nbio_7_11_0_sh_mask.h` for field masks and shifts.
2. Driver code uses AMDGPU register helpers such as field-setting and field-getting macros, or direct mask/shift operations, to compose values for MMIO/config-space accesses.
3. Hardware state changes happen outside this header when those values are written to the matching BIF/NBIO registers.

The visible constants mostly describe PCI configuration-space semantics: command/status behavior, BAR sizing, PME and D-state fields, PCIe link/device negotiation fields, MSI/MSI-X tables, AER status/masks/severity, and extended capabilities such as ACS, PASID, ARI, DPA, and power budgeting.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state owned by NBIO/BIF:

- PCI command/status fields control or report I/O, memory, bus mastering, error response, interrupt-disable, capability-list presence, error status, and transaction-related state.
- Power-management fields encode D-state selection, PME enable/status, power data selection/scale, and capability bits such as D1/D2 support and auxiliary-current support.
- PCIe device and link fields describe max payload/read-request sizing, relaxed ordering, no-snoop, FLR initiation/capability, link speed/width, ASPM/power-management controls, retraining, common-clock, link bandwidth notification, DL active, and link training/status.
- MSI/MSI-X fields describe message control, message address/data, mask/pending bits, table offsets, PBA offsets, and BIR selectors.
- AER fields expose uncorrectable/correctable error status, mask, severity, first-error pointer, ECRC controls, multiple-header recording, and header/TLP-prefix log payloads.
- ACS, PASID, ARI, DPA, power-budget, and RTR fields describe optional PCIe extended-capability state used by enumeration, isolation, address-space tagging, power allocation, and reset timing.

Bad field data in this header would not corrupt memory locally, but it can cause consumers to program or interpret the wrong hardware bit. That can surface as PCI enumeration problems, broken interrupt delivery, incorrect power management, link training issues, or lost/misclassified PCIe error reporting.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes both `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h` supplies the matching `reg...`/`cfg...` address and base-index constants. This chunk only supplies field positions and masks.
- Display resource files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include the matching NBIO offset header, but the field-mask header is directly included by the NBIO implementation file found in this search.
- Macro consumers depend on exact token names. Generated AMDGPU helpers commonly rely on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names matching the register names in the offset header.
- The hardware contract is ASIC-specific. Similar BIF config-space macro families appear in other NBIO generations, but values and available fields must be treated as NBIO 7.11.0 data.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently affect an unrelated PCI config-space field.
- Macro spelling is ABI-like for the driver source. Renaming a register or field macro can break token-pasting helpers and generated register programming code even if the numeric value is unchanged.
- Repeated endpoint-function blocks must stay aligned. `DEV2_EPF3` and `DEV2_EPF4` are full repeated layouts in this chunk; `DEV2_EPF5` begins the same pattern but continues past the chunk boundary.
- Several masks are full-width or large payload masks, including BAR/base-address, MSI address/data, AER header log, TLP prefix log, and vendor-specific scratch fields. Consumers must not assume every field is a small boolean.
- Some visible registers share the same underlying PCI config dword in the offset header, while this header splits their field names by logical register. Consumers need the matching offset definitions to know address aliasing.
- This is generated-style hardware data. Manual edits risk divergence from the upstream register database and from sibling offset headers.

## Unresolved Cross-Chunk References

- Lines before 12292 contain the start of the `BIF_CFG_DEV0_EPF4` block and earlier BAR capability/control definitions. This chunk begins at `BIF_CFG_DEV0_EPF4_PCIE_BAR6_CNTL`, so the full `DEV0_EPF4` capability sequence is outside the requested range.
- The `DEV2_EPF5` block starts at line 14500 but is incomplete here. Lines after 14761 continue `BIF_CFG_DEV2_EPF5_LINK_CAP` masks and then define `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, and the remaining extended-capability sections.
- The full header include guard, earlier NBIO register groups, later NBIO register groups, and closing `#endif` are outside this chunk.
- Absolute register addresses, config/MMIO access windows, and base-index data are outside this file in `nbio_7_11_0_offset.h`.
- Runtime use sites for these exact PCI config-space macros are not visible in this chunk. The local search found the NBIO 7.11 implementation including the header, but specific direct references to the large `BIF_CFG_DEV2_EPF3/4/5` macro families appear to be indirect, generated, or absent from the searched C files.


### chunk_4f2755d2e60a_0007 lines 14762-17205

# Chunk Research: chunk_4f2755d2e60a_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 14762-17205

## Scope

This chunk is a middle slice of the generated NBIO 7.11.0 shift/mask header for AMDGPU NBIF/BIF PCI configuration registers. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include guards are introduced in this range.

The visible macros define bit positions and bit masks for PCI/PCIe configuration-space fields. The range starts in the middle of `BIF_CFG_DEV2_EPF5_LINK_CAP`, covers the rest of the `DEV2_EPF5` block, the complete `DEV2_EPF6` block, and the beginning of the `DEV0_EPF5` block through the first three fields of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`. Comments show address-block transitions at `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named `BIF_CFG_<device>_<function>_<register>__<field>__SHIFT` and `BIF_CFG_<device>_<function>_<register>__<field>_MASK`.
- The chunk contains 2,146 visible `#define` lines: 1,070 `__SHIFT` definitions and 1,076 `_MASK` definitions across 293 visible register-name groups. The mask/shift count is uneven because the requested range begins and ends inside register groups.
- Macro values are numeric bit positions, usually small hex integers such as `0x0`, `0x4`, or `0x1f`, and bit masks with an `L` suffix such as `0x00000010L` or `0xFFFFFFFFL`.
- `DEV2_EPF5` coverage includes PCIe link control/status/capability 2 registers, MSI/MSI-X registers, SATA capability and IDP registers, vendor-specific extended capability registers, AER status/mask/severity/log registers, BAR enhanced capability controls, power budgeting, DPA, ACS, PASID, ARI, and RTR data registers.
- `DEV2_EPF6` is covered as a full repeated endpoint-function block. It starts with conventional PCI configuration fields such as vendor/device IDs, command/status, class/revision, BARs, ROM base, capability pointers, interrupt/min/max latency fields, then continues through PMI, PCIe capability, device/link capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR fields.
- `DEV0_EPF5` starts another endpoint-function block. It covers conventional PCI config fields, PMI, USB-related fields `SBRN`, `FLADJ`, and `DBESL_DBESLD`, PCIe device/link capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER status/mask/severity, and ends inside AER capability-control fields.
- Common PCIe field families are repeated with identical bit positions across endpoint functions: command/status bits, `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, link speed/width, MSI enable/count/address/data fields, uncorrectable/correctable error status and mask bits, ECRC capability/enable bits, ACS source validation/P2P controls, PASID enable/execution/privileged-mode controls, and ARI next-function/function-group fields.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through code that includes this header and uses the generated constants in register read/modify/write operations.

The usual consuming flow is:

1. NBIO/PCIe driver code includes this generated `*_sh_mask.h` together with matching address/offset headers.
2. Callers read a register value from PCI configuration or MMIO-backed config space.
3. A field is extracted with the visible `_MASK` and `__SHIFT` macros, or a new value is composed by shifting into position and masking.
4. The driver writes the modified register value back through NBIO/PCIe register access helpers.

Because this file only supplies bit layout, it does not decide when errors are handled, links are retrained, MSI/MSI-X is enabled, or capabilities are advertised. Those decisions live in consumers outside this chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe mutable hardware and PCI configuration state for endpoint functions `DEV2_EPF5`, `DEV2_EPF6`, and `DEV0_EPF5`.
- State represented here includes PCI command/status enables, error reporting, power-management capability and control, PCIe device and link capabilities, link control/status, MSI/MSI-X configuration, BAR control, SATA extended capability data, vendor-specific scratch fields, AER status/mask/severity/log registers, power budgeting, dynamic power allocation substates, ACS access-control policy, PASID/ARI features, and RTR data.
- Several fields are status or log oriented, such as link training, downstream component presence, AER uncorrectable/correctable status, header logs, TLP prefix logs, DPA status, and message-received indicators.
- Other fields are control or enable bits, such as `RETRAIN_LINK`, `CLOCK_POWER_MANAGEMENT_EN`, `LTR_EN`, MSI/MSI-X enables and masks, ECRC generation/check enables, ACS enables, PASID enable, and ARI MFVC/function-group controls.

## Dependencies

- This header depends on the generated NBIO 7.11.0 register naming scheme used throughout AMDGPU. Token-pasting consumers expect the exact `BIF_CFG_*__FIELD__SHIFT` and `BIF_CFG_*__FIELD_MASK` spellings.
- Register addresses and offsets are not defined here. Consumers need the corresponding NBIO address/offset header for `nbio_7_11_0` to locate the registers that these masks describe.
- Field semantics follow PCI, PCIe, MSI/MSI-X, AER, ACS, PASID, ARI, power budgeting, DPA, and SATA extended capability layouts, plus AMD vendor-specific registers.
- Runtime access depends on AMDGPU NBIO/PCIe register access code outside this header. This chunk only provides constants for those helpers.
- The repeated endpoint-function blocks depend on surrounding chunks for complete coverage of adjacent functions and for any register groups split by chunk boundaries.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can make consumers read or update the wrong hardware field while still compiling cleanly.
- `_MASK` and `__SHIFT` definitions must stay paired by register and field. Automated checks must account for this chunk starting after the `BIF_CFG_DEV2_EPF5_LINK_CAP__*__SHIFT` lines and ending before the remaining `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL` fields.
- Repeated `DEV2_EPF5`, `DEV2_EPF6`, and `DEV0_EPF5` blocks are intentionally similar. Copy/paste or regeneration drift in only one endpoint function can create subtle per-function behavior differences.
- Masks with names ending in `_MASK_MASK`, such as `BIF_CFG_DEV2_EPF5_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, are expected because the register name and field name both contain "MASK"; they should not be normalized manually.
- Many registers expose write-sensitive control bits, interrupt mask bits, and error-status bits. Incorrect use by consumers can disable error reporting, misconfigure MSI/MSI-X, corrupt PCIe capability advertisement, or alter link/power-management behavior.
- Full-width masks such as `0xFFFFFFFFL` describe entire data/log/scratch registers and should not be treated as reserved-free payloads without checking the specific register semantics.

## Unresolved Cross-Chunk References

- Lines before 14762 contain the start of `BIF_CFG_DEV2_EPF5_LINK_CAP`, including its field `__SHIFT` definitions and early masks. This chunk begins only at `PM_SUPPORT_MASK`.
- Lines after 17205 contain the rest of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, including ECRC check and multi-header received fields, plus the remainder of the `DEV0_EPF5` block and later address blocks.
- The matching NBIO 7.11.0 offset/address header is required to map these field constants to actual register addresses.
- Runtime users that program PCIe links, MSI/MSI-X, AER, ACS, PASID, ARI, DPA, or power-budget state are outside this chunk, so access ordering, locking, reset handling, and hardware side effects cannot be verified here.
- The generator or register database that produced this header is not visible in the requested range; authoritative reserved-bit policy and endpoint-function availability must be checked outside the chunk.


### chunk_3bf6b4dbb289_0008 lines 17206-19683

# Chunk Research: chunk_3bf6b4dbb289_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 17206-19683

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The visible content defines bitfield `__SHIFT` and `_MASK` constants for PCI configuration-space registers in NBIO BIF endpoint-function blocks:

- The chunk begins in the middle of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, continues through the tail of `DEV0_EPF5` advanced-error, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR definitions.
- It then contains a full `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp` section, covering standard PCI header fields, PM/PCIe/MSI/MSI-X/SATA/vendor-specific/AER/BAR/power/DPA/ACS/PASID/ARI/SR-IOV/VF resize-BAR/RTR fields for `BIF_CFG_DEV1_EPF1_*`.
- It contains the next `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, covering the same broad endpoint-function shape for `BIF_CFG_DEV0_EPF6_*` through RTR timing data.
- It ends after the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, with only `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the start of `STATUS` visible.

The requested range has 2,128 `#define` lines: 1,067 visible shift macros and 1,061 visible mask macros. These macros cover 341 register-name prefixes. By prefix, the chunk contains 243 `DEV0_EPF5` defines, 992 `DEV1_EPF1` defines, 878 `DEV0_EPF6` defines, and 15 `DEV0_EPF7` defines.

## APIs And Data Defined

The public API surface is generated macro data for register bit extraction and composition. Names follow the local convention:

- `BIF_CFG_<device>_<function>_<register>__<field>__SHIFT` gives the low-bit position of a field.
- `BIF_CFG_<device>_<function>_<register>__<field>_MASK` gives the bit mask for that field.

Major visible register groups include:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class codes, cache-line/latency/header/BIST, BARs, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- Power management capability fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`, including PME support, D-state selection, PME status/enable, data select/scale, and bus-power clock-control flags.
- PCIe capability and link/device controls: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability 2 and link capability/control/status 2 fields.
- MSI and MSI-X capability fields: message-control flags, 32-bit and 64-bit address/data/mask/pending registers, MSI-X table and PBA BAR/offset fields.
- SATA capability/index/data fields visible for these endpoint functions.
- Vendor-specific enhanced capability fields: enhanced capability list, vendor-specific header, and two vendor-specific payload registers.
- PCIe Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Resizable BAR and VF resizable BAR fields: capability-list metadata, per-BAR supported-size masks, BAR index, total count, selected size, and upper supported-size bits.
- Power Budgeting and Dynamic Power Allocation fields: power-budget capability/data/select, DPA capability/status/control/latency indicator, and substate power allocation entries 0-7.
- Access Control Services, PASID, ARI, SR-IOV, and Readiness Time Reporting fields for the blocks where those capabilities are present.

The macros are compile-time data consumed by register access code and register-table macros. They do not themselves allocate storage or export symbols.

## Control Flow

There is no runtime control flow inside the chunk. The only ordering is generated declaration order, grouped by PCI capability and endpoint-function address block.

The typical consuming flow is indirect:

1. A C source includes `nbio_7_11_0_sh_mask.h` with the matching `nbio_7_11_0_offset.h`.
2. Driver code reads or writes an NBIO register by symbolic register name.
3. Helper macros use the `*_MASK` and `*__SHIFT` constants to extract, insert, or update fields in a 32-bit register value.
4. Hardware-visible behavior changes only when consumers use those constants in MMIO/config-space access paths.

In this repository, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` directly includes this sh/mask header and the matching offset header. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` include the matching offset header but not this sh/mask header in the visible include search.

## State And Data Effects

This chunk has no mutable software state. Its state impact is through hardware-register field definitions used elsewhere.

Consumer-visible state includes:

- PCI command/status bits such as memory access, bus mastering, SERR, interrupt disable, target/master abort status, and capability-list presence.
- PCIe link/device capability and control state such as max payload/request sizes, relaxed ordering, extended tags, no-snoop, error reporting enables, ASPM/L0s/L1 controls, link speed/width, slot clock configuration, equalization-related fields, and completion-timeout controls.
- Interrupt delivery state through MSI/MSI-X enablement, vector count, address/data, mask, pending, table, and PBA fields.
- Error reporting state through AER uncorrectable/correctable status, mask, severity, ECRC capability/control, first-error pointer, header log, and TLP prefix log fields.
- Virtualization and isolation state through ACS, PASID, ARI, SR-IOV, VF BAR, VF count, VF stride, page-size, and function-dependency fields where present.
- Power and readiness reporting state through PME, power budgeting, DPA substate allocation, and RTR reset/link-up/FLR/D3hot-to-D0 timing fields.

Because every value is a literal bit position or mask, the key invariant is that each shift aligns exactly with its mask and with the hardware register layout for NBIO 7.11.0.

## Dependencies

- Matching offsets live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk does not define register addresses.
- Direct in-tree use of this specific sh/mask header is visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`.
- The macros depend on AMDGPU register helper conventions that paste or reference names with `__SHIFT` and `_MASK` suffixes. Exact spelling is part of the API.
- Neighbor generated NBIO headers such as `nbio_7_9_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_2_0_sh_mask.h` define related ASIC generations but are not interchangeable.
- Hardware semantics come from the PCI/PCIe capability layout and AMD NBIO register database used to generate this file; the generator/source database is not present in the chunk.

## Risks And Invariants

- This is generated hardware contract data. Hand edits to a numeric mask, shift, prefix, or field name can compile cleanly while causing incorrect register programming.
- Shift and mask pairs must stay synchronized. A field whose mask does not correspond to its shift will break field extraction and update helpers.
- Suffix consistency matters. Most field pairs are `__FIELD__SHIFT` and `__FIELD_MASK`; consumers may use token pasting, so even small naming deviations can be compile-time API breaks.
- Cross-function copy/paste regularity is high. `DEV1_EPF1` and `DEV0_EPF6` repeat many PCI capability shapes, but prefixes and capability presence differ; assuming all endpoint-function blocks are identical risks using a field that is absent or differently positioned in another function.
- Some masks intentionally leave gaps matching PCIe reserved bits. Dense-bit assumptions or automatic compaction would corrupt the layout.
- Status and error fields may be write-1-to-clear or otherwise side-effectful in hardware, but this header does not encode access policy. Consumers must not infer safe write behavior from the presence of masks alone.
- SR-IOV and VF resize-BAR fields appear in `DEV1_EPF1` in this chunk, while the visible `DEV0_EPF6` section reaches RTR without SR-IOV/VF resize-BAR groups. Cross-block consumers need to verify capability presence from offsets/capability lists, not from neighboring block patterns.

## Unresolved Cross-Chunk References

- Lines before 17206 contain the start of `BIF_CFG_DEV0_EPF5_PCIE_ADV_ERR_CAP_CNTL`, including at least the register comment and earlier shift/mask definitions for the same endpoint-function block.
- Lines after 19683 contain the rest of `BIF_CFG_DEV0_EPF7_STATUS` and the remaining `DEV0_EPF7` endpoint-function capability block.
- The include guard, file-level license/header context, and final `#endif` are outside this chunk.
- Register addresses and base indices are unresolved here and must be read from `nbio_7_11_0_offset.h`.
- Actual read/modify/write behavior, reset sequencing, and hardware access policy are outside the chunk, primarily in AMDGPU NBIO and related display resource code.
- Whole-file validation must compare this chunk with adjacent chunks to detect whether every visible `__SHIFT` has a matching `_MASK` and whether boundary registers split across chunks are complete.


### chunk_3111135e6774_0009 lines 19684-22141

# Chunk Research: chunk_3111135e6774_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 19684-22141

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, inline helpers, runtime objects, or executable code. The macros describe bit positions and masks for PCI/PCIe configuration-space registers in two BIF configuration address blocks.

The range starts inside `BIF_CFG_DEV0_EPF7_COMMAND`, after the command register shift constants and after `IO_ACCESS_EN_MASK`; it begins with the remaining command masks. It then covers the rest of the visible `BIF_CFG_DEV0_EPF7` register/capability block through RTR timing data. At line 20674 it transitions to `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` and covers most of `BIF_CFG_DEV1_EPF0`, ending inside `BIF_CFG_DEV1_EPF0_LANE_4_MARGINING_LANE_CNTL` after two shift constants.

Major register families visible in this chunk:

- `BIF_CFG_DEV0_EPF7` standard PCI header fields: command/status, revision/class/cache/latency/header/BIST, six BARs, subsystem IDs, ROM BAR, capability pointer, interrupt fields, min grant/max latency, vendor capability, and adapter ID write alias.
- `BIF_CFG_DEV0_EPF7` PCI PM, PCIe capability, device/link capability-control-status, MSI/MSI-X, SATA capability, vendor-specific PCIe enhanced capability, AER, BAR capability/control, power budget, DPA, ACS, PASID, ARI, and RTR fields.
- `BIF_CFG_DEV1_EPF0` standard PCI header fields with the same PCI PM, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power budget, DPA, ACS, PASID, and ARI pattern.
- `BIF_CFG_DEV1_EPF0` additional enhanced capabilities not present in the DEV0 EPF7 part of this chunk: VC/VC0/VC1 resources, secondary PCIe capability with lane equalization controls for lanes 0-15, LTR, data link feature, 16 GT PHY capability/status/parity/lane equalization, and PCIe margining through the start of lane 4 control.

## APIs

The API surface is the exported macro namespace. Each hardware field is represented by generated constants:

- `REGISTER__FIELD__SHIFT` gives the starting bit position.
- `REGISTER__FIELD_MASK` gives the mask for extracting, preserving, or composing that field.

The visible macro prefixes are:

- `BIF_CFG_DEV0_EPF7_*` for device 0, embedded/endpoint function 7 BIF configuration registers.
- `BIF_CFG_DEV1_EPF0_*` for device 1, embedded/endpoint function 0 BIF configuration registers.

Consumers pair these field macros with register offset macros from the matching `nbio_7_11_0_offset.h` generated header and with AMDGPU/NBIO register access helpers. This chunk does not define register offsets, accessors, field value enums, reset defaults, read/write permissions, or sequencing rules.

## Control Flow

There is no executable control flow. The logical ordering is the generated register order:

1. Finish part of `BIF_CFG_DEV0_EPF7_COMMAND`, then list DEV0 EPF7 standard PCI configuration fields.
2. Define DEV0 EPF7 capability-chain fields: vendor capability, PCI PM, PCIe capability, MSI/MSI-X, SATA, vendor-specific enhanced capability, AER, BAR, power budget, DPA, ACS, PASID, ARI, and RTR.
3. Switch at line 20674 to the DEV1 EPF0 address block.
4. Define DEV1 EPF0 standard PCI configuration fields and the same common capability families.
5. Continue DEV1 EPF0-only extended capability families for VC, secondary PCIe, per-lane equalization, LTR, data link feature, 16 GT PHY, and PCIe lane margining.

Within each register comment, the generated style generally emits all `__SHIFT` constants first, followed by the corresponding `_MASK` constants. Repeated lane blocks are mechanically parallel and depend on the lane number embedded in the macro name.

## State

The state represented here is hardware register state described as bit layouts:

- PCI command/status state: I/O and memory access enables, bus mastering, SERR, interrupt disable, capability-list presence, target/master abort reporting, and system-error status.
- Identification and configuration state: vendor/device IDs, revision, class code, header type, BIST, BARs, ROM base, subsystem IDs, interrupt line/pin, and legacy timing/grant fields.
- Power management state: PM capability pointer/header, supported power states, PME enable/status, data select/scale, bus power enable, and PM data.
- PCIe device and link state: payload/read request size, relaxed ordering, no-snoop, extended tags, phantom functions, FLR, completion timeout, atomic operation capabilities, link speeds/widths, ASPM/L1 controls, common clock, retrain/disable link, slot clock, link bandwidth management, and link status 2 fields.
- Interrupt delivery state: MSI capability/control, 32-bit and 64-bit message address/data/mask/pending fields, and MSI-X table/PBA controls.
- Error reporting state: AER uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- Resource and capability state: enhanced BAR capability/control, power budget data, DPA substate allocation, ACS capability/control, PASID, ARI, RTR timing data, VC resources, LTR, data link feature, and SATA capability fields.
- Link training and physical-layer state for DEV1 EPF0: secondary PCIe link control 3, lane error status, per-lane equalization controls for lanes 0-15, 16 GT link status/parity/equalization fields, and margining port/lane control/status fields through the beginning of lane 4.

State transitions such as enabling bus mastering, clearing AER status, changing link speed, programming equalization presets, configuring ACS/PASID/ARI, or initiating margining are not implemented in this header. External driver code must apply these masks according to PCIe and AMD hardware sequencing rules.

## Dependencies

The chunk depends on generated and architectural contracts:

- Matching offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; for example the DEV0 EPF7 offset block begins around the matching `regBIF_CFG_DEV0_EPF7_0_*` macros.
- AMDGPU/NBIO code must use the same `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention when composing read/modify/write values.
- PCI and PCIe specifications provide the semantics for common fields such as command/status, BARs, PCI PM, MSI/MSI-X, PCIe device/link controls, AER, ACS, PASID, ARI, VC, LTR, DPA, data link feature, 16 GT equalization, and margining.
- AMD generated register databases define the exact DEV0/DEV1 and EPF7/EPF0 instance mapping and AMD/vendor-specific fields such as SATA IDP, DPA allocation, RTR timing, and vendor-specific enhanced capability data.
- Adjacent chunks are needed for complete boundary registers and for the continuation of the DEV1 EPF0 margining block.

## Risks And Edge Cases

- The line range starts mid-register. `BIF_CFG_DEV0_EPF7_COMMAND__IO_ACCESS_EN_MASK` and all `BIF_CFG_DEV0_EPF7_COMMAND__*__SHIFT` definitions are outside this chunk, so a chunk-local parser would see an incomplete command register.
- The line range ends mid-register at `BIF_CFG_DEV1_EPF0_LANE_4_MARGINING_LANE_CNTL__LANE_4_MARGIN_TYPE__SHIFT`. The remaining lane 4 margining shifts/masks, lane 4 status, and later margining lane blocks are in the next chunk.
- DEV0 EPF7 and DEV1 EPF0 field sets are very similar but not interchangeable. Combining a field macro from one block with an offset from the other can compile cleanly while programming the wrong function or device block.
- Some register names share offsets at PCI configuration granularity, such as command/status and class-code bytes. Callers must respect the intended field width and register access path instead of assuming every mask represents an independent 32-bit MMIO register.
- Error-reporting fields include status, mask, severity, and log bits. The masks alone do not encode read-only, write-one-to-clear, sticky, or side-effect behavior.
- Multi-bit encoded fields such as link speed, width, payload size, completion timeout, ASPM/L1 timing, VC arbitration, DPA substate, 16 GT equalization presets, and margining payloads require valid hardware encodings. The mask constants do not validate values.
- Repeated per-lane fields make off-by-one lane usage easy, especially across the separate standard PCIe equalization, 16 GT equalization, and margining lane naming schemes.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIF_CFG_DEV0_EPF7_COMMAND`, including the register comment, all shift definitions, and `IO_ACCESS_EN_MASK`.
- The following chunk contains the rest of `BIF_CFG_DEV1_EPF0_LANE_4_MARGINING_LANE_CNTL`, the corresponding lane 4 status register, and later DEV1 EPF0 margining lane definitions.
- The complete address-block context for DEV0 EPF7 is established before this range; this chunk only shows the transition into the DEV1 EPF0 address block.
- Register offset macros, access helper implementations, field value enums, reset values, and read/write side-effect metadata are outside this `*_sh_mask.h` chunk.
- Higher-level AMDGPU code that sequences PCIe configuration, link training, power management, AER/DPC-style error handling, ACS/PASID/ARI setup, VC/LTR/DPA configuration, 16 GT PHY handling, and margining operations is not visible here.


### chunk_5f991d99b51c_0010 lines 22142-24697

# Chunk Research: chunk_5f991d99b51c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 22142-24697

## Scope And Purpose

This chunk is part of a generated AMD NBIO 7.11.0 register shift/mask header. It exports C preprocessor constants only: every API surface in this range is a `#define` naming one hardware register field's bit shift or bit mask. There are no functions, types, storage objects, inline helpers, includes, or executable statements.

The chunk spans multiple hardware address blocks and register families:

- The tail of `BIF_CFG_DEV1_EPF0` PCIe lane margining definitions for lanes 4-15, plus PCIe RTR enhanced capability data.
- `nbio_iohub_nb_nbcfg_nb_cfgdec` northbridge configuration registers.
- `nbio_iohub_nb_fastreg_fastreg_cfgdec` fast-register aperture fields.
- `nbio_iohub_nb_misc_misc_cfgdec` miscellaneous NBIO, memory aperture, trap, software interrupt, CAM, VDM, xbar stall, MMIO base, southbridge, USB QoS, and MCA SMN interrupt fields.
- `nbio_iohub_nb_rascfg_ras_cfgdec` RAS, parity, sync-flood, NMI, poison, and APML fields.
- `nbio_iohub_nb_psprascfg_pspras_cfgdec` PSP poison status fields.
- Devind and PCIE RC bridge indirect SMN index/data fields.
- `nbio_iohub_iommu_l2a_l2acfg` IOMMU L2A performance, cache, credit, page-size, error-rule, and memory power-gating fields.
- IOAPIC feature enable fields.
- `nbio_pcie0_pciedir` PCIe-over-USB4/TPI/TXAL/RXAL/AL control fields.
- The beginning of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, ending mid-register after the first `BIF_CFG_DEV0_RC0_COMMAND` mask.

## Exported Macro API

The naming convention is consistent with the rest of this generated header:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's starting bit index.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask.
- Some one-bit or legacy-generated fields export only a `_MASK` macro in this slice, for example several `BIF_BIF256_CI256_RC3X4_USB4_*` power/control fields.

Notable exported groups include:

- `BIF_CFG_DEV1_EPF0_LANE_N_MARGINING_LANE_CNTL` and `..._STATUS` fields for receiver number, margin type, usage model, and payload. The visible range starts in lane 4's control register because the previous chunk contains the first part of lane 4 and earlier lanes.
- `NB_NBCFG0_*` fields for PCI-like vendor/device IDs, command/status, class/header, adapter IDs, scratch registers, PCI control, arbitration, DRAM slot base, and index-data mutexes.
- `NB_*`, `SW_*`, `APML_SW_STATUS`, `SW_GIC_SPI_CNTL`, `SW_SYNCFLOOD_CNTL`, `CAM_*`, and `PCIE_VDM_*` fields for NBIO control, DRAM address windows, software interrupt status, sync flood signaling, CAM match configuration, and vendor-defined message steering.
- `STALL_CONTROL_XBARPORT0..5_0/_1` fields for per-virtual-channel request and response stall enables.
- `PSP_BASE_ADDR_*`, `SMU_BASE_ADDR_*`, `FASTREG*_BASE_ADDR_*`, and `MISC0..3_BASE_ADDR_*` fields for MMIO enable, lock, and base-address programming.
- `TRAP_STATUS`, `TRAP_REQUEST*`, `TRAP_RESPONSE*`, and `TRAP0..15_*` fields for trap request capture, response data, and 16 programmable trap comparators with address/command masks.
- `SB_*` fields for downstream bridge command, bus, IO/memory/prefetch windows, IRQ bridge controls, power management, slot capability, root control, ARI forwarding, and USB QoS.
- `MCA_SMN_INT_*` fields for SMN interrupt request address, MCM address, aperture ID, and cross-trigger.
- `PARITY_*`, `MISC_*_RAS_*`, `SYNCFLOOD_STATUS`, `NMI_STATUS`, `INTERNAL_POISON_*`, `EGRESS_POISON_*`, and `APML_*` fields for RAS severity, masking, interrupt routing, poison reporting, and APML-triggered NMI/sync-flood behavior.
- `PSP_INTERNAL_POISON_STATUS` and `PSP_EGRESS_POISON_STATUS_LO/HI` fields mirroring poison-status bitmaps for the PSP RAS block.
- `NB_INTSBDEVINDCFG0_*` and `NB_PCIE0RCBDG_INDCFG{0,1,2}_*` fields for indirect SMN index/data access.
- `L2_*` and `L2A_*` fields for IOMMU L2A performance counters, cache invalidation/bypass/parity/way controls, credit controls, page-size controls, error-rule disables, and memory power-gating thresholds.
- `FEATURES_ENABLE` IOAPIC feature bits.
- `PCIE_USB4_*` and `BIF_BIF256_CI256_RC3X4_USB4_*` fields for USB4 PCIe tunnel adapter behavior: TX/RX AL flushing, TPI reset handshakes, path enable checks, power gating, AL idle gating, hysteresis, error recording, clock gating, memory light sleep, max payload/read-request size overrides, tag overrides, and sync-flood dropping.
- The chunk begins `BIF_CFG_DEV0_RC0_VENDOR_ID`, `DEVICE_ID`, and `COMMAND`; the `COMMAND` masks continue in the next chunk.

## Control Flow And Data Flow

There is no runtime control flow in this chunk. Inclusion of this header only expands constants at compile time. Driver code elsewhere controls hardware by combining these masks and shifts with register access helpers, typically by reading a 32-bit register, clearing a mask, inserting a shifted value, and writing it back.

The implicit data flow is from silicon register descriptions into generated macros, then into AMDGPU/NBIO/PCIe/IOMMU/PSP/RAS code that manipulates MMIO, SMN, or PCI configuration registers. The constants in this chunk do not validate values or enforce field widths; callers must mask/shift correctly and know each register's access semantics.

## State And Side Effects

This header stores no software state. The represented hardware fields, however, correspond to stateful device controls and status latches:

- PCIe lane margining control/status fields reflect per-lane margining requests and results.
- NBIO command/status, DRAM aperture, MMIO base, and bridge fields affect address routing, enumeration, memory decode, and bus mastering.
- Trap, CAM, VDM, stall, and QoS fields affect fabric request observation, filtering, stalling, and routing.
- RAS, parity, sync flood, NMI, APML, and poison fields affect error classification, masking, severity, and interrupt/flood propagation.
- IOMMU L2A fields can invalidate or bypass translation caches, alter parity behavior, change page-size handling, and gate memory arrays.
- USB4 PCIe tunnel fields alter reset, idle, path enable, error handling, and clock/power behavior.

Because only masks/shifts are defined here, actual side effects occur only when external code writes registers using these macros.

## Dependencies And Integration

This chunk depends on the surrounding header for include guards, register address definitions, earlier lane/register fields, and subsequent fields for registers truncated by chunk boundaries. It is intended to be included by AMDGPU driver code and generated register-access wrappers that need ASIC-specific NBIO bit layouts.

Important integration assumptions visible here:

- Register names must match companion offset headers for NBIO 7.11.0. A mask/shift macro is useful only when paired with the correct register offset from adjacent generated files.
- The repeated field families rely on exact spelling. There are generated mixed-case and legacy spellings such as `USB_QoS_CNTL`, `SBlocated_Port`, `DTCLRUUpdatePri`, and `PTCAStoreFinalATSeperate`; downstream code must use the generated names exactly.
- Full-width masks use `0xFFFFFFFFL`, and many upper-bit masks use the signed C `long` suffix form. This is normal for AMD generated headers but can interact poorly with non-32-bit assumptions if callers do not use unsigned register types.
- Multiword register concepts are split into LO/HI macros, for example base addresses, trap addresses, egress poison bitmaps, and PSP egress poison bitmaps. Callers must coordinate both words.

## Risks And Edge Cases

- The chunk starts in the middle of lane 4 margining control definitions and ends in the middle of `BIF_CFG_DEV0_RC0_COMMAND`. Any per-file synthesis must merge adjacent chunks to avoid treating these as incomplete standalone APIs.
- There is no type safety or width checking. Incorrect caller values can bleed into adjacent bits unless callers mask before shifting.
- RAS, poison, sync-flood, NMI, APML, trap, CAM, and USB4 reset/power bits are high-impact hardware controls. Misapplied masks or stale generated values could affect error containment, interrupt delivery, PCIe tunneling stability, or low-power transitions.
- Several repeated groups are easy to copy/paste incorrectly in handwritten users. The generated macros are consistent in the visible chunk, but consumers that derive names programmatically need to handle register families with omitted lane numbers, mixed case, or suffix-only variations.
- Some registers appear to encode write-one-clear, lock, trigger, or status semantics by name, such as `NB_SPARE2_RW1C_*`, `*_LOCK`, `TrapRspTrigger`, `ParityErrGenTrigger`, and `APML_NMI_TRIGGER`. The macros do not convey safe write sequences.
- Full-width status and mask macros can tempt callers to overwrite reserved fields if they use them as write masks without consulting the register specification.

## Unresolved Cross-Chunk References

- Previous chunk: contains the include/header prologue, earlier address blocks, PCIe lane margining definitions for lanes 0-3, and the first part of lane 4 control before line 22142.
- Next chunk: continues `BIF_CFG_DEV0_RC0_COMMAND` masks after line 24697 and likely the rest of the `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` root-complex configuration block.
- Companion offset/address headers are required to map these shift/mask names to physical register addresses.
- Runtime semantics for triggers, locks, write-one-clear fields, poison status clearing, trap programming order, and USB4/TPI reset sequencing are not defined in this mask header and must be resolved from driver call sites or hardware documentation.


### chunk_054a4bb1bd8d_0011 lines 24698-27129

# Chunk Research: chunk_054a4bb1bd8d_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 24698-27129

## Scope

This chunk is part of an AMD NBIO 7.11.0 ASIC register shift/mask header. It contains only C preprocessor definitions and register-section comments; there are no functions, structs, enums, storage definitions, or executable statements.

The range starts in the middle of `BIF_CFG_DEV0_RC0_COMMAND` mask definitions and continues through the bulk of the root-complex `BIF_CFG_DEV0_RC0_*` PCI/PCIe configuration space fields. At line 26304 it switches to the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and begins endpoint-function `BIF_CFG_DEV0_EPF0_0_*` PCI/PCIe configuration field definitions. The chunk ends after `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CAP` and before the matching `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` block.

## APIs And Exposed Interface

The public interface in this chunk is a large set of `#define` constants using the generated AMD register naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit shift position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted bit mask for that field.

Within the requested line range there are 2147 `#define` entries: 1069 shift constants and 1078 mask constants. The masks use integer literals with an `L` suffix and are intended for bit extraction and update code elsewhere in the driver, commonly through macros such as `(value & FIELD_MASK) >> FIELD_SHIFT` or read-modify-write helpers.

Major root-complex macro families visible here include:

- PCI header and bridge configuration for `BIF_CFG_DEV0_RC0_*`: command/status, revision/class, cache line, latency, header/BIST, BARs, bus numbering, I/O and memory base/limit windows, ROM, interrupt line/pin, bridge control, and capability pointers.
- Power management capability: `PMI_CAP_LIST`, `PMI_CAP`, and `PMI_STATUS_CNTL`.
- PCIe capability: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root capability/control/status, and second-generation `*_CAP2`, `*_CNTL2`, and `*_STATUS2` blocks.
- MSI and subsystem/vendor-specific capability blocks.
- PCIe enhanced capabilities: vendor-specific, virtual channel, device serial number, advanced error reporting, secondary PCIe, access control services, data link feature, 16 GT/s PHY, margining, and router timing data.
- Repeated per-lane fields for lanes 0-15 covering PCIe equalization, 16 GT/s equalization, and margining control/status.

Major endpoint-function macro families visible here include:

- PCI endpoint identity/header fields for `BIF_CFG_DEV0_EPF0_0_*`: vendor/device ID, command/status, revision/class, BAR1-BAR6, adapter ID, ROM, capability pointer, interrupts, min grant, max latency, and vendor capability data.
- Endpoint power management and PCIe capability fields mirroring the root-complex definitions where applicable: PM capability/status, PCIe device/link capabilities, controls, statuses, and `*_CAP2`/`*_CNTL2`/`*_STATUS2` fields.
- Endpoint MSI/MSI-X fields, including MSI address/data, mask, pending bits, MSI-X table, and pending bit array descriptors.
- Endpoint PCIe enhanced capabilities for vendor-specific data, virtual channels, device serial number, advanced error reporting, header/TLP prefix logging, and the start of enhanced BAR sizing/control data.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual: comment markers group subsequent shift/mask macros by register. Consumers impose runtime behavior by including this header and using the constants in register access code.

The generated pattern is consistent:

1. A comment names a register block, such as `//BIF_CFG_DEV0_RC0_LINK_CNTL`.
2. All `__SHIFT` constants for fields in that register are listed.
3. All matching `_MASK` constants for the same fields are listed.
4. The next comment starts the next register block.

The exception is the chunk boundary: line 24698 begins after the `BIF_CFG_DEV0_RC0_COMMAND` shifts and first mask, and line 27129 ends before the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` definitions.

## State And Data Model

This header models hardware register state as bitfield metadata. It does not store state itself. The represented state includes:

- PCI command/status bits for access enablement, bus mastering, interrupt disable, capability-list presence, target/master abort indications, and system error reporting.
- PCI bridge windows and bus topology state for root-complex configuration: primary/secondary/subordinate bus numbers, I/O base/limit, memory base/limit, prefetchable memory windows, and bridge control bits.
- PCIe device/link capability and control state: payload sizes, phantom functions, extended tags, L0s/L1 latency, link speed/width, ASPM, read completion boundary, link disable/retrain, common clock, bandwidth management, and autonomous bandwidth interrupt bits.
- Slot and root-port state for attention/power indicators, hot-plug control, presence detect, power fault, command completion, PME, CRS visibility, and error-message enable/status fields.
- Advanced error reporting state: uncorrectable/correctable error status, mask, severity, ECRC capability/enables, first error pointer, TLP header logs, TLP prefix logs, root error command/status, and error source IDs.
- Per-lane equalization and margining state for lanes 0-15, including downstream/upstream presets, coefficients, lane errors, receiver number, timing/voltage steps, error counters, sampling reporting, and margining readiness.
- Endpoint BAR and interrupt-related state, including MSI/MSI-X capability, message address/data, mask/pending bits, MSI-X table and PBA descriptors, and early enhanced BAR sizing fields.

The root-complex and endpoint-function groups are parallel but not identical. For example, the root-complex section includes slot/root-port and bridge-window fields, while the endpoint-function section includes six endpoint BARs, MSI-X fields, and adapter/vendor-capability fields.

## Dependencies

This chunk has no local includes or direct code dependencies. Its practical dependencies are external:

- It must be included by C sources or other generated headers that know the corresponding NBIO register offsets.
- Correct use depends on matching register-address definitions, likely in a companion `*_d.h` or similarly generated ASIC register header.
- The constants encode AMD NBIO 7.11.0 hardware layout and must stay synchronized with the register specification and any generated headers for the same IP version.
- Consumers need the standard AMDGPU register access helpers or equivalent bitfield helpers to read/write the hardware registers that these masks describe.

## Risks

- Because these are generated bitfield constants, a single incorrect shift or mask silently misprograms hardware. Errors would typically appear as PCIe capability misreporting, failed link training, bad power-management behavior, broken interrupt delivery, or incorrect AER handling.
- The repeated per-lane blocks are mechanically similar and easy to copy or generate incorrectly. Lane index mismatches would target the wrong equalization or margining field.
- Some field names intentionally contain `MASK` as part of the field name, producing identifiers like `..._ERR_MASK__DLP_ERR_MASK_MASK`. These are valid but easy for humans and simple scripts to misread.
- Boundary-local interpretation is incomplete. The first register in this chunk is missing its preceding shifts and one mask, and the final BAR2 capability is missing the subsequent BAR2 control block.
- The `L` suffix type can matter in expressions on platforms where `long` width differs. In kernel builds this pattern is common, but consumers should avoid assumptions beyond the intended register width.

## Unresolved Cross-Chunk References

- Lines before 24698 contain the `BIF_CFG_DEV0_RC0_COMMAND` comment, all of its `__SHIFT` definitions, and `BIF_CFG_DEV0_RC0_COMMAND__IOEN_DN_MASK`. This chunk only contains the remaining command masks.
- Companion register address definitions are not present in this `*_sh_mask.h` slice. Any analysis of actual offsets or register access sites requires adjacent generated address headers and driver C files.
- Lines after 27129 continue `BIF_CFG_DEV0_EPF0_0_PCIE_BAR2_CNTL` and likely subsequent BAR capability/control blocks. This chunk only establishes `BAR2_CAP__BAR_SIZE_SUPPORTED`.
- Runtime semantics such as read-only, write-one-to-clear, reset values, and side effects are not encoded in the visible macros. Those require the hardware register specification or driver access patterns in other chunks.


### chunk_e5fcd235abdb_0012 lines 27130-29605

# Chunk Research: chunk_e5fcd235abdb_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 27130-29605

## Scope

This chunk is a generated-style register bitfield header segment for AMD NBIO 7.11.0 PCIe/BIF configuration-space registers. It contains only preprocessor constants: `*_SHIFT` bit offsets and `*_MASK` bit masks for fields in two adjacent PCIe endpoint-function address blocks:

- Continuation of `BIF_CFG_DEV0_EPF0_0`, starting inside its PCIe resizable BAR extended capability at `PCIE_BAR2_CNTL`.
- Start and most of the early/mid configuration space for `BIF_CFG_DEV0_EPF1_0`, introduced by `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`.

No functions, structs, runtime code, inline helpers, or include dependencies are declared in this slice.

## API Surface

The public surface is a large set of macro names consumed by AMDGPU/NBIO register access code and by any generated register helpers that construct values with field shifts and masks.

Major `BIF_CFG_DEV0_EPF0_0` register families visible here:

- Resizable BAR capability controls for BAR2-BAR6: `PCIE_BAR*_CAP`, `PCIE_BAR*_CNTL`.
- Power budgeting: `PCIE_PWR_BUDGET_ENH_CAP_LIST`, `PCIE_PWR_BUDGET_DATA_SELECT`, `PCIE_PWR_BUDGET_DATA`, `PCIE_PWR_BUDGET_CAP`.
- Dynamic Power Allocation: `PCIE_DPA_*`, including capability, status/control, latency indicator, and per-substate power allocation 0-7.
- Secondary PCIe and equalization: `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, `PCIE_LANE_ERROR_STATUS`, `PCIE_LANE_0..15_EQUALIZATION_CNTL`.
- ACS/ATS/Page Request/PASID/Multicast/LTR/ARI/SR-IOV/Data Link Feature/16GT PHY capabilities.
- PCIe margining port and lane control/status for lanes 0-15.
- VF resizable BAR capability and control for VF BAR1-VF BAR6.
- Routing and GPU IOV vendor-specific capability: `PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, `RTR_DATA2`, `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`.

Major `BIF_CFG_DEV0_EPF1_0` register families visible here:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class, cache/latency/header/BIST, BAR1-BAR6, adapter/ROM/capability pointer, interrupt/min grant/max latency.
- Vendor, PMI, PCIe, MSI, MSI-X, vendor-specific, device serial number, and advanced error reporting capabilities.
- PCIe device/link capability/control/status, including PCIe capability v2 fields such as atomic ops, LTR, OBFF, ten-bit tags, lane margining, IDE, flit mode, and emergency power reduction bits.
- AER uncorrectable/correctable status, masks, severity, ECRC/multi-header controls, header logs, and TLP prefix logs.
- Resizable BAR, power budget, DPA, secondary/equalization, ACS, ATS, Page Request, PASID, Multicast, LTR, ARI, SR-IOV, DLF, and 16GT PHY capability families.
- The chunk ends after `BIF_CFG_DEV0_EPF1_0_LANE_6_EQUALIZATION_CNTL_16GT`; lanes 7-15 continue in the next chunk.

## Control Flow

There is no executable control flow. The logical flow is the PCI/PCIe configuration capability order encoded as comments and macro groups:

1. EPF0 extended capabilities continue from a prior chunk with resizable BAR controls.
2. EPF0 proceeds through optional PCIe extended capabilities: power budget, DPA, secondary/equalization, ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16GT PHY, margining, VF resizable BAR, routing, and vendor-specific GPU IOV.
3. The file switches to the EPF1 address block and defines standard config header fields first.
4. EPF1 then walks through conventional and extended PCIe capabilities, from MSI/MSI-X and AER through BAR sizing, power, virtualization, link feature, and 16GT PHY registers.

Consumers normally combine these constants with MMIO/config-space read-modify-write helpers. The intended usage pattern is `field = (reg & FIELD_MASK) >> FIELD_SHIFT` for reads and `(value << FIELD_SHIFT) & FIELD_MASK` for writes.

## State Model

The state represented by this chunk is hardware register state in PCIe endpoint-function configuration space, not C memory state. Important classes of state include:

- Enable/control bits: command register enables, PCIe device/link control, MSI/MSI-X enables, DPA substate control, ACS/ATS/PASID/ARI/SR-IOV controls, DLF exchange enable, and 16GT equalization controls.
- Capability descriptors: repeated `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields describe the extended capability chain for both EPF0 and EPF1.
- Status/error latches: PCI status, device/link status, AER correctable and uncorrectable status, page request status, lane error status, DPA status, margining status, parity mismatch status, and 16GT link status.
- Address/resource state: BAR masks and resizable BAR size/index fields, SR-IOV VF BAR base addresses, ROM base address, MSI/MSI-X table/PBA locations, multicast address/mask windows, and routing data.
- Per-lane state: 8GT equalization presets/hints for lanes 0-15, 16GT downstream/upstream TX presets, and lane margining control/status payload fields.

The macro suffix convention is regular: each register comment is followed by one or more `REGISTER__FIELD__SHIFT` definitions and matching `REGISTER__FIELD_MASK` definitions. Empty comments such as `PCIE_SRIOV_STATUS` appear without field macros in this range, implying no generated fields for that register here.

## Dependencies

This chunk has no local include or compile-time dependencies beyond the C preprocessor. It depends structurally on the companion register-address header that defines the actual register offsets for the same `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` names, likely the matching NBIO 7.11.0 offset/header file in the same generated ASIC register directory.

Downstream code depends on exact macro spelling and bit positions. The `_MASK` values assume the same register width and field layout as the hardware specification used to generate this file. The trailing `L` integer suffix is part of the generated style and affects literal type selection in C expressions.

## Risks

- Manual edits are high risk because this file is dense generated hardware data; a one-bit shift or mask error can silently corrupt PCIe capability programming.
- The chunk begins mid-register-family at EPF0 `PCIE_BAR2_CNTL`; BAR capability context for BAR1 and `PCIE_BAR2_CAP` is in the previous chunk.
- The chunk ends mid-register-family at EPF1 lane 6 16GT equalization; lanes 7-15 are absent from this chunk and continue afterward.
- Repeated per-lane and per-BAR patterns make copy/paste mistakes hard to detect by review alone; automated comparison against generated source or hardware XML is safer.
- Some status registers are write-one-to-clear or hardware-latched in PCIe designs, but this header does not encode access type. Consumers must rely on the hardware spec or higher-level driver conventions.
- Capability-chain fields (`NEXT_PTR`) are only bit definitions; this chunk does not validate that capability offsets or chain ordering match actual PCI config layout.

## Unresolved Cross-Chunk References

- Previous chunk: EPF0 AER/log registers and the beginning of EPF0 resizable BAR support, including `PCIE_BAR_ENH_CAP_LIST`, `PCIE_BAR1_CAP`, `PCIE_BAR1_CNTL`, and `PCIE_BAR2_CAP`.
- Previous chunk likely also contains earlier EPF0 standard PCI config, MSI/MSI-X, PCIe base capability, and AER definitions needed for a complete EPF0 report.
- Next chunk: EPF1 `LANE_7_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT` and any subsequent EPF1 margining/VF BAR/routing/vendor-specific capability definitions.
- Companion address/offset macros for all registers are outside this `_sh_mask.h` slice and are needed to identify the actual register addresses accessed with these masks.


### chunk_1650d81ba8dc_0013 lines 29606-32057

# Chunk Research: chunk_1650d81ba8dc_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 29606-32057

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for PCIe/NBIO configuration-space register fields. There are no functions, structs, branches, loops, calls, allocations, locks, or direct register accesses in this range.

The range starts in the `BIF_CFG_DEV0_EPF1_0` endpoint-function block at lane 7 16 GT/s equalization fields, finishes EPF1 margining, VF resizable BAR, and readiness-time-reporting fields, then covers a complete `BIF_CFG_DEV0_EPF2_0` configuration block and most of the matching `BIF_CFG_DEV0_EPF3_0` block. It ends at the enhanced-capability-list fields for `BIF_CFG_DEV0_EPF3_0_PCIE_RTR_ENH_CAP_LIST`; EPF3 RTR data registers continue after the requested range.

The slice contains 2,132 `#define` lines: 1,066 shift constants and 1,066 mask constants. The visible prefixes are `BIF_CFG_DEV0_EPF1_0_*`, `BIF_CFG_DEV0_EPF2_0_*`, and `BIF_CFG_DEV0_EPF3_0_*`.

## Exported APIs and Macro Families

- The API surface is the macro namespace. Each hardware field is represented by a `REGISTER__FIELD__SHIFT` constant and a `REGISTER__FIELD_MASK` constant. Callers combine these with companion address/base-index definitions from nearby generated NBIO headers.
- `BIF_CFG_DEV0_EPF1_0_LANE_7_EQUALIZATION_CNTL_16GT` through lane 15 expose downstream/upstream 16 GT/s TX preset fields. Lanes 0-6 are outside this chunk and lanes 7-15 are visible here with two 4-bit fields per lane: `DSP_16GT_TX_PRESET` at bits 3:0 and `USP_16GT_TX_PRESET` at bits 7:4.
- `BIF_CFG_DEV0_EPF1_0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, and `MARGINING_PORT_STATUS` expose PCIe lane margining capability-list linkage, software-margining support, ready status, and software-ready status.
- `BIF_CFG_DEV0_EPF1_0_LANE_0_MARGINING_LANE_CNTL/STATUS` through lane 15 define the per-lane margining control/status layout. Each lane has receiver-number, margin-type, usage-model, and payload fields in both the control and status register variants.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VF_RESIZE_BAR_ENH_CAP_LIST` and `PCIE_VF_RESIZE_BAR1_CAP/CNTL` through BAR6 provide enhanced capability-list linkage, supported VF BAR sizes, BAR index, total BAR count, selected size, and upper supported-size fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2` expose readiness time reporting capability linkage plus reset, DL-up, FLR, D3hot-to-D0 timing fields and the RTR valid bit.
- `BIF_CFG_DEV0_EPF2_0_*` is a complete endpoint-function configuration block in this range. It covers standard PCI configuration header fields, command/status, revision/class/header/BIST, base addresses, adapter and ROM registers, capability pointers, interrupt fields, vendor and power-management capabilities, PCIe capability/device/link/device2/link2 controls and status, MSI/MSI-X, SATA vendor capability fields, vendor-specific enhanced capability fields, AER fields, BAR enhanced capability fields, power-budgeting, DPA, ACS, PASID, ARI, and RTR.
- `BIF_CFG_DEV0_EPF3_0_*` repeats the same generated layout as EPF2 through ARI control and the RTR enhanced capability list. The EPF3 RTR data registers are just beyond the end of this chunk.

## Control Flow and Programming Model

This header has no executable control flow. The programming model is implied by field names and by normal AMDGPU register-helper usage:

- Software elsewhere reads or writes PCI configuration-space registers by pairing address macros with these shift/mask constants, extracting fields as `(value & MASK) >> SHIFT` or composing updates as `(field << SHIFT) & MASK`.
- Standard PCI header fields imply enumeration and function setup flows: read vendor/device/class/revision/header identifiers, program command bits such as memory access and bus mastering, inspect status/error bits, and manage BAR and ROM base-address registers.
- PCIe capability fields imply link and device negotiation flows: inspect device/link capabilities, program device/link controls, poll status fields, and handle link-speed, width, ASPM, extended tag, atomic operation, ECRC, completion timeout, and link-equalization related fields.
- MSI/MSI-X fields imply interrupt configuration flows: enable MSI/MSI-X, program message addresses/data, select table and pending-bit-array BAR indicators/offsets, and use mask/pending registers.
- AER fields imply service flows for uncorrectable/correctable error status, masking, severity classification, first-error pointer, ECRC controls, header logs, and TLP prefix logs.
- DPA, power-budgeting, ACS, PASID, ARI, VF resizable BAR, margining, and RTR fields imply optional PCIe extended-capability programming in which software follows capability-list pointers, checks supported features, writes enable/control fields, then reads status or timing fields.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- EPF1 lane equalization state for lane 7-15 16 GT/s downstream/upstream TX presets.
- EPF1 margining state for capability-list linkage, margining ready/software-ready bits, software-margining capability, and per-lane receiver, margin type, usage model, payload, and mirrored status fields for lanes 0-15.
- EPF1 VF resizable BAR state for enhanced-capability header fields, per-BAR supported-size bitmaps, BAR index/total count, current size, and upper supported-size data.
- EPF1 RTR state for reset time, data-link-up time, FLR time, D3hot-to-D0 time, and valid indication.
- EPF2 and EPF3 standard PCI function identity/configuration state: vendor/device IDs, command enables, status flags, class-code bytes, cache-line/latency/header/BIST fields, BAR values, adapter ID, ROM base, capability pointer, interrupt line/pin, and legacy latency/min-grant fields.
- EPF2 and EPF3 PM capability state: capability-list linkage, version/PME support, D-state controls/status, PME enable/status, data select/scale, bridge extensions, and B2/B3 support.
- EPF2 and EPF3 PCIe capability state: capability-list linkage, device/port type, slot/interrupt message fields, device capability/control/status, link capability/control/status, second-generation device/link capabilities and controls, equalization phase status, target speed, de-emphasis, and compliance/preset-related fields.
- EPF2 and EPF3 interrupt state for MSI and MSI-X capability headers, message control, message addresses/data, masks/pending bits, table size, table BIR/offset, and PBA BIR/offset.
- EPF2 and EPF3 SATA/vendor-specific state for SATA capability fields, IDP index/data, vendor-specific enhanced capability header, and two vendor-specific data registers.
- EPF2 and EPF3 AER state for uncorrectable/correctable error status/mask/severity fields, advanced error capability/control bits, header log words, and TLP prefix log words.
- EPF2 and EPF3 optional PCIe extended-capability state for BAR sizing, power-budget data, dynamic power allocation substates, ACS capabilities/controls, PASID support/enables, ARI capabilities/controls, and RTR capability-list linkage.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the AMD generated ASIC register-header naming convention. It must be paired with companion NBIO 7.11.0 offset/base-index headers that define the actual addresses for `BIF_CFG_DEV0_EPF1_0`, `BIF_CFG_DEV0_EPF2_0`, and `BIF_CFG_DEV0_EPF3_0` registers.

Expected consumers are AMDGPU NBIO/PCIe configuration code and generated register tables that use offset, mask, and shift triples for read/modify/write operations. The chunk does not define legal enum values, reset defaults, access widths, write-one-to-clear behavior, capability offsets, sequencing rules, timing units, or clock/power prerequisites.

## Risks

- The constants directly define MMIO/config-space bit placement. A wrong shift or mask can corrupt adjacent PCI configuration fields, causing enumeration, BAR sizing, interrupt delivery, link training, power management, AER, ACS/PASID/ARI, or virtualization-related failures.
- The chunk starts mid-family: EPF1 lane 0-6 16 GT/s equalization fields are before line 29606. Instance-wide lane equalization analysis must include the previous chunk.
- The chunk ends before `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `RTR_DATA2`, so EPF3 readiness-time-reporting is incomplete here even though EPF2 and EPF1 include the corresponding timing registers.
- Many fields are status, interrupt, clear, mask, pending, enable, capability, and control bits in adjacent positions. Callers must preserve unrelated bits and obey hardware-specific clear/ack or latch semantics that are not documented in this generated header.
- Repeated EPF2 and EPF3 register layouts invite generated-table or copy/paste drift. They appear structurally identical through the visible EPF3 range, but the final EPF3 RTR data fields require the next chunk for full comparison.
- Multi-bit selectors and values expose only position and width. Meanings for class-code values, PM states, device/link speeds, completion timeout encodings, BAR size encodings, DPA substates, PASID widths, ARI groups, margining types, receiver numbers, and RTR timing units must come from PCIe specifications, AMD hardware docs, or driver code.
- High-bit and full-width masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should treat them as unsigned hardware bitfields and avoid signed-integer assumptions.

## Unresolved Cross-Chunk References

- Lines before 29606 contain the start of the EPF1 16 GT/s equalization lane sequence, including lane 0-6 definitions and immediately preceding EPF1 registers.
- Lines after 32057 continue the EPF3 RTR block with `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `BIF_CFG_DEV0_EPF3_0_RTR_DATA2`, then begin the next address block for `BIF_CFG_DEV0_EPF4_0`.
- Adjacent chunks are needed to compare EPF1, EPF2, EPF3, and EPF4 generated layouts across the complete multi-function device.
- Companion NBIO 7.11.0 address and base-index headers are required to bind these field masks to actual register offsets.
- Driver source outside this header is required to resolve valid values, capability traversal, register access sequencing, write/clear semantics, virtualization use of VF resizable BAR fields, and how these masks are grouped into AMDGPU register tables.


### chunk_09df5ccc8d89_0014 lines 32058-34511

# Chunk Research: chunk_09df5ccc8d89_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 32058-34511

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants for NBIF/BIF PCI configuration-space bitfields, not executable driver logic.

The range starts with the final reset-timing data registers for `BIF_CFG_DEV0_EPF3_0`, fully covers the generated `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` address blocks, then begins `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` and ends inside `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`. The ending boundary splits a register group; the beginning boundary is aligned to `EPF3` RTR data but omits the preceding `EPF3` RTR enhanced capability header.

## APIs And Data Defined

- Public API surface is 2,141 `#define` macros using the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,072 shift definitions and 1,069 mask definitions. The mismatch is caused by the chunk ending before the final `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` masks for `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS`.
- Register comments identify 304 visible `BIF_CFG_*` register groups plus address-block comments for EPF4, EPF5, and EPF6.
- `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `BIF_CFG_DEV0_EPF3_0_RTR_DATA2` define reset/DL-up/FLR/D3hot-to-D0 timing fields and validity bits for the tail of the EPF3 Readiness Time Reporting capability.
- `BIF_CFG_DEV0_EPF4_0_*` and `BIF_CFG_DEV0_EPF5_0_*` are complete repeated endpoint-function blocks. Each block includes conventional PCI config header fields, BARs, subsystem IDs, ROM base, interrupt line/pin, vendor capability, power-management capability/control, PCIe capability, MSI/MSI-X, SATA capability/IDP fields, vendor-specific enhanced capability, Advanced Error Reporting, resizable BAR-style capability/control fields for BAR1-BAR6, power-budgeting, DPA, ACS, PASID, ARI, and RTR timing data.
- `BIF_CFG_DEV0_EPF6_0_*` begins another repeated endpoint-function block. This chunk includes conventional header fields, power-management fields, PCIe capability fields, device/link capability and control/status fields, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and part of `LINK_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. AMDGPU NBIO 7.11 code includes `nbio_7_11_0_offset.h` for register addresses and this header for field positions/masks.
2. Register helper macros such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related PCIe-port accessors token-paste register and field names to obtain `__SHIFT` and `_MASK` constants.
3. Callers pack, mask, read, or update NBIO/BIF hardware registers through MMIO or PCIe-port register access helpers.

This chunk affects runtime behavior indirectly. Incorrect values can compile cleanly while causing a consumer to set the wrong PCI command bit, status bit, BAR control field, MSI/MSI-X field, PCIe link-control field, AER mask/severity bit, ACS/PASID/ARI control bit, or reset-timing value.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for PCI configuration-space state exposed by NBIO device 0 endpoint functions 3 through 6.
- Consumer-visible state includes device/vendor identity, command/status flags, revision/class/header/BIST values, BAR and ROM apertures, subsystem identity, interrupt routing, power-management capability and control, PCIe device/link capability and control/status, MSI and MSI-X message/table/PBA state, SATA capability registers, AER error status/mask/severity/log fields, BAR sizing/control data, power-budget and DPA values, ACS/PASID/ARI controls, and RTR reset/readiness timing.
- EPF4 and EPF5 appear as full replicated endpoint-function instances with the same field families and mostly identical bit layouts. EPF6 is only partially visible in this range, so consumers of later EPF6 MSI/MSI-X/AER/ACS/PASID/ARI/RTR fields depend on later lines.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`.
- The matching offset header supplies register addresses such as `reg...` symbols. This chunk supplies only field shifts and masks.
- Runtime semantics depend on AMDGPU register helper macros and on code that chooses values and sequences hardware access. Those helpers and consumers are outside this generated header slice.
- The authoritative source for these constants is the generated ASIC register database. Neighbor ASIC headers or other NBIO versions are not interchangeable contracts even when field names look similar.

## Risks And Invariants

- Exact numeric values are the core invariant. A one-bit shift or mask error can silently change unrelated NBIO/PCIe configuration state.
- Shift/mask pairs should remain aligned at file scope. The missing EPF6 `LINK_CNTL2` masks are a chunk-boundary artifact, not a proven file-level defect.
- Token spelling is API. Renaming prefixes, register tokens, field tokens, `__SHIFT`, or `_MASK` suffixes can break token-pasted consumers even if numeric values remain unchanged.
- Repeated endpoint-function prefixes must not be mixed. Using an `EPF4` field with an `EPF5` or `EPF6` register address would target the wrong function's configuration layout.
- Many fields represent hardware status, latched errors, interrupt state, reset initiation, or capability-list pointers. Write-one-clear, read-only, side-effect, or hardware-updated semantics are not represented in this header.
- PCIe capability-list linkage fields such as `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and enhanced capability `NEXT_PTR` must remain consistent with the matching offset/header layout and adjacent chunks.
- Reserved-looking names, duplicated families, and generated suffixes are intentional output from the register generator and should not be manually normalized.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding `BIF_CFG_DEV0_EPF3_0_PCIE_RTR_ENH_CAP_LIST`, `PCIE_ARI_*`, and earlier EPF3 capability/header definitions that establish where the visible EPF3 RTR timing data belongs in the extended capability chain.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` with the remaining masks, then continue into `BIF_CFG_DEV0_EPF6_0_LINK_STATUS2`, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, and RTR definitions for EPF6.
- The offset definitions for all visible registers are in `nbio_7_11_0_offset.h`, outside this chunk.
- The code paths that actually program endpoint-function command/status, MSI/MSI-X, AER, ACS/PASID/ARI, BAR sizing, power management, link control, and readiness-time reporting are outside this generated header.


### chunk_1d97c955fc73_0015 lines 34512-36956

# Chunk Research: chunk_1d97c955fc73_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 34512-36956

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 shift/mask header slice. It contains C preprocessor constants for PCIe/NBIO register bit positions (`__SHIFT`) and masks (`_MASK`). It defines no functions, structs, enums, inline helpers, branches, loops, direct register access, or local runtime state.

The range starts in the middle of the `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` register group: only the final masks for `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS` are visible before the complete `LINK_STATUS2` group begins. It then completes the visible tail of the `DEV0_EPF6` endpoint-function block, covers a full generated `DEV0_EPF7` endpoint-function block from vendor ID through reset-time reporting, and begins the `DEV1_RC0` root-complex/bridge block. The range ends in the middle of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, after shift definitions through `ECRC_ERR_SEVERITY`; the remaining severity shifts and all severity masks are in the following lines.

Visible address-block boundaries are:

- Tail of `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, inferred from the `BIF_CFG_DEV0_EPF6_0_*` prefix already active at the start of the chunk.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, starting at line 35099.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, starting at line 36108.

## APIs And Data Defined

The API surface is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT`: low bit index for a hardware field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

`BIF_CFG_DEV0_EPF6_0_*` content in this chunk covers the endpoint-function 6 tail:

- PCIe link-status-2 fields for de-emphasis, 8 GT/s equalization phase completion, link equalization request, RTM presence detection, crosslink resolution, downstream component presence, and DRS message receipt.
- MSI/MSI-X capability list, message control, address/data, extended data, mask, pending, and 64-bit variants.
- SATA capability and IDP index/data fields.
- PCIe vendor-specific extended capability header and scratch registers.
- Advanced error reporting capability, uncorrectable/correctable error status, masks, severity fields, ECRC/multi-header controls, TLP header logs, and TLP prefix logs.
- BAR enhanced capability and BAR1 through BAR6 capability/control fields.
- Power budget, dynamic power allocation, ACS, PASID, ARI, and readiness-time-reporting fields.

`BIF_CFG_DEV0_EPF7_0_*` repeats the endpoint-function layout for function 7:

- Standard PCI configuration-space style fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, BAR1-BAR6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor, power-management, SATA, MSI/MSI-X, PCIe, VSEC, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and RTR capability groups.
- PCIe device/link capability/control/status fields include max payload/read-request sizing, FLR, error enables/status, ASPM/link training controls, link speed/width, link capability 2, link control 2, and link status 2.
- AER fields include uncorrectable status/mask/severity, correctable status/mask, first-error/ECRC controls, and raw TLP header/prefix capture dwords.

`BIF_CFG_DEV1_RC0_*` begins a root-complex/bridge-oriented block:

- Standard bridge configuration-space fields: vendor/device ID, command/status, revision/class/prog-interface, cache/latency/header/BIST, BAR1/BAR2, primary/secondary/subordinate bus numbers, I/O base/limit, secondary status, memory and prefetchable memory base/limit, upper prefetchable base/limit, high I/O base/limit, capability pointer, ROM base, interrupt line/pin, bridge control, and extension control.
- Power-management and PCIe capabilities: PMI capability/status, PCIe capability, device capability/control/status, link capability/control/status, slot capability/control/status, root control/capability/status, device/link/slot capability 2 and control/status 2.
- MSI, subsystem ID, MSI map, vendor-specific extended capability, virtual channel capability/control/status, VC0 and VC1 resource capability/control/status, device serial number, and the start of AER uncorrectable status/mask/severity groups.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is implied by how driver code will use these macros with register access helpers:

- Capability-list `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and `NEXT_PTR` fields imply PCI/PCIe capability walking and extended-capability discovery outside this file.
- Command/control fields such as memory access enable, bus mastering, interrupt disable, PME enable, link disable/retrain, FLR initiation, ACS/PASID/ARI enables, DPA substate control, VC enable, and AER masks influence hardware behavior when consumers write the registers.
- Status fields such as link training, DL active, equalization completion, MSI pending, error status, slot/root status, VC negotiation pending, and RTR valid bits imply read or poll paths in consumers.
- Error status, mask, severity, TLP header log, and TLP prefix log fields imply an AER handling flow where software reads status/logs, applies masks/severity policy, and clears or reports errors according to PCIe semantics.
- BAR and bridge window fields imply configuration flows that size or program memory, prefetchable memory, and I/O apertures.

Those flows are not implemented here. This file only supplies numeric constants for code in other compilation units.

## State And Data Model

The represented state is PCIe/NBIO hardware register state:

- Identity and classification data: vendor/device IDs, revision/class/prog-interface fields, subsystem IDs, serial-number dwords, capability IDs, versions, and next pointers.
- Configuration enables and policy bits: command register bits, PME, interrupt disable, link power-management controls, max payload/read request sizes, FLR, atomic operation policy, IDO/LTR/OBFF, ACS controls, PASID, ARI function grouping, DPA substate control, and VC mappings.
- Link state: supported/current/target link speed, width, ASPM and exit latency fields, training and DL active status, equalization phase status, RTM presence, DRS, crosslink, and downstream component presence.
- Interrupt state: MSI/MSI-X address/data/mask/pending fields for endpoint functions and MSI/MSI-map fields for the root-complex block.
- Addressing and aperture state: BAR registers, BAR enhanced sizing controls, bridge bus numbers, I/O windows, memory windows, prefetchable windows, ROM bases, MSI/MSI-X table/PBA BAR indicators and offsets.
- Power and timing state: PCI PM capability/status/control, power budget data/select/capability, DPA latency and power-allocation fields, readiness-time reporting reset/DL-up/FLR/D3hot-to-D0 timings.
- Error and diagnostic state: AER uncorrectable/correctable status, masks, severity, first-error pointer, ECRC generation/check controls, multi-header controls, header logs, prefix logs, slot/root status, VC arbitration/resource status, and bridge/secondary status error bits.

The macros do not encode access type, reset values, write-one-to-clear behavior, destructive-read behavior, reserved-bit write policy, ordering requirements, or firmware ownership.

## Dependencies

- Register address, base-index, and address-block decode definitions are outside this chunk, likely in companion NBIO 7.11.0 offset/header files or other generated sections.
- Runtime consumers are expected to use AMDGPU register helpers and token-pasted field macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or ASIC-specific register tables. Those helpers are not present here.
- PCI/PCIe semantic interpretation depends on standard PCI configuration-space rules and PCIe capability/AER/ACS/PASID/ARI/VC specifications. This header only exposes bit layouts.
- `DEV0_EPF6`, `DEV0_EPF7`, and `DEV1_RC0` prefixes denote distinct hardware functions/blocks. Consumers must select the correct prefix for the targeted endpoint function or root-complex port.
- The `addressBlock:` comments identify generated decode blocks but not actual bus, device, function, offset, or MMIO access paths.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can compile cleanly while programming the wrong hardware bit, especially for bridge windows, BAR sizing, link control, FLR, MSI/MSI-X, ACS/PASID/ARI, VC, and AER fields.
- Boundary truncation is present at both ends. The first visible lines are only tail masks for `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`, and the last visible lines are only partial `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` shifts.
- Repetition is intentional. `EPF6` and `EPF7` have near-identical capability layouts, and `DEV1_RC0` shares many PCIe field patterns while representing a bridge/root-complex block. Manual deduplication or prefix substitution would be risky.
- Hardware fields named `*_MASK` generate macros ending in `_MASK_MASK`, for example AER mask-register fields. This spelling is part of the generated API and should not be normalized manually.
- Full-register masks such as `0xFFFFFFFFL` are used for address, scratch, log, pending, and data dwords. Changing literal width or suffix could affect packing and type behavior in helper macros.
- Status, clear, mask, severity, and reserved fields need external access semantics. The presence of a mask macro does not mean a field is writable or safe to preserve during read-modify-write.
- Bridge aperture and BAR fields are packed across low/high registers. Consumers must combine them according to PCI bridge rules rather than interpreting each macro in isolation.
- AER, link training, FLR, DPA, power-budget, and readiness-timing fields can affect reset, power management, and error recovery paths that likely coordinate with firmware and platform policy outside this header.

## Unresolved Cross-Chunk References

- Lines before 34512 contain the beginning of `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`, including its comment and shift definitions. This chunk only includes the final masks for that register.
- Lines after 36956 continue `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, including the remaining shifts and all masks, followed by additional root-complex AER fields.
- Complete `DEV0_EPF6` context begins before this chunk; only its tail from link status 2 through RTR is visible here.
- Complete `DEV1_RC0` context continues after this chunk; only the beginning through partial AER severity is visible here.
- Register offsets, base addresses, reset values, access permissions, enumerated field values, and driver call sites are outside this line range.


### chunk_e885f1c66c7e_0016 lines 36957-39403

# Chunk Research: chunk_e885f1c66c7e_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 36957-39403

## Scope

This chunk is a generated AMD NBIO 7.11.0 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, include directives, or include guard transitions are visible in this range.

The visible API consists of `#define` field metadata for PCIe/NBIO configuration registers. The naming convention is the standard AMD register-header form: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the already-positioned bit mask. Consumers are expected to combine these constants with matching register-address definitions from the corresponding `nbio_7_11_0_offset.h` header and common AMDGPU register helper macros.

The chunk begins in the middle of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` and ends in the middle of `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL`.

## APIs And Data Defined

The first section continues Root Complex 0 (`BIF_CFG_DEV1_RC0_*`) PCIe Advanced Error Reporting and extended capability field maps:

- Tail of `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`, defining severity bits for unsupported request, ACS violation, internal uncorrectable, MC-blocked TLP, atomic-op egress-blocked, TLP-prefix-blocked, poisoned-TLP egress-blocked, and masks for the full visible AER uncorrectable-severity set.
- Correctable-error status and mask registers: receive error, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal, and correctable internal error.
- AER capability/control and log registers: first-error pointer, ECRC generation/check controls, multi-header received controls, four TLP header-log dwords, root error command/status/source ID, and four TLP prefix-log dwords.
- Secondary PCIe extended capability metadata, link control 3, lane error status, and per-lane 8.0 GT/s equalization controls for lanes 0-15. Each equalization control register exposes downstream TX preset, downstream RX preset hint, upstream TX preset, and upstream RX preset hint fields.
- ACS extended capability, ACS capability, and ACS control fields for source validation, translation blocking, P2P request/completion redirect, upstream forwarding, P2P egress control, direct-translated P2P, and egress-control vectors.
- Data Link Feature (`DLF`) extended capability, local/remote DLF support bitmaps, and DLF exchange/valid bits.
- 16.0 GT/s PHY capability and status fields: link status, local/RTM parity mismatch bitmaps, and per-lane 16 GT/s DSP/USP TX preset fields for lanes 0-15.
- Margining extended capability, margining port capability/status, and per-lane margining control/status fields for lanes 0-15.
- Retimer (`RTR`) extended capability and visible `RTR_DATA1`/`RTR_DATA2` fields, including port number, retimer count, status/control bits, and message code.

The middle of the chunk starts a new address block marker, `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, and defines Endpoint Function 0 instance 0 (`BIF_CFG_DEV1_EPF0_0_*`) PCI/PCIe configuration-space field maps:

- Baseline PCI configuration header fields: vendor ID, device ID, command/status bits, revision/class codes, cache line, latency, header type, BIST, BAR 1-6 base-address fields, subsystem/adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, and vendor capability list.
- Power management capability and status/control fields: PM capability list, version, PME clock, immediate-readiness, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, B2/B3 support, bus power enable, and PMI data.
- PCIe capability, device capability/control/status, and link capability/control/status fields. These cover max payload/read-request sizes, phantom/extended tags, error-reporting enables, relaxed ordering/no-snoop, FLR, link speed/width, ASPM/PM support, link training/retrain/disable, common clock, extended sync, link bandwidth notifications, DRS signaling, and data-link active state.
- PCIe Capability 2 registers: completion timeout, ARI, atomic operations, IDO, LTR, TPH, ten-bit tags, OBFF, TLP prefix support/blocking, emergency power reduction, FRS, supported speeds, crosslink, lower SKP OS support, RTM presence detect, DRS, and 8 GT/s equalization status.
- MSI and MSI-X capability fields: MSI enable/multi-message controls, 64-bit and per-vector masking capabilities, extended message data, message address/data, masks, pending bits, MSI-X table/PBA BIR and offset fields, and MSI-X table size/function mask/enable.
- SATA capability/index/data fields and vendor-specific PCIe extended capability fields.
- Virtual Channel extended capability and VC0/VC1 resource fields: port VC capability/control/status, TC/VC maps, arbitration capability/table offsets, rejection bits, and enable/load/status bits.
- Endpoint AER fields mirroring the RC0 error model: AER capability list, uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- Resizable BAR extended capability and per-BAR 1-6 capability/control fields: supported size bitmaps, BAR index, total count, selected BAR size, and upper supported-size bits.
- Power Budgeting and Dynamic Power Allocation extended capability fields: data select, base power, data scale, PM state/substate, type, rail, system allocated bit, DPA substate maximum, transition latency unit/value, power allocation scale, latency indicator, DPA status/control, and substate power allocations 0-7.
- Secondary PCIe extended capability, link control 3, lane error status, 8 GT/s lane equalization controls for lanes 0-15, ACS, PASID, LTR, ARI, DLF, 16 GT/s PHY/link/parity/equalization, and PCIe margining fields.

The final visible section is the EPF0_0 margining lane register family. It fully defines margining control/status fields for lanes 0-14 and defines all but the final payload mask for lane 15 control inside this chunk.

## Control Flow

There is no executable control flow in this chunk. It is declarative compile-time metadata for decoding and constructing 32-bit PCIe/NBIO configuration register values.

The typical consuming flow is:

1. An AMDGPU NBIO or PCIe implementation file includes the matching NBIO offset header for register addresses and this `*_sh_mask.h` header for field positions.
2. Driver code uses helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, or direct mask/shift operations to build or decode register values.
3. The resulting values are read from or written to PCIe/NBIO configuration space through AMDGPU MMIO/config-space access paths.

Within this range, the visible constants describe error reporting, PCI/PCIe capability advertisement and control, interrupt capability tables, virtual channels, resizable BARs, power budgeting/DPA, retimers, equalization, ACS/PASID/LTR/ARI, data-link features, 16 GT/s PHY status, and lane margining. The ordering and sequencing policy for programming those registers is outside this chunk.

## State And Data Effects

The header has no mutable software state and performs no reads or writes. Its constants describe hardware state fields that other code may read or program:

- AER fields report, mask, and classify correctable and uncorrectable PCIe errors; root error fields identify received error messages and source IDs.
- Link capability/control/status fields advertise and control link speed, width, power management, retraining, equalization, DRS, data-link active state, and bandwidth notifications.
- MSI/MSI-X fields describe interrupt delivery capability, message data/address locations, per-vector masking, pending bits, table location, and PBA location.
- ACS, PASID, ARI, LTR, DLF, VC, and vendor-specific capability fields expose protocol capabilities and routing/control state used by PCIe enumeration and driver policy.
- Resizable BAR, Power Budgeting, and DPA fields describe resource sizing and power/substate accounting controls for the endpoint.
- Lane equalization, 16 GT/s parity/status, retimer, and margining fields describe physical-link tuning and diagnostics on a per-lane basis.

The key invariant is bit-exactness. A wrong shift or mask still compiles but causes consumers to set or decode the wrong hardware bit, which can misreport PCIe capability state, corrupt configuration writes, or interfere with link training, error handling, interrupt setup, or power management.

## Dependencies

- The matching register-address definitions are outside this file, normally in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. This chunk defines field positions only and cannot identify MMIO/config-space addresses by itself.
- Consumers depend on the AMD register macro naming convention. The token spelling is part of the source-level API because helper macros and call sites refer to names like `BIF_CFG_DEV1_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- The values are ASIC-specific to NBIO 7.11.0. Nearby NBIO generations may contain similar register names with different fields or masks.
- PCIe semantic dependencies are implicit: many fields mirror PCI Express Base Specification concepts such as AER, MSI/MSI-X, ACS, PASID, LTR, ARI, DLF, DPA, Resizable BAR, link equalization, and margining.
- The repeated lane and BAR families depend on consistent instance numbering. For example, `PCIE_LANE_0_EQUALIZATION_CNTL` through lane 15 share the same bit layout, as do `LANE_0_MARGINING_LANE_*` through lane 15 and `PCIE_BAR1_*` through BAR6.

## Risks And Invariants

- This is generated hardware-contract data. Manual edits risk diverging from the authoritative register database and from the offset header generated for the same ASIC.
- The chunk boundaries split register definitions. A per-file merged report must join the earlier `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY` fields and the later `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL/STATUS` fields before treating either as complete.
- Some macro names intentionally contain repeated suffixes such as `*_MASK__SHIFT` and `*_MASK_MASK` for mask registers. These are not typographical errors; they distinguish a field named `..._MASK` from the generated field mask macro.
- Repeated lane families are high-risk for off-by-one or copy/paste errors. Lane index in the register name and field name must stay aligned across equalization, 16 GT/s preset, and margining control/status definitions.
- PCIe AER masks and severities are high-risk because incorrect bit definitions can hide fatal/nonfatal errors, report false source IDs, or classify uncorrectable errors with the wrong severity.
- Link control and equalization bits are high-risk because incorrect programming can retrain, disable, or mis-tune the link.
- BAR, MSI/MSI-X, and VC fields are high-risk because they affect resource sizing, interrupt routing, and traffic class/resource mapping.
- Fields with full-width masks such as TLP header logs, TLP prefix logs, BAR base addresses, MSI masks/pending bits, SATA IDP data, and vendor-specific dwords should not be treated as narrow fields.
- Reserved-looking all-ones fields such as `LINK_CAP_16GT__RESERVED_MASK` and `LINK_CNTL_16GT__RESERVED_MASK` need cautious read/modify/write handling by consumers even though this header only exposes masks.

## Unresolved Cross-Chunk References

- Lines before 36957 contain the comment heading and earlier shift definitions for `BIF_CFG_DEV1_RC0_PCIE_UNCORR_ERR_SEVERITY`; this chunk starts at `UNSUPP_REQ_ERR_SEVERITY__SHIFT` and therefore only partially covers that register.
- The RC0 PCIe configuration block began before this range. This chunk continues AER and extended capability definitions but does not include the full RC0 PCI/PCIe base capability context.
- The `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` marker appears at line 37733, so the EPF0_0 endpoint function block starts within this chunk and continues past it.
- Lines after 39403 complete `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL` with `LANE_15_MARGIN_PAYLOAD_MASK`, then define `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_STATUS` and the EPF0_0 retimer capability/data fields.
- The matching offset/base-index data and all runtime users are outside this chunk. This report cannot determine absolute register addresses, access methods, reset values, or policy decisions from the visible lines alone.


### chunk_10a86f9c2bd0_0017 lines 39404-41852

# Chunk Research: chunk_10a86f9c2bd0_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 39404-41852

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains 2,136 `#define` constants and no functions, types, executable statements, or storage definitions. Its public API is the set of preprocessor symbols used by DRM/AMDGPU register access code to extract or compose bitfields in PCI/PCIe configuration-space registers.

The chunk starts in the tail of a previous register block at line 39404, covers a full `BIF_CFG_DEV1_EPF1_0` endpoint-function address block, then starts the `BIF_CFG_DEV2_RC0` root-complex block and stops mid-register at line 41852.

## APIs And Register Families

The API pattern is consistent:

- `...__FIELD__SHIFT` gives the bit offset for a hardware register field.
- `...__FIELD_MASK` gives the corresponding mask literal, commonly 8-, 16-, or 32-bit wide with an `L` suffix.
- Register block comments, such as `//BIF_CFG_DEV1_EPF1_0_DEVICE_CAP`, group related shift/mask pairs but are not machine-visible APIs.

Visible register families:

- Lines 39404-39434 finish `BIF_CFG_DEV1_EPF0_0` lane-15 margining/status and RTR data definitions from the previous chunk.
- Lines 39435-40589 define `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, exposed through `BIF_CFG_DEV1_EPF1_0_*`.
- Lines 40590-41852 define the beginning of `addressBlock: nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, exposed through `BIF_CFG_DEV2_RC0_*`.

Important `BIF_CFG_DEV1_EPF1_0` groups include:

- Standard PCI header fields: vendor/device ID, command/status, revision/class, BAR1-BAR6, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management capability fields: PM capability list, PM capability, and PM status/control.
- PCIe capability fields: device/link capability, control, and status, including PCIe Cap2/Link2 fields and link equalization status.
- MSI/MSI-X fields: capability list, MSI message control/address/data/mask/pending variants, and MSI-X table/PBA metadata.
- Vendor/SATA-specific fields: vendor capability list, SATA capability/index/data, and PCIe vendor-specific enhanced capability header/data.
- AER fields: uncorrectable/correctable error status, masks, severity, AER capability/control, header logs, and TLP prefix logs.
- BAR enhanced capability fields: BAR1-BAR6 capability/control pairs.
- Power budget and DPA fields: power budget data selection/data/capability and DPA capability/status/control/substate power allocation fields.
- Isolation/virtualization fields: ACS, PASID, ARI, SR-IOV, VF BARs, VF resizable BARs, and RTR data.

Important `BIF_CFG_DEV2_RC0` groups include:

- Standard bridge-style PCI header fields: vendor/device ID, command/status, class/header/BIST, base addresses, bus-number/latency, I/O and memory window base/limit registers, secondary status, ROM BAR, interrupt registers, bridge control, and extended bridge control.
- Power management and PCIe capability fields similar to the endpoint block, with root-complex additions for slot capability/control/status, root control/capability/status, and Slot2 fields.
- MSI and subsystem/MSI-map fields.
- PCIe vendor-specific, virtual channel, device serial number, AER, root error command/status/source ID, header logs, and TLP prefix logs.
- Secondary PCIe extended capability fields: Link Control 3, lane error status, and per-lane 8 GT/s equalization control for lanes 0-15.
- ACS and Data Link Feature capability/status/control fields.
- 16 GT/s PHY capability fields: enhanced capability list, link cap/control/status, parity mismatch status, and per-lane 16 GT/s equalization control for lanes 0-8, with lane 8 incomplete in this chunk.

## Control Flow

There is no runtime control flow. The only flow-like structure is the declaration order, which mirrors hardware register layout and PCI/PCIe capability ordering. Consumers impose behavior by combining these constants with register reads/writes, usually through AMDGPU bitfield helpers or direct mask/shift operations.

## State Model

The constants describe externally maintained hardware state in PCI/PCIe configuration-space registers:

- Endpoint state for `DEV1_EPF1_0`, including configuration header values, power management, PCIe link/device state, MSI/MSI-X state, AER logs, virtualization controls, and VF resource layout.
- Root-complex state for `DEV2_RC0`, including bridge windows, slot/root status, virtual channels, AER root error reporting, lane error/equalization state, ACS policy, Data Link Feature negotiation, and 16 GT/s PHY/equalization state.

These macros do not allocate or mutate state. Reads and writes elsewhere in the driver determine whether fields are read-only status, write-one-to-clear status, programmable control, or capability metadata.

## Dependencies

This chunk depends on naming and layout conventions shared with the rest of the generated ASIC register headers:

- Register address/offset definitions are not present here and are expected from the matching NBIO offset/header files.
- Consumers must include this header before using the `BIF_CFG_DEV1_EPF1_0_*` and `BIF_CFG_DEV2_RC0_*` bitfield names.
- The field semantics depend on PCI, PCIe, PCIe extended capability, AER, ACS, SR-IOV, DPA, Data Link Feature, and PHY/equalization specifications, plus AMD NBIO-specific generated register metadata.
- The endpoint/root-complex naming convention must stay aligned with sibling chunks for `DEV1_EPF0`, later `DEV2_RC0` definitions, and any corresponding address definitions.

## Risks

- The chunk begins mid-register: line 39404 is only `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL__LANE_15_MARGIN_PAYLOAD_MASK`; the matching comment and shift definitions are in the previous chunk. A standalone parser may misclassify this as an orphan define.
- The chunk ends mid-register: line 41852 defines only `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT__LANE_8_DSP_16GT_TX_PRESET__SHIFT`; the remaining lane 8 shift/mask definitions are in the next chunk.
- Because this is generated hardware metadata, manual edits are high risk. Wrong masks or shifts can silently corrupt register programming, especially for write-one-to-clear AER/status bits and capability/control fields.
- Many similarly named fields recur across endpoint/root-complex blocks and lanes. Regex-based consumers must match the full prefix, not just suffixes like `DEVICE_CNTL`, `LINK_STATUS`, or `LANE_0_EQUALIZATION_CNTL`.
- Some masks are full-width `0xFFFFFFFFL`; consumers must use unsigned-width-safe operations to avoid sign-extension or truncation issues on unusual host/compiler assumptions.

## Unresolved Cross-Chunk References

- Previous chunk: complete `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_LANE_CNTL` definitions preceding the first line here.
- Previous chunks: broader `DEV1_EPF0` address block and any earlier lane margining definitions needed to compare lane 15 patterns.
- Next chunk: remaining `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT` definitions and subsequent 16 GT/s lane equalization definitions.
- Other files/chunks: matching register offset/address definitions for every `BIF_CFG_DEV1_EPF1_0_*` and `BIF_CFG_DEV2_RC0_*` symbol.
- Driver call sites: actual read/write behavior, locking, and side effects are outside this header and must be resolved in consumers of these mask/shift macros.


### chunk_c297c4d2069b_0018 lines 41853-44302

# Chunk Research: chunk_c297c4d2069b_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 41853-44302

## Scope And Role

This chunk is part of a generated AMDGPU NBIO 7.11.0 register-field mask header. It exports C preprocessor constants for register bit shifts and masks, not callable functions. The macros describe PCIe configuration-space fields for DEV2 root-complex/function blocks:

- Tail of `BIF_CFG_DEV2_RC0` PCIe 16 GT/s equalization and margining definitions.
- Complete visible `addressBlock: nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, covering EPF0 conventional PCI config header fields, PCIe capabilities, MSI/MSI-X, SATA capability, vendor-specific capability, virtual channel, AER, BAR enhanced capability, power budget, DPA, ACS/PASID/LTR/ARI/DLF, 16 GT/s PHY/equalization, margining, and reset-time-reporting definitions.
- Start of `addressBlock: nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, covering EPF1 conventional PCI config fields through the first part of `DEVICE_CNTL2`.

The chunk contains roughly 2,135 `#define` entries and 310 distinct register comment groups within the requested line range.

## APIs And Exports

The public surface is the macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the right-shift amount for a field.
- `<REGISTER>__<FIELD>_MASK` gives the in-place bit mask for that field.
- Register groups are introduced by comments such as `//BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2`; address-block comments separate larger generated register namespaces.

The visible exported register-field families include:

- `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT`, with downstream/upstream 16 GT/s TX preset fields.
- `BIF_CFG_DEV2_RC0_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, per-lane `MARGINING_LANE_CNTL`, per-lane `MARGINING_LANE_STATUS`, `PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`.
- `BIF_CFG_DEV2_EPF0_0_*` conventional PCI configuration header macros: vendor/device ID, command/status, revision/class, cache/latency/header/BIST, BARs 1-6, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency.
- `BIF_CFG_DEV2_EPF0_0_*` capability blocks for vendor capability, PMI, PCIe, MSI, MSI-X, SATA, vendor-specific enhanced capability, VC, AER, BAR enhanced capability, power budgeting, DPA, secondary PCIe, ACS, PASID, LTR, ARI, data link feature, 16 GT/s PHY, lane margining, and reset-time reporting.
- `BIF_CFG_DEV2_EPF1_0_*` conventional PCI and PCIe capability fields from vendor/device ID through `DEVICE_CNTL2`.

Consumers are expected to include this header together with companion offset/index headers for NBIO 7.11.0. Driver code can then compose or decode register values using the standard pattern:

```c
field = (value & BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2__LTR_EN_MASK) >>
        BIF_CFG_DEV2_EPF0_0_DEVICE_CNTL2__LTR_EN__SHIFT;
```

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. Continue the `BIF_CFG_DEV2_RC0` register namespace from a prior chunk, starting inside lane 8 16 GT/s equalization.
2. Finish the visible RC0 PCIe margining and RTR capability definitions.
3. Enter `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` at line 42215 and emit EPF0 register-field masks in PCI config-space/capability-list order.
4. Enter `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` at line 43917 and begin the same EPF-style sequence for EPF1.
5. Stop at line 44302 while still inside the EPF1 `DEVICE_CNTL2` mask definitions.

Runtime behavior is supplied by external AMDGPU code that reads/writes NBIO registers. This header only supplies the constants those accessors need.

## State And Data Model

The represented state is hardware register state:

- PCI command/status enables and errors: I/O, memory, bus master, SERR, interrupt disable, target/master abort, system error, and interrupt status bits.
- PCIe device/link capability and control: payload size, read request size, FLR, relaxed/no-snoop ordering, extended tags, LTR, ARI, atomic operations, OBFF, completion timeout, supported link speeds, negotiated width, training, data link active, bandwidth notifications, and equalization controls.
- Power management: PMI power state, PME enable/status, data select/scale, D1/D2 and PME support, bus power enable, power budget entries, and dynamic power allocation substates.
- Interrupt capabilities: MSI and MSI-X control, table/PBA layout, mask/pending bits, and 32/64-bit message data/address fields.
- Error reporting: AER uncorrectable/correctable status, masks, severities, ECRC capability/control, header logs, and TLP prefix logs.
- Isolation/routing capabilities: ACS, PASID, LTR, ARI, virtual channels, data link feature exchange, BAR sizing/control, and reset time reporting.
- PCIe physical/link tuning: 8 GT/s and 16 GT/s lane equalization presets, per-lane margining command/status payloads, lane error status, local/RTM parity mismatch, and link status at 16 GT/s.

Most lane and capability groups are repeated with identical field layouts across lanes 0-15 or BARs 1-6. The numeric masks indicate field width and position; no symbolic enum values for field meanings are defined here.

## Dependencies And Integration

This header depends on the C preprocessor only. Its practical dependencies are external:

- Companion generated headers usually provide register offsets/addresses for the same `BIF_CFG_DEV2_*` register names.
- AMDGPU register helper macros/functions consume these `_MASK` and `__SHIFT` constants when packing or unpacking hardware values.
- PCIe specification semantics are implicit in field names such as `FLR_CAPABLE`, `LTR_SUPPORTED`, `ACS_VIOLATION`, `PME_STATUS`, `OBFF_EN`, and `SUPPORTED_LINK_SPEED`; this header does not document legal values or side effects.
- The namespace encodes hardware block identity (`DEV2`, `RC0`, `EPF0_0`, `EPF1_0`) and must align with generated offset headers and ASIC register XML/source data.

The file is likely included transitively by AMDGPU NBIO/PCIe management code. Because it is a generated mask file, downstream code should not infer register addresses from declaration order in this chunk.

## Risks And Edge Cases

- The chunk begins mid-register group: line 41853 is not the start of `BIF_CFG_DEV2_RC0_LANE_8_EQUALIZATION_CNTL_16GT`. Any merged report should reconstruct lane 8 from the prior chunk.
- The chunk ends mid-register group: `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2` continues after line 44302 with masks for emergency power reduction, ten-bit tag requester enable, OBFF, and end-to-end TLP prefix blocking, followed by more EPF1 capability registers.
- Repetitive generated definitions create copy/paste risk if manually modified. Lane-number, function-number, field-name, shift, and mask suffixes must stay synchronized.
- Some field names include `MASK` as part of the register field name, producing macro suffixes like `__DLP_ERR_MASK_MASK`. This is intentional for registers that mask AER status bits, but can confuse simple parsers that assume a single trailing `_MASK`.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` use an `L` suffix. On unusual C ABIs where `long` is 32-bit signed, callers must avoid signed overflow assumptions and should rely on the kernel's existing unsigned register types.
- Hardware side effects are not visible here. For example, status bits may be write-one-to-clear, FLR initiation may trigger reset behavior, and link retrain/control bits can affect PCIe training; these semantics must come from PCIe/NBIO documentation or call-site conventions.
- The macros expose field positions, not validation. Callers must clamp field values before shifting them into masks.

## Unresolved Cross-Chunk References

- Previous chunk: full definitions for `BIF_CFG_DEV2_RC0_LANE_0_EQUALIZATION_CNTL_16GT` through the first line of lane 8 are outside this range. This chunk sees only lane 8 `USP_16GT_TX_PRESET` shift/masks and lanes 9-15.
- Previous chunks likely contain earlier `BIF_CFG_DEV2_RC0` conventional PCIe capability and AER definitions that contextualize the RC0 margining/RTR tail visible here.
- Next chunk: the remainder of `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and the rest of the EPF1 capability sequence are outside this range.
- Companion non-mask headers are needed to map these register names to actual MMIO/config-space offsets.
- Call sites using these macros are not visible in this chunk, so actual read/write ordering, locking, reset sequencing, and error handling remain unresolved.


### chunk_4086e9f2212c_0019 lines 44303-46752

# Chunk Research: chunk_4086e9f2212c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 44303-46752

## Scope

This chunk is a data-only slice of the generated AMD NBIO 7.11.0 shift/mask header. It contains C preprocessor constants for hardware register bitfields. There are no functions, structs, enums, inline helpers, include directives, runtime branches, or storage definitions in this range.

The range contains 2,134 visible `#define` lines across 2,450 source lines. The macro API follows the generated AMD register-header convention:

- `REGISTER__FIELD__SHIFT` gives the low bit position for a field.
- `REGISTER__FIELD_MASK` gives the field mask.

The visible register namespace is PCI/NBIF configuration space for device 2 endpoint functions:

- `BIF_CFG_DEV2_EPF1_0_*`: continuation from `DEVICE_CNTL2` masks, then the later PCIe capability, MSI/MSI-X, SATA, vendor-specific, AER, resizable BAR, power budget, DPA, ACS, PASID, ARI, and RTR definitions.
- `BIF_CFG_DEV2_EPF2_0_*`: a full visible endpoint-function block from standard PCI identity/header fields through RTR data.
- `BIF_CFG_DEV2_EPF3_0_*`: a partial endpoint-function block from standard PCI identity/header fields through the start of `PCIE_PWR_BUDGET_ENH_CAP_LIST`.

## APIs And Data Defined

The public API surface is the macro namespace itself. Consumer code includes this header with `nbio_7_11_0_offset.h` and uses exact register/field names with AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask/shift operations, and SOC15 register access paths.

The EPF1 portion starts inside `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2`, with only the final masks visible for emergency power reduction request, ten-bit tag requester enable, OBFF enable, and end-end TLP prefix blocking. It then defines:

- PCIe Gen2 link capability/control/status fields: supported link speeds, crosslink, SKP OS support, RTM presence detection, DRS, target link speed, compliance controls, autonomous speed disable, deemphasis, transmit margin, equalization status, and downstream component presence.
- MSI and MSI-X fields: capability-list ID/next pointer, MSI enable/multiple-message/64-bit/per-vector/extended-data controls, MSI message addresses/data/masks/pending bits including 64-bit variants, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- SATA capability/IDP fields: capability revisions, BAR location/offset, IDP index/data, and reserved fields.
- Vendor-specific extended capability fields: enhanced capability header, VSEC header, and two full-width scratch registers.
- PCIe Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control, TLP header logs, and TLP prefix logs.
- Resizable BAR fields for BAR1-BAR6: supported size, BAR index, total BAR count, selected size, and upper supported-size bits.
- Power-management extensions: power-budget capability list, data select, data fields, system allocated flag, Dynamic Power Allocation capability/status/control and per-substate allocations.
- Isolation and function extensions: ACS capability/control, PASID capability/control, ARI capability/control, routing enhanced capability list, and `RTR_DATA1`/`RTR_DATA2`.

The EPF2 block starts at `addressBlock: nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` and exposes a complete endpoint-function macro family in this range. It includes:

- Standard PCI configuration header fields: vendor ID, device ID, command, status, revision ID, programming interface, subclass, base class, cache line, latency timer, header type/device type, BIST, BAR1-BAR6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability list, and writable adapter ID.
- Power-management capability/status fields: capability list, PM version, PME clock, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, and bridge-extension bits.
- PCIe capability registers: PCIe capability list, capability metadata, device capability/control/status, link capability/control/status, second device/link capability/control/status, and reserved/status placeholders.
- Interrupt capability registers: same MSI/MSI-X groups as EPF1.
- SATA, vendor-specific, AER, TLP header/prefix log, BAR extension, power budget, DPA, ACS, PASID, ARI, and RTR groups mirroring the EPF1 later-capability layout.

The EPF3 block starts at `addressBlock: nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp`. Within this chunk it covers:

- Standard PCI identity/header/resource fields from vendor ID through writable adapter ID.
- Power-management capability/status fields.
- Additional USB-like timing/config fields visible only in the EPF3 portion of this chunk: `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability, device/link capability/control/status, second-generation capability/control/status, MSI/MSI-X, SATA, vendor-specific, AER, TLP header/prefix log, and resizable BAR definitions through BAR6.
- The beginning of `PCIE_PWR_BUDGET_ENH_CAP_LIST`, containing only `CAP_ID__SHIFT` and `CAP_VER__SHIFT` before the chunk ends.

Important repeated field families include:

- PCI command/status bits for I/O, memory, bus mastering, special cycle, memory-write-invalidate, parity response, SERR, fast back-to-back, interrupt disable, capability list, target/master aborts, system error, detected parity, and DEVSEL timing.
- PCIe device capability/control/status fields for payload size, phantom functions, extended tags, endpoint L0s/L1 latencies, role-based error reporting, captured slot power, FLR, relaxed ordering, no-snoop, max read request, correctable/nonfatal/fatal/unsupported-request reporting, aux power, transactions pending, and second-generation options such as completion timeout, ARI forwarding, atomic ops, IDO, LTR, OBFF, ten-bit tags, and TLP prefix behavior.
- Link fields for max/current speed and width, ASPM/L0s/L1 behavior, clock power management, extended sync, link disable/retrain/common clock, bandwidth notification, equalization status, crosslink, and DRS-related status.
- AER fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, MC blocked TLP, AtomicOp egress blocking, TLP prefix blocking, and poisoned TLP egress blocking.

## Control Flow

There is no runtime control flow inside this chunk. The only "control" behavior is indirect: C code can use the macros to compose values that are written into NBIO/PCIe configuration registers, or to decode values read from those registers.

The expected consuming flow is:

1. A source file includes `nbio_7_11_0_sh_mask.h` together with the matching `nbio_7_11_0_offset.h`.
2. Register helper macros paste or reference `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
3. Driver code performs read-modify-write, status polling, or direct writes through AMDGPU SOC15/MMIO/config-space accessors.
4. Hardware interprets the resulting bit patterns as PCIe endpoint configuration, capability, power, interrupt, BAR, routing, and error-reporting state.

No access ordering, locking, read-modify-write policy, reset sequencing, or error-handling behavior is visible in this header slice.

## State And Data Effects

This chunk has no mutable software state and performs no I/O by itself. Its constants describe mutable hardware state in NBIO/NBIF PCIe configuration space:

- Standard PCI identity, class, command/status, BAR, ROM, interrupt, and capability-list state.
- Power-management capability/status state and bridge-extension flags.
- PCIe device and link capability/control/status state, including power-management, ordering, tag, atomic operation, latency tolerance, OBFF, link training, and equalization fields.
- MSI/MSI-X interrupt capability state, including target addresses, data payloads, masks, pending bits, table descriptors, and PBA descriptors.
- SATA capability and indexed data-port state.
- Vendor-specific extended capability scratch state.
- AER status/mask/severity/control/logging state for both correctable and uncorrectable errors.
- Resizable BAR capability/control state for BAR1-BAR6.
- Power budget and DPA power-allocation state.
- ACS, PASID, ARI, and routing-related capability/control state.

Because this is generated macro data, the main effect of an incorrect constant is silent hardware misprogramming in consumers. A wrong shift or mask can make otherwise valid C code read, set, clear, preserve, or poll the wrong bits.

## Dependencies

- Direct in-tree include site for both the offset and shift/mask headers is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`.
- Display resource files include the matching `nbio_7_11_0_offset.h`, but not this shift/mask header directly in the local search window.
- The matching address/base-index definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk supplies bit layouts only.
- Consumers depend on AMDGPU register helper macros and SOC15 accessors that expect exact generated token names.
- The numeric values are ASIC-generation-specific. Similar PCIe/NBIO symbols appear in neighboring NBIO headers, but those should not be treated as interchangeable with `nbio_7_11_0_sh_mask.h`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Every shift and mask encodes an ASIC register contract.
- Macro spelling is part of the API. Token-pasting helpers can break at compile time if names change, and direct consumers can silently target the wrong endpoint if EPF suffixes are mixed.
- EPF1, EPF2, and EPF3 layouts are highly repetitive but not identical in this slice. EPF3 includes visible `SBRN`, `FLADJ`, and `DBESL_DBESLD` fields, while EPF2 in this chunk proceeds directly from PM status/control to PCIe capability list.
- The chunk starts mid-register and ends mid-register. Local completeness checks must not assume `DEVICE_CNTL2` for EPF1 or `PCIE_PWR_BUDGET_ENH_CAP_LIST` for EPF3 is fully visible here.
- Reserved fields and full-width masks are still part of the hardware data contract. Consumers should preserve reserved bits during read-modify-write unless an authoritative programming guide says otherwise.
- AER, MSI/MSI-X, ACS, PASID, ARI, DPA, and power-budget fields affect error handling, interrupt routing, isolation, addressing, and power behavior. Bitfield mistakes in these groups can have broad system effects despite being simple constants.
- Repeated BAR extension groups must keep BAR instance numbers aligned with their macro names. Mechanical deduplication would break the exported register namespace.
- Manual edits to generated headers risk divergence from the hardware register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines immediately before 44303 contain the earlier `BIF_CFG_DEV2_EPF1_0_DEVICE_CNTL2` shift definitions and the first masks for completion timeout, ARI, atomic ops, IDO, and LTR. This chunk starts at the `EMER_POWER_REDUCTION_REQUEST_MASK`, so the EPF1 `DEVICE_CNTL2` register is incomplete locally.
- The earlier EPF1 standard PCI, PM, PCIe capability, device capability/control/status, link capability/control/status, and device-capability-2 definitions are outside this range.
- Lines after 46752 complete `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST` with `NEXT_PTR__SHIFT` and all masks, then continue into EPF3 power-budget data, DPA, ACS, PASID, ARI, RTR, and later endpoint/function blocks.
- Register offsets, base indices, and any address-space routing details are outside this shift/mask chunk and must be resolved from `nbio_7_11_0_offset.h`.
- Actual runtime users of individual `BIF_CFG_DEV2_EPF1_0_*`, `BIF_CFG_DEV2_EPF2_0_*`, and `BIF_CFG_DEV2_EPF3_0_*` fields are not visible in this chunk. The chunk only proves the generated bitfield API exists.
- The generator or upstream register database that produced these macros is not visible here, so field-width intent, reserved-bit policy, and endpoint-function differences cannot be validated from this slice alone.


### chunk_c6a251ac9de4_0020 lines 46753-49214

# Chunk Research: chunk_c6a251ac9de4_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 46753-49214

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register field mask header slice. It contains C preprocessor constants only: no executable code, functions, structs, enums, storage definitions, includes, or include-guard boundaries are visible inside the requested range.

The range defines 2,135 `#define` entries across 319 visible register comment groups: 1,070 `__SHIFT` macros and 1,065 `_MASK` macros. The mismatch is caused by chunk boundaries. The chunk starts inside `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST`, after two shift definitions already appeared in the previous chunk, and ends inside `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`, before the remaining shifts and masks.

The macro naming convention is the standard generated AMD register-header API:

- `REGISTER__FIELD__SHIFT` gives a field's least-significant bit position.
- `REGISTER__FIELD_MASK` gives the raw packed mask for that field.
- `// addressBlock:` and `//REGISTER` comments group macros by generated hardware register block, but do not emit symbols.

## APIs And Macro Surface

This chunk exports compile-time field metadata for NBIO/NBIF PCIe configuration-space blocks under `BIF_CFG_DEV2_*`.

Visible regions are:

- EPF3 tail: `BIF_CFG_DEV2_EPF3_0_*` from the trailing `PCIE_PWR_BUDGET_ENH_CAP_LIST` fields through power budget, Dynamic Power Allocation, Access Control Services, PASID, Alternative Routing-ID Interpretation, and Readiness Time Reporting data fields.
- EPF4 full address block: line 46931 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`. The block covers standard PCI config header fields, PCI/PCIe capabilities, MSI/MSI-X, SATA capability registers, vendor-specific extended capability registers, Advanced Error Reporting, Resizable BAR fields, power budget, DPA, ACS, PASID, ARI, and RTR.
- EPF5 full address block: line 47940 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp`. It mirrors the EPF4 PCI/PCIe, interrupt, SATA, vendor-specific, AER, BAR, power-management, DPA, ACS, PASID, ARI, and RTR macro families, with all symbols prefixed `BIF_CFG_DEV2_EPF5_0_`.
- EPF6 beginning: line 48936 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp`. This chunk covers EPF6 standard PCI identity/header/BAR/capability-pointer fields, PM capability/status fields, PCIe capability, device capability/control/status, link capability, and only the first seven link-control shift fields.

Important field groups visible in the chunk include:

- Standard PCI config fields: vendor ID, device ID, command bits, status bits, revision/class bytes, cache line, latency, header type, BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI command/status controls: I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, palette snoop, parity error response, SERR, interrupt disable, detected parity, DEVSEL timing, signaled/received aborts, master data parity error, and interrupt status.
- Power management fields: PM capability list, PM version, PME clock/support, immediate-readiness/no-soft-reset indicators, D1/D2 support, power state, PME enable/status, data select/scale, bus-power enable, and PMI data.
- PCIe capability fields: PCIe capability list, device type, slot implemented, interrupt message number, function-level reset capability/control, error enables, relaxed ordering, max payload/read request size, extended tags, no-snoop, transaction-pending, link speed/width, ASPM/PM support, link retraining/disable, common clock, extended sync, and link bandwidth interrupt/status fields where visible.
- Device/link second capability fields for EPF4 and EPF5: completion-timeout support/control, ARI forwarding, atomic operation routing/completer support, LTR, TPH, OBFF, emergency power reduction, 10-bit tag support, lower-sk-p ordered-set controls, equalization/preset fields, selectable de-emphasis, DRS, and retimer presence.
- Interrupt capability fields: MSI capability list/control, 64-bit message address/data, per-vector mask and pending bits, MSI-X capability list/control, MSI-X table BIR/offset, and PBA BIR/offset.
- SATA capability fields: SATA capability revision/identifier, BAR location/offset, IDP index and data registers.
- Extended capability fields: vendor-specific extended capability header and data words, AER uncorrectable/correctable error status/mask/severity fields, AER capability/control fields, header logs, TLP prefix logs, Resizable BAR capability/control for BAR1-BAR6, power budget entries, DPA substate allocation, ACS capability/control, PASID capability/control, ARI capability/control, and RTR data.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor definitions influence executable code only when included by AMDGPU sources that use the constants to construct, mask, or decode hardware register values.

The intended consumer pattern is:

1. A source file includes `nbio_7_11_0_sh_mask.h` together with the matching `nbio_7_11_0_offset.h`.
2. Driver code selects a `regBIF_CFG_DEV2_EPF*_0_*` offset from the offset header.
3. Code applies a field macro through AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift operations.
4. The resulting value is read from or written to NBIO/NBIF PCIe configuration registers through SOC15, PCIE-port, or related register-access paths.

The chunk itself expresses hardware layout, not policy. Ordering rules for PCIe capability programming, error clearing, interrupt setup, link retraining, power management, and reset timing live outside this header.

## State And Data Effects

This header slice defines no mutable in-memory state and performs no I/O. The represented state is hardware state in PCIe endpoint-function configuration space for NBIO device 2, endpoint functions 3 through 6.

State domains encoded by these masks include:

- PCI enumerability and access control through command/status, class/header, BAR, ROM, subsystem, interrupt, and capability-pointer registers.
- Interrupt delivery configuration through MSI and MSI-X enable, message count, address/data, mask, pending, table, and PBA fields.
- Link and device behavior through max payload/read request size, error-reporting enables, FLR initiation, link disable/retrain, ASPM/PM controls, negotiated width/speed, link bandwidth events, and second-generation link controls.
- Power-related state through PM capability/status/control, power budget data, DPA substate capability/status/control/allocation, and RTR reset/DL-up/FLR/D3hot-to-D0 timing values.
- PCIe isolation and address-translation state through ACS source validation, translation blocking, peer-to-peer redirect/egress controls, PASID enable/permission bits, and ARI function-group/next-function metadata.
- Error reporting and diagnostics through AER uncorrectable/correctable status, masks, severity fields, ECRC controls, multiple-header recording, header logs, and TLP prefix logs.

Several represented registers are status, sticky status, write-one-to-clear, self-clearing control, or capability reporting registers in PCIe hardware terms, but this generated mask header does not encode access mode or side-effect semantics. Consumers must obtain those semantics from PCIe rules, AMD hardware documentation, or the surrounding driver code.

## Dependencies

- The direct in-tree include site found for this header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.
- Matching register address and base-index macros are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. This chunk supplies only field positions and masks.
- The macros are designed for AMDGPU register helper conventions that token-paste register and field names, especially `REG_SET_FIELD` and `REG_GET_FIELD` style APIs.
- Hardware access depends on the AMDGPU NBIO/SOC15 register access layer, such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and PCIE-port read/write helpers visible in the including NBIO 7.11 driver.
- The numeric values are an ASIC-specific NBIO 7.11.0 hardware contract. Similar PCIe field names in other NBIO generation headers are not interchangeable unless verified against the matching offset and mask headers.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can silently read or program the wrong PCIe configuration bit.
- Macro spelling is part of the API. Generated helper macros and token-pasting call sites may fail to compile if a register or field token is renamed, even if the numeric value is unchanged.
- EPF prefixes must remain consistent. EPF4, EPF5, and EPF6 blocks are highly repetitive; mixing a mask from one endpoint function with another function's register offset is easy to write and not type-checked.
- The chunk starts and ends mid-register group. Local counts and completeness checks must not assume every visible register has a full shift/mask pair inside this slice.
- PCIe capability fields have standardized meanings and side effects. Incorrect programming of MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power budget, BAR sizing, or link-control fields can cause enumeration failures, interrupt loss, broken isolation, bad power behavior, or link instability.
- Some registers use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every macro represents a narrow field.
- Status and clear bits are not distinguished by type. Read/modify/write code must avoid accidentally clearing AER, MSI pending, link status, or other diagnostic state.
- Resizable BAR and BAR control fields must remain paired with the correct BAR number and endpoint function. Incorrect BAR size/index handling can break PCI resource assignment.
- Manual edits to this file risk divergence from the authoritative generated register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 46753 contain the `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST` register marker and its `CAP_ID__SHIFT` and `CAP_VER__SHIFT` definitions. This chunk starts at `NEXT_PTR__SHIFT`, so that register is only partially visible here.
- Earlier chunks contain the standard PCI, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, and Resizable BAR portions of EPF3. This chunk only covers the EPF3 tail from power-budget/DPA onward.
- Lines after 49214 complete `BIF_CFG_DEV2_EPF6_0_LINK_CNTL` with additional shift fields and all masks, then continue into EPF6 link status, second-generation PCIe capability/control/status, interrupt capabilities, extended capabilities, AER, BAR, power, DPA, ACS, PASID, ARI, RTR, and later address blocks.
- The offset header is needed to map every visible `BIF_CFG_DEV2_EPF*_0_*` register name to an address and base index; this mask-only chunk cannot prove address adjacency or aliasing by itself.
- Runtime users for individual EPF3/EPF4/EPF5/EPF6 PCIe configuration fields are not visible in this chunk. The direct include site establishes availability to NBIO 7.11 code, but per-field programming paths require cross-referencing driver call sites and hardware documentation.


### chunk_0f2b73c6c60d_0021 lines 49215-51647

# Chunk Research: chunk_0f2b73c6c60d_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 49215-51647

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains only preprocessor constants and register-group comments; there are no functions, structs, enums, runtime branches, or direct MMIO accessors in this range.

The exported API surface is the set of `#define` names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants with register offsets defined elsewhere to pack, extract, clear, or test individual NBIO/PCIe fields.

## Register Families Covered

### DEV2 EPF6 PCIe Configuration and Capability Fields

Lines 49215-49929 continue and complete a large `BIF_CFG_DEV2_EPF6_0_*` section. The chunk starts in the middle of `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`, then defines masks and shifts for:

- PCIe link status/control and Link Capabilities 2 registers.
- Device Capabilities/Control/Status 2 fields including completion timeout, ARI forwarding, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix handling, emergency power reduction, and FRS support.
- MSI and MSI-X capability structures: capability IDs, next pointers, message control, address/data payload fields, masks, pending bits, table BIR/offset, and PBA BIR/offset.
- SATA capability and indirect data port fields.
- Vendor-specific extended capability header and scratch fields.
- Advanced Error Reporting fields for uncorrectable/correctable status, mask, severity, ECRC control, first error pointer, and TLP/header logs.
- BAR enhanced capability control for BAR1 through BAR6, including fixed size and resize BAR size fields.
- Power Budgeting, Dynamic Power Allocation, ACS, PASID, ARI, and RTR capability fields.

These definitions model PCIe configuration-space state for device 2, endpoint function 6. The macros do not encode register addresses or access policy; they only describe bit layouts.

### RCC Port Decode Blocks

Lines 49932-50646 define RCC port-decode field layouts for NBIF0 endpoint/downstream/downstream-port blocks for devices 0, 1, and 2.

Common endpoint (`RCC_EP_*`) field groups include:

- Scratch and reserved full-width fields.
- Endpoint PCIe control bits for unsupported-request error reporting, malformed atomic operations, and ignoring LTR-message UR conditions.
- Interrupt enable and status bits for correctable, non-fatal, fatal, user-detected, miscellaneous, and power-state-change conditions.
- RX controls for max payload, traffic class, completion timeout, prefix, PASID, non-PASID UR, and TPH handling.
- Hidden register decode enables for base, Gen2, Gen3, Gen4, and Gen5 registers.
- LTR transmit controls for snooped/non-snooped values, requirements, PM non-D0 message suppression, reset on DL down, flow-control checks for L1, and D-state write-data mode.
- DPA capability/control/substate power allocation fields.
- TX controls for snoop/no-snoop and relaxed-ordering overrides, TPH disable per function, and requester ID bus/device/function composition.
- Error reporting disable and immediate error-message control.

Common downstream (`RCC_DWN_*`) and downstream-port (`RCC_DWNP_*`) field groups include:

- Hardware-init write lock, unsupported-request reporting disable, and LTR-message UR ignore controls.
- Extended-tag override and FLR extend mode controls.
- Immediate PMI disable and AER completion-timeout relaxed-ordering disable controls.
- Hidden register decode enables by PCIe generation.
- Error reporting disable, immediate error-message send, and clear bits for received correctable/non-fatal/fatal error state.
- RX controls for payload, traffic class, completion timeout, short prefix, and RCB FLR timeout behavior.
- Link-control notification disable bits and full-width LTR message information from endpoint.

The device 0 names use a `_DEV0_0_` infix, while device 1 and device 2 names mostly use `_DEV1_` and `_DEV2_` without the extra `_0_`. Consumers must match the exact generated macro names.

### RCC Strap Fields

Lines 50649-50680 cover strap state for:

- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0`: device ID, major/minor/ATI revision, function enable, legacy device type enable, and D1/D2 support for device 0 function 0.
- `RCC_DEV0_EPF5_STRAP4`: atomic 64-bit enable, atomic enable, FLR enable, PME support, interrupt pin, and AUX power support for device 0 function 5.

These are hardware strap/configuration source fields. Driver code should treat them as hardware policy inputs unless surrounding documentation confirms write semantics.

### BIF Reset, Interrupt, D-State, and FLR Control

Lines 50682-51647 define the beginning and most of the `nbio_nbif0_bif_rst_bif_rst_regblk` mask section:

- `HARD_RST_CTRL` controls reset enables for DSPT, endpoint config/private/sticky domains, SDP port reset, SION AON reset, core sticky reset, and core reset.
- `SELF_SOFT_RST` and `SELF_SOFT_RST_2` expose per-instance soft reset bits for DSPT/endpoint domains and GMISP0 SDP port reset.
- `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, and `BIF_RST_MISC_CTRL3` define assorted reset plumbing, dummy-response, reset island, strap-change, interrupt-disable, and reset-throttle fields.
- `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF7_FLR_RST_CTRL`, `DEV1_PF0_FLR_RST_CTRL`, `DEV1_PF1_FLR_RST_CTRL`, and `DEV2_PF0_FLR_RST_CTRL` through the beginning of `DEV2_PF3_FLR_RST_CTRL` define per-function FLR reset behavior.
- `BIF_INST_RESET_INTR_STS` and matching mask register define endpoint link-reset and driver reset interrupt bits.
- `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, and `BIF_PF_DSTATE_INTR_STS` expose status bits for FLR, D3hot-to-D0, PME turn-off, port D-state, and per-function D-state interrupts.
- Matching `*_INTR_MASK` groups define mask bits for the same interrupt domains.
- `BIF_PF_FLR_RST` exposes per-function FLR reset bits for DEV0 PF0-PF7, DEV1 PF0-PF1, and DEV2 PF0-PF6.
- `BIF_DEV0_PF*_DSTATE_VALUE` and `BIF_DEV1_PF*_DSTATE_VALUE` define target D-state, need-D3-to-D0-reset, and acknowledged D-state fields.
- `DEV*_PF*_D3HOTD0_RST_CTRL` groups define per-function D3hot-to-D0 reset enables for config, FLR exception, sticky config, private, and sticky private domains.

`DEV1_PF1_FLR_RST_CTRL` is notably wider than the common PF FLR control layout. It includes VF, soft-PF, VF-to-VF, FLR-twice, and `SOFT_PF_PFCOPY_PRV_EN` controls in addition to the common PF config/private and grace/dummy-response fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow appears only in downstream code that:

1. Reads a register value via a register-address macro from another header.
2. Extracts a field with the corresponding `*_MASK` and `*_SHIFT`.
3. Writes a modified value back, often using read-modify-write helpers.

Because the header is macro-only, correctness depends on consumers pairing the right register-address macro with the right shift/mask macro and preserving reserved or unrelated bits during writes.

## State and Side Effects Represented

Although the header has no side effects by itself, many represented fields are hardware state or hardware control:

- Link status, training, data-link active state, equalization state, DRS messages, and downstream component presence.
- Interrupt enable/status/mask state for PCIe errors, reset events, FLR, D3hot-to-D0, power, and D-state transitions.
- PCIe error status/mask/severity state for AER.
- Power-management and latency-related state for LTR, DPA, PME, D-states, and dynamic power substate allocation.
- Reset controls for hard reset, self soft reset, PF FLR reset, D3hot-to-D0 reset, and per-domain sticky/private/config reset behavior.
- Security/isolation related controls for ACS, PASID, ARI, atomic operations, TPH, IDO, and prefix/PASID error handling.

Writes to reset, interrupt status, error clear, or mask fields can affect device availability, error reporting, and power-state transitions. This chunk does not document write-one-to-clear versus read/write semantics; those semantics must come from the register spec or driver usage.

## Dependencies

Direct compile-time dependencies are minimal:

- The file must be included by C sources or other headers before macro use.
- Register address definitions for the same NBIO 7.11.0 block are expected in companion generated headers, likely the corresponding offset/header file for `nbio_7_11_0`.
- Higher-level bitfield helper macros or inline functions in AMDGPU code are expected to consume these `*_SHIFT` and `*_MASK` constants.

Semantic dependencies include:

- PCIe base and extended capability layout conventions.
- AMD NBIO/NBIF register documentation for access width, read/write permissions, sticky behavior, status-clearing behavior, and reserved-bit requirements.
- Cross-register coordination between status and mask registers, especially `*_INTR_STS` and matching `*_INTR_MASK` definitions.
- Cross-register coordination between reset request/control registers and D-state/FLR status reporting.

## Risks and Footguns

- The chunk begins mid-register at `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`; earlier fields in the same register are outside this chunk. A per-file summary must merge with the previous chunk to reconstruct the complete register field set.
- The chunk ends mid-register at `DEV2_PF3_FLR_RST_CTRL`; masks and later fields for that register continue after this slice.
- Repeated generated layouts across DEV0/DEV1/DEV2 are similar but not identical. Device 0 macro names include `_DEV0_0_` in many RCC groups, while device 1/2 names do not.
- Status, mask, and clear fields use similar names. For example, AER error `STATUS`, `MASK`, and `SEVERITY` groups share bit positions but have different semantics.
- Several field names include `MASK` as part of the hardware field name, producing constants with double `MASK_MASK` suffixes. This is expected generated naming, not a typo.
- Many constants use signed-looking `L` literals and high-bit values such as `0x80000000L`. Consumers should use unsigned register-value types to avoid sign-extension or comparison surprises.
- Full-width fields such as scratch, reserved, header logs, TLP prefix logs, MSI masks, and LTR message info use `0xFFFFFFFFL`; writes to reserved/full-width fields require external confirmation.
- Reset and FLR controls can disrupt PCIe functions. Incorrect writes can reset config/private/sticky domains, suppress or force dummy responses, or change grace-timeout behavior.
- Interrupt status and mask registers are aligned by bit position but not always by device count. Some FLR/D3hot groups cover DEV2 PF0-PF6, while D-state groups include DEV2 PF7.

## Unresolved Cross-Chunk References

- Lines before 49215 contain the start of `BIF_CFG_DEV2_EPF6_0_LINK_CNTL` and likely earlier DEV2 EPF6 PCIe capability definitions.
- Lines after 51647 contain the remainder of `DEV2_PF3_FLR_RST_CTRL` and likely further DEV2 PF reset/D-state definitions.
- Register address macros are not present in this chunk and must be resolved from companion `nbio_7_11_0` register offset headers.
- Runtime users of these macros are outside this header. A merged source-file report should search AMDGPU NBIO and reset code for `BIF_PF_FLR_*`, `DEV*_PF*_FLR_RST_CTRL`, `RCC_EP_*`, and `BIF_CFG_DEV2_EPF6_0_*` references to determine actual read/write ordering and clearing semantics.


### chunk_9c242d1ee5df_0022 lines 51648-54043

# Chunk Research: chunk_9c242d1ee5df_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 51648-54043

## Scope

This chunk is a generated-style AMD NBIO 7.11 register field header segment. It contains only C preprocessor constants: 2,165 `#define` entries, all in `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` form. There are no functions, structs, enums, storage definitions, or executable statements.

The visible source line range begins in the middle of `DEV2_PF3_FLR_RST_CTRL` and ends in the middle of `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`. The chunk also introduces complete address-block sections for `nbio_nbif0_bif_misc_bif_misc_regblk`, `nbio_nbif0_nbif_sion_SIONDEC`, `nbio_nbif0_bif_ras_bif_ras_regblk`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, plus the beginning of `nbio_nbif0_rcc_ep_dev0_BIFDEC1`.

## APIs And Register Families

- Device/function reset and power-state fields:
  - `DEV2_PF3_FLR_RST_CTRL` is partial at the chunk start; only later shift fields and all masks for PF3 FLR reset are visible.
  - `DEV2_PF4_FLR_RST_CTRL` through `DEV2_PF6_FLR_RST_CTRL` define function-level reset controls for device 2 PF4-PF6: PF config enable, FLR exception enable, sticky enable, privilege enable/sticky, grace mode, grace timeout, and DMA/HST dummy response status fields.
  - `BIF_DEV2_PF0_DSTATE_VALUE` through `BIF_DEV2_PF6_DSTATE_VALUE` expose target D-state, D3-to-D0 reset-needed, and acknowledge D-state fields for device 2 PF0-PF6.
  - `DEV2_PF0_D3HOTD0_RST_CTRL` through `DEV2_PF6_D3HOTD0_RST_CTRL` define D3hot-to-D0 reset policy bits, mirroring the PF config/FLR exception/sticky/privilege pattern without FLR grace fields.
  - `BIF_PORT0_DSTATE_VALUE` through `BIF_PORT2_DSTATE_VALUE` expose port target and acknowledge D-state fields.
- BIF miscellaneous and interrupt line configuration:
  - `MISC_SCRATCH` is a full 32-bit scratch field.
  - `INTR_LINE_POLARITY` and `INTR_LINE_ENABLE` pack per-device interrupt polarity/enable bytes for devices 0-2.
  - `OUTSTANDING_VC_ALLOC` packs DMA outstanding virtual-channel allocation fields for VC0-VC7, DMA outstanding threshold, host VC0/VC1 allocation, and host threshold.
  - `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, and `BIFC_MISC_CTRL2` define broad NBIF behavior toggles and status/control fields, including virtual-wire unit-id checks, DMA chain/atomic behavior, host arbiter locks, PCIe capability protection, PME turnoff mode, poison/error-reporting options, GMI/SDP data forcing, request attribute masks, and selected data-error override behavior.
- BME, DMA attribute, PASID, and endpoint-function policy:
  - `BIFC_RCCBIH_BME_ERR_LOG0` and `BIFC_RCCBIH_BME_ERR_LOG1` expose BME-low status and clear bits for device/function combinations: dev0 F0-F7 and dev1 F0-F1 in log0, dev2 F0-F6 in log1.
  - `BIFC_DMA_ATTR_OVERRIDE_DEV{0,1,2}_F{0_F1,2_F3,4_F5,6_F7}` repeat a two-function packed layout for IDO posted/non-posted override, block level for IDO, relaxed ordering override, SNR override, and non-IDO block level.
  - `BIFC_DMA_ATTR_CNTL2_DEV0` through `BIFC_DMA_ATTR_CNTL2_DEV2` provide per-function `BLKLVL_BYPASS_PCIE_IDO_CONTROL` bits at four-bit spacing.
  - `BME_DUMMY_CNTL_0` covers BME dummy response statuses for dev0 F0-F7 and dev1 F0-F7; `BME_DUMMY_CNTL_1` covers dev2 F0-F7.
  - `BIFC_PASID_CHECK_DIS` defines per-function PASID check-disable bits for dev0 F0-F7, dev1 F0-F1, and dev2 F0-F6. `BIFC_PASID_STS`, `BIF_PASID_ERR_CLR`, and adjacent `BIF_PASID_ERR_LOG`/`BIF_DMA_MP4_ERR_LOG` comments indicate PASID status/error handling, though the latter two have no fields in this chunk.
- Link, GSI, SDP, ATHUB, and arbitration controls:
  - `BIFC_LC_TIMER_CTRL` defines ASPM idle and L1-exit timer scale halves.
  - `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, and `BIFC_GSI_CNTL` expose credit allocation, ECRC/UR override, NTB ADSC push disable, slave arbitration mode, request/response arbitration modes, completion interleaving, unsupported-request causes, SMN parity/burst/split settings, and HDP uplimit counters.
  - `BIFC_SDP_CNTL_0`, `BIFC_SDP_CNTL_1`, and `BIFC_SDP_CNTL_2` define SDP disconnect hysteresis, disconnect disables, wake/urgent behavior, non-L0 restrictions, atomic stall behavior, and high hysteresis nibbles.
  - `BIFC_ATHUB_ACT_CNTL` defines ATHUB response status type, data-error response status type, request/drop/flush policy bits, and SST post-processing request drop enable.
  - `BIFC_HRP_SDP_*_POOLCRED_ALLOC`, `BIFC_GMI_SDP_*_POOLCRED_ALLOC`, and `BIFC_GMI_SST_*_POOLCRED_ALLOC` define VC0-VC7 pool-credit allocation fields for HRP, GMI SDP, and GMI SST request/data/read-response/write-response paths.
- Performance, power gating, clock gating, and low-power state controls:
  - `BIFC_PERF_CNTL_0` and `BIFC_PERF_CNTL_1` define MMIO and DMA performance counter enables, resets, and select fields. `BIFC_PERF_CNT_*_L32BIT` and `BIFC_PERF_CNT_*_H16BIT` expose low and high counter value pieces.
  - `NBIF_PERF_COM_COUNT_ENABLE`, `NBIF_BX_PERF_CNT_FSM`, and `NBIF_COM_COUNT_VALUE` expose common counter enable/start mode, realtime output selection, reset-delay FSM, done status, and a full 32-bit count value.
  - `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK` define NBIF power-gating hysteresis/enables, idle hysteresis, D3-only and clock-permission policy, deep-sleep allow/exit override, reference-clock timing, medium-grain clock gating, LCLK clock-gating disables, and deep-sleep timer control.
  - `BIFC_Z10_CTRL0`, `BIFC_Z10_CTRL1`, and `BIFC_Z10_STATUS` define Z10 idle masks, fence acknowledge behavior, timeout, deep-sleep allow in power-gating, and full status reporting.
  - `BIFC_EARLY_WAKEUP_CNTL`, `NBIF_PWRBRK_REQUEST`, `OBFF_EMU_CFG`, and `DISCON_HYSTERESIS_HEAD_CTRL` expose smaller wake, power-break, OBFF emulation, and disconnect-hysteresis controls.
- SMN master and endpoint controls:
  - `SMN_MST_CNTL0` and `SMN_MST_CNTL1` define upstream and downstream SMN arbiter mode, zero-byte-enable read/write enable, post-mask enable, multi-transaction-ID disable, and error-response data behavior.
  - `SMN_MST_EP_CNTL1` through `SMN_MST_EP_CNTL5` repeat per-endpoint/per-function bitmaps across dev0 PF0-PF7, dev1 PF0-PF7, and dev2 PF0-PF7 for SMN post-mask enable, multi-transaction-ID disable, zero-byte-enable write/read enable, and error-response data disable.
- Virtual-wire, SHUB timeout, endpoint pending, and interrupt urgency controls:
  - `NBIF_SDP_VWR_VCHG_DIS_CTRL`, `NBIF_SDP_VWR_VCHG_RST_CTRL0`, `NBIF_SDP_VWR_VCHG_RST_CTRL1`, and `NBIF_SDP_VWR_VCHG_TRIG` define virtual-wire voltage-change disable, reset override enable/value, and trigger bits for endpoint functions F0-F7 plus SWDS P0.
  - `NBIF_VWIRE_CTRL` defines SMN/SDP virtual-wire reset delay, posted mode, and block level.
  - `NBIF_SHUB_TODET_*` registers define SHUB timeout detector enable, timer unit, timeout count, client SLVERR enables, client status, and sync-flood enables across primary and secondary 32-bit masks.
  - `EP0_INTR_URGENT_CAP`, `EP1_INTR_URGENT_CAP`, `EP2_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK` provide endpoint/function urgent capability and pending-block masks.
  - `BIF_SELFRING_BUFFER_VID` and `BIF_SELFRING_VECTOR_CNTL` define doorbell-monitor/RAS interrupt client IDs and vector control fields.
  - `NBIF_INTX_DSTATE_MISC_CNTL` and `NBIF_PENDING_MISC_CNTL` define INTx D-state check/deassert policy and pending miscellaneous controls.
- SION block:
  - `SION_CL0_*`, `SION_CL1_*`, and `SION_CL2_*` repeat full 64-bit split registers for read-response, write-response, and request burst target/time-slot values, plus request/data/read-response/write-response pool-credit allocations. Each 64-bit logical value is represented as `REG0` low 32 bits and `REG1` high 32 bits with full `0xFFFFFFFFL` masks.
  - `SION_CNTL_REG0` provides twenty clock-gating soft override bits for two LCLK control groups, and `SION_CNTL_REG1` defines livelock watchdog threshold and clock-gating off hysteresis bytes.
- RAS block:
  - `BIFL_RAS_CENTRAL_CNTL` and `BIFL_RAS_CENTRAL_STATUS` define central RAS controller event/interrupt/link-disable policy and status bits for L2C/C2L egress stalls, error events, controller receives, and link-disable receives.
  - `BIFL_RAS_LEAF0_CTRL` through `BIFL_RAS_LEAF2_CTRL` repeat identical per-leaf enable fields for error detection, poison/parity/recoverable event propagation, stall generation, debug injection, and RAS interrupt enable.
  - `BIFL_RAS_LEAF0_STATUS` through `BIFL_RAS_LEAF2_STATUS` repeat per-leaf receive/detect/generation/propagation/stall status fields.
  - `BIFL_IOHUB_RAS_IH_CNTL` and `BIFL_RAS_VWR_FROM_IOHUB` define IOHUB RAS IH interrupt enable and virtual-wire interrupt trigger bits.
- RCC downstream/downstream-port/endpoint PCIe controls:
  - `RCC_DWN_DEV0_1_DN_PCIE_RESERVED`, `RCC_DWN_DEV0_1_DN_PCIE_SCRATCH`, `RCC_DWN_DEV0_1_DN_PCIE_CNTL`, `RCC_DWN_DEV0_1_DN_PCIE_CONFIG_CNTL`, `RCC_DWN_DEV0_1_DN_PCIE_RX_CNTL2`, `RCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL`, and `RCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL` expose downstream reserved/scratch fields, hwinit write lock, unsupported-request reporting control, LTR-message handling, extended-tag override, FLR extend mode, PMI/completion-timeout policy, and hidden-register decode enables for PCIe Gen2-Gen5.
  - `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL`, `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, `RCC_DWNP_DEV0_1_PCIE_LC_CNTL2`, and `RCC_DWNP_DEV0_1_LTR_MSG_INFO_FROM_EP` define downstream-port error reporting/clears, receive-error ignore/timeout controls, link-change notification disables, and full LTR message info from endpoint.
  - `RCC_EP_DEV0_1_EP_PCIE_SCRATCH`, `RCC_EP_DEV0_1_EP_PCIE_CNTL`, and `RCC_EP_DEV0_1_EP_PCIE_INT_CNTL` begin endpoint device 0 function/port 1 controls: scratch, unsupported-request reporting disable, malformed atomic-ops control, LTR-message UR handling, and interrupt enables for correctable/non-fatal/fatal/user/misc/power-state changes.
  - `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` starts at the end of the chunk. It defines status shifts for the same interrupt classes plus power-state-change F0, but only the first three masks are visible before the line range ends.

## Control Flow

There is no runtime control flow. The implicit flow is compile-time macro substitution by AMDGPU/NBIO register access code. Consumers use the `*_MASK` and `*__SHIFT` pairs to construct read-modify-write operations, field extraction, interrupt/status checks, and write-one-clear style updates where the hardware register semantics require them.

The file order is hardware-register order, not algorithmic order. Repeated families use fixed packing patterns: per-function single-bit maps often assign dev0 to bits 0-7, dev1 to bits 8-15, and dev2 to bits 16-23; two-bit or four-bit per-function fields use a similar stride. SION 64-bit values are represented as two adjacent 32-bit registers.

## State Model

The chunk describes hardware state addressable through NBIO register fields, not software-owned state. The state categories visible here include:

- Reset and power state for device 2 physical functions and NBIF ports, including FLR grace behavior and D3hot-to-D0 reset policy.
- Interrupt line polarity/enable, urgent interrupt capabilities, endpoint pending blocking, INTx D-state policy, and RAS/IH interrupt routing.
- DMA and host traffic control state: outstanding VC allocation, DMA attribute overrides, BME dummy responses, BME-low logs/clears, IDO/RO/SNR behavior, PASID check disable/status/error clear, and PCIe function/BDF override fields.
- Link, GSI, SDP, ATHUB, SMN, SION, and GMI/SST arbitration/credit state, including request/response VC allocation, disconnect hysteresis, and timeout detector state.
- Power-management state for NBIF power gating, slave idle hysteresis, MGCG/LCLK deep sleep, Z10 idleness/fencing/status, OBFF/wake behavior, and endpoint voltage-change virtual wires.
- Reliability and serviceability state for central/leaf RAS event detection, stall propagation, poison/parity/recoverable-event handling, debug injection enables, and event/status capture.
- RCC PCIe state for downstream, downstream-port, and endpoint control paths: hidden register decode, FLR extension, LTR/PMI handling, receive-error suppression, error-reporting clears, and endpoint interrupt enables/status.

The header does not encode access direction, reset values, volatility, lock ordering, write-one-clear behavior, or register address offsets. Those semantics must come from the matching address header, generated register tables, hardware documentation, or consumer code.

## Dependencies

- This chunk is useful only with the companion NBIO 7.11 address/offset header, likely `nbio_7_11_0_offset.h`, and with AMDGPU register helper macros that expect `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
- It depends on surrounding chunks of the same header for complete register families. The start of `DEV2_PF3_FLR_RST_CTRL` and the remaining `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` masks are outside this line range.
- Runtime consumers likely live under AMDGPU NBIO, PCIe, virtualization/SR-IOV, RAS, power-management, and register-dump code. This chunk itself provides no include guards, inclusion ordering, or type checking beyond being part of the larger header.
- Hardware semantics are external. Fields named `*_CLR`, `*_STATUS`, `*_STS`, `*_EN`, `*_DIS`, and `*_MASK` may have different read/write behavior even though they all appear as plain numeric constants.
- Several fields share names that end in `_MASK`, producing macro names such as `BIFC_MISC_CTRL1__GMI_RDSIZED_REQATTR_MASK_MASK`, `NBIF_PG_MISC_CTRL__NBIF_PG_PCIE_NBIF_LD_MASK_MASK`, and `BIFC_Z10_CTRL0__BIFC_Z10_IDLE_MASK_MASK`. Consumers and tooling must distinguish the field name from the generated macro suffix.

## Risks

- Incorrect bit positions or masks would silently corrupt MMIO programming. The densest risk areas are repeated packed per-function fields, `BIFC_DMA_ATTR_OVERRIDE_*`, `BME_DUMMY_CNTL_*`, `SMN_MST_EP_CNTL*`, `EP_PEND_BLOCK_MSK`, and the SION credit/burst/timeslot registers.
- The chunk contains many visually repetitive generated blocks across devices, functions, virtual channels, and leaves. A generator or merge error could compile cleanly while changing the wrong device/function bit.
- Status and clear fields are indistinguishable at the C preprocessor level. For example, BME error clear bits, PASID error clear bits, RAS status bits, and RCC error clear bits need hardware-specific handling in consumers.
- Reserved/comment-only registers such as `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL` have no field macros in this line range. Tooling that expects every comment header to have macros may misclassify them.
- Full-width `0xFFFFFFFFL` masks and high-bit masks such as `0x80000000L` use an `L` suffix. Depending on compiler model and expression context, consumers should keep register values in unsigned 32-bit types to avoid sign-extension surprises in ad hoc code.
- The range begins and ends mid-family. A chunk-local analysis cannot prove completeness for `DEV2_PF3_FLR_RST_CTRL` or `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`.

## Unresolved Cross-Chunk References

- The preceding chunk should contain the first `DEV2_PF3_FLR_RST_CTRL` shift macros (`PF_CFG_EN`, `PF_CFG_FLR_EXC_EN`, `PF_CFG_STICKY_EN`, `PF_PRV_EN`, `PF_PRV_STICKY_EN`, and `FLR_GRACE_MODE/TIMEOUT`) before the visible `FLR_DMA_DUMMY_RSPSTS` and `FLR_HST_DUMMY_RSPSTS` fields.
- Earlier lines likely contain device 0, device 1, and device 2 PF0-PF2 FLR/D-state/D3hot-D0 reset families that mirror the visible device 2 PF3-PF6/PF0-PF6 definitions.
- Later chunks should contain the remaining `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` masks for user-detected, misc, power-state-change, and power-state-change F0 status, followed by endpoint RX, bus, config, LTR, and DPA fields hinted immediately after this range.
- The comment-only `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL` entries need neighboring address headers or later generated artifacts to determine whether they are intentionally fieldless registers or generation omissions.
- File-level synthesis should reconcile these masks with the matching address definitions and actual AMDGPU consumers to distinguish active driver ABI from generated-but-unused hardware definitions.


### chunk_6813a8024a50_0023 lines 54044-56584

# Chunk Research: chunk_6813a8024a50_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 54044-56584

## Scope

This chunk is a middle slice of the generated NBIO 7.11.0 shift/mask header. It is data-only C preprocessor content: register comments followed by `#define` constants for bitfield shifts and masks. There are no functions, structs, enums, inline helpers, or executable statements.

The chunk begins mid-register with mask-only definitions for `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`; the matching shift definitions are before line 54044. It then covers the tail of `RCC_EP_DEV0_1` endpoint PCIe fields, BIF/BX instance 0 and instance 1 SYSDEC/BIFDEC/PF/VF register fields, RCC downstream and endpoint device 2 fields, RCC strap and EPF0 fields, GDC0 doorbell fields, and the start of GDC1 doorbell fields. It ends mid-register in `GDC1_S2A_MISC_CNTL`; the remaining masks for that register continue after line 56584.

## APIs And Data Defined

- The public API surface is the generated macro namespace for NBIO register fields. Consumers combine these `__SHIFT` and `_MASK` constants with matching register offsets from `nbio_7_11_0_offset.h`.
- The range contains 2,109 `#define` lines: 1,058 `__SHIFT` definitions and 1,055 `_MASK` definitions, plus several register comments with no visible field macros inside this slice.
- Common full-register fields use shift `0x0` and mask `0xFFFFFFFFL`, for example PCIE index/data registers, scratch registers, mailbox data words, CAM completion values, and config memory size.
- PCIe endpoint and downstream-port fields cover error reporting, interrupt enables/status bits, LTR messaging, DPA capability/control/substate power allocation, PME service timing, requester ID, RX ignore controls, TPH disable, and hidden-register decode controls.
- `BIF_BX0_*` and `BIF_BX1_*` SYSDEC groups define PCIE indirect index/data pairs, SBIOS and BIOS scratch registers, RLC/VCE/UVD interrupt control bits, and GFX MMIO register CAM address/remap/control/completion fields.
- `BIF_BX_PF0_*` and `BIF_BX_PF1_*` PF/VF groups define MM and RSMU indirect access fields, BME status, doorbell self-ring GPA aperture base/control fields, HDP coherency flush/invalidate controls, GPU HDP flush request/done bitmaps, PF transaction pending bits, address-LUT bypass, mailbox message buffers, mailbox interrupt/control, and VMHV mailbox fields.
- `BIF_BX0_*` and `BIF_BX1_*` BIFDEC1 groups define BIF control state: MM indirect access disable, bus/HDP/VGA coherency controls, scratch/reset/interrupt controls, clock request and pad controls, feature controls, doorbell interrupt/control, FB enable, BACO timers, memory type, NBIF GFX address LUTs, GFX reset, remap flush controls, BIF ring-buffer pointers/base/writeback address, mailbox index, GPUIOV config size, and PERST/PX/REFCLK/CLKREQ/PWRBRK pad controls.
- RCC strap groups define device ID, revision IDs, function enable, legacy device type, and D1/D2 support bits for `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0` and `RCC_STRAP2_RCC_DEV0_EPF0_STRAP0`.
- GDC0 and GDC1 groups define A2S FIFO arbitration fields, NBIF GFX doorbell status, per-engine doorbell ranges for SDMA0-5, IH, VCN0/1, RLC, CSDMA, and VPE, ATDMA arbitration/weight fields, doorbell fence enables, and S2A miscellaneous doorbell 64-bit support and arbitration controls. VCN0/1 ranges include a `NEED_DEDUCT` bit; CSDMA uses a wider size mask (`0x00FF0000L`) than most other GDC doorbell ranges.

## Control Flow

There is no runtime control flow in this chunk. The effective consuming flow is compile-time and register-access driven:

1. NBIO-related code includes `nbio_7_11_0_offset.h` and this `nbio_7_11_0_sh_mask.h`.
2. Register helper macros paste symbolic register and field names into `regFIELD`, `FIELD__SHIFT`, and `FIELD_MASK` style constants.
3. Code reads, writes, or updates the MMIO register selected by the offset header, using the shift/mask constants in this chunk to isolate or place bitfields.
4. Hardware state then changes in NBIO, BIF/BX, RCC, PF/VF, HDP, mailbox, doorbell, and GDC blocks.

The chunk can therefore affect driver behavior only through generated constants. Incorrect values would not create a C branch, but they would make later MMIO updates touch the wrong bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- State represented by these fields includes PCIe endpoint/downstream error handling, interrupt routing/status, LTR/DPA power-management policy, hidden register decode enables, PME timing, requester ID fields, RX error-ignore policy, and TPH enablement.
- BIF/BX state includes PCIe indirect access, firmware scratch storage, interrupt controls, GFX MMIO CAM remapping, reset controls, clock/pad settings, BACO exit timing, memory type selection, address LUT configuration, and BIF ring-buffer producer/consumer pointers.
- PF/VF state includes doorbell aperture programming, HDP cache flush/invalidate requests and completions, transaction-pending status, PF mailbox transport/receive buffers, interrupt status/acknowledge bits, and VMHV mailbox flags.
- GDC state includes doorbell routing ranges, doorbell fence enablement per engine, 64-bit doorbell support-disable bits, and arbitration weights/modes for A2S, ATDMA, and S2A paths.
- Many repeated fields are instance-specific. `BIF_BX0_*` and `BIF_BX1_*`, `BIF_BX_PF0_*` and `BIF_BX_PF1_*`, and `GDC0_*` and `GDC1_*` generally share field shapes but refer to different hardware instances.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header with `nbio_7_11_0_offset.h` and is the most direct NBIO 7.11 consumer in the visible tree.
- Display resource files for DCN 3.5/3.5.1 include the matching offset header, so shared NBIO register names may be part of display-facing resource tables even when the shift/mask header is consumed through lower-level NBIO code.
- Register address selection depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`; this chunk only supplies bit positions and masks.
- Register read/write/update semantics depend on AMDGPU MMIO helpers and macro layers outside this header. The generated constants are not self-sufficient without those helpers and the NBIO base-address tables.
- The macro naming convention is part of the API: token-pasting consumers depend on exact register prefixes, field names, `__SHIFT`, and `_MASK` suffixes.

## Risks And Invariants

- Generated register-map fidelity is the main invariant. Changing a single mask or shift can silently program the wrong hardware bit while still compiling cleanly.
- Shift/mask pairs must remain consistent. For most fields the mask equals the field width shifted by `__SHIFT`; examples include one-bit controls, 8-bit scratch/range/priority fields, and wider packed revision or size fields.
- The requested chunk has intentional boundary mismatches: it starts with mask-only `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` fields whose shifts are in the previous chunk, and it ends before the remaining `GDC1_S2A_MISC_CNTL` masks. Pair-check scripts must account for adjacent chunks.
- Some register comments have no visible field macros in this range, such as `RCC_EP_DEV0_1_EP_PCIE_LC_SPEED_CNTL`, `BIF_BX_PF0_BIF_ATOMIC_ERR_LOG`, and `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`. That may be intentional generated output rather than a missing implementation.
- Repeated instance groups are similar but not always interchangeable. For example PF0/PF1 and BIF_BX0/BIF_BX1 groups mirror each other, while RCC endpoint device numbering around DPA substate allocation uses mixed `DEV0_1` and `DEV0_2` prefixes that must not be normalized by hand.
- Doorbell range fields are regular but not identical: VCN ranges add `NEED_DEDUCT`, and CSDMA size uses a wider mask than the other GDC doorbell ranges. A mechanical refactor assuming all ranges have the same width would be wrong.
- Full-width `0xFFFFFFFFL` masks are intentional for data/index/scratch/mailbox registers. Static analysis should not treat them as suspicious just because they cover all bits.
- Numeric constants use an `L` suffix and generated uppercase hexadecimal style. Consumers may not care about formatting, but preserving it minimizes churn in generated headers.

## Unresolved Cross-Chunk References

- The previous chunk contains the missing `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS__*_SHIFT` definitions that correspond to the first four mask lines in this range.
- The next chunk contains the remaining `GDC1_S2A_MISC_CNTL` masks for fields whose shifts are visible at lines 56566-56580.
- The rest of `nbio_7_11_0_sh_mask.h` contains later NBIO field definitions and the closing include guard; this range is not a standalone header.
- Field semantics beyond names and bit positions require the ASIC register specification or the generated source database; this chunk does not explain hardware side effects such as write-one-to-clear, sticky status, or reset values.
- Absolute MMIO addresses require `nbio_7_11_0_offset.h` and the NBIO base-address data used by AMDGPU register helpers.
- The code paths that program these fields, including initialization, reset, doorbell setup, HDP flush, mailbox, BACO, and PCIe error/power-management flows, are outside this chunk.


### chunk_f8133e0c9431_0024 lines 56585-57899

# Chunk Research: chunk_f8133e0c9431_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 56585-57899

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header segment. It contains only C preprocessor constants and address-block/register comments. There are no functions, types, variables, branches, loops, or executable statements in this range.

The range starts in the middle of `GDC1_S2A_MISC_CNTL`, covers BIF/RCC/PCIe/GDC bitfield definitions for the `BIF_BX2`, `RCC_*_DEV0_3`, `BIF_BX_PF2`, `RCC_DEV0_EPF0_1`, and `GDC2` families, and ends after the complete visible `GDC2_BIF_DOORBELL_FENCE_CNTL` masks. The next line outside the range is only the file-closing `#endif`.

## APIs And Data Defined

The exported API is a generated macro namespace for register field packing:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask.

This slice defines 1,083 `#define` constants under 199 visible register comments. The visible address blocks are:

- `nbio_nbif0_bif_bx_SYSDEC`: `BIF_BX2_*` PCIe indexed access/data registers, SBIOS/BIOS scratch dwords, RLC/VCE/UVD interrupt-control fields, and GFX MMIOREG CAM address/remap/completion fields.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1` and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus fields, hidden-register decode enables, error-reporting control, RX ignore flags, link-control notification disables, and LTR message info.
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint PCIe scratch/control, interrupt enable/status, RX/bus/config controls, LTR transmit controls, DPA capability/status/control and substate power allocation fields, PME, TX requester/override controls, error controls, RX controls, and link-speed placeholders.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF2 MM indexed register access fields (`MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`).
- `nbio_nbif0_bif_bx_BIFDEC1`: BIF indirect access, bus control, reset, interrupt, CLKREQ pad, feature, doorbell, framebuffer, transaction-pending, BACO, memory-type, address-LUT, reset-status, HDP flush remap, ring-buffer, mailbox-index, GPUIOV size, and pad-control field definitions.
- `nbio_nbif0_rcc_strap_BIFDEC1`: device/function strap fields for device id, revision ids, function enable, legacy type enable, and D-state support.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF2 BME status, self-ring GPA doorbell aperture, HDP coherency flush controls, GPU HDP flush/invalidate request and done bitmaps, transaction-pending bits, LUT bypass, mailbox buffers/control/interrupts, and VMHV mailbox fields.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 doorbell aperture enable and config memsize fields.
- `nbio_nbif0_gdc_GDCDEC`: GDC2 A2S FIFO arbitration, GFX doorbell status, doorbell ranges for SDMA/IH/VCN/RLC/CSDMA/VPE engines, ATDMA arbitration/weights, and doorbell fence enable fields.

Common layouts recur across the chunk: full 32-bit dword fields use `0xFFFFFFFFL`, one-bit controls/status use bit masks at their shift positions, address fields often start at bit 2 to preserve alignment, and repeated engine bitmaps map `CP0` through `CP9`, `SDMA0/1`, and `RSVD_ENG0` through `RSVD_ENG19` onto all 32 bits.

## Control Flow

There is no software control flow in this chunk. The only ordering is the generated register database order: address-block comments, register comments, shift macros, then mask macros.

The implied runtime use is external to this file:

1. Driver code selects a concrete NBIO 7.11.0 register offset from the companion offset/address header.
2. AMDGPU register helper macros combine the offset with these shift and mask constants to read, compose, or update individual fields.
3. Hardware programming code uses these constants while configuring PCIe/BIF decode, interrupts, doorbells, BACO, ring-buffer state, HDP flush/invalidate requests, mailbox handshakes, address LUTs, pad controls, and GDC2 doorbell routing/fencing.

Several register families imply ordered hardware protocols, but those protocols are not implemented here: indexed MMIO access pairs require index/data sequencing; interrupt status/clear/disable fields require status handling by caller code; BACO and reset fields require power/reset sequencing; HDP flush request/done bitmaps require request then poll/observe done; mailbox fields require valid/ack handshakes.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond defining preprocessor symbols.

When consumed by register access code, the constants describe mutable hardware state:

- PCIe/BIF state: config decode enables, link/error/RX controls, LTR/DPA/PME fields, interrupt enables/status bits, bus-master/error state, requester IDs, and link-control notification behavior.
- Scratch and indexed-access state: SBIOS/BIOS scratch dwords, PCIe index/data windows, PF2 MM index/data windows, and mailbox index fields.
- Address translation and aperture state: GFX MMIO CAM/remap entries, NBIF GFX address LUT enable/mode/entries/bypass, self-ring GPA doorbell aperture base/size/mode, framebuffer read/write enable, and config memsize.
- Doorbell state: BIF doorbell controls, monitor/interrupt status/clear/disable bits, per-engine GDC2 doorbell ranges, doorbell aperture enable, doorbell sent status, 64-bit doorbell support disable bits inherited from the previous GDC1 register, and doorbell fence enables.
- Power/reset/low-power state: BIF reset controls, BACO enable/power-off/auto-exit/timers/mode fields, CLKREQ/PERST/PX/REFPADKIN/PWRBRK pad controls, and GFX reset finish indication.
- HDP coherency and flush state: coherency flush address controls plus PF2 GPU HDP flush-only, invalidate-only, flush request, and flush-done engine bitmaps.
- Ring-buffer and mailbox state: BIF ring-buffer enable/size/writeback/read/write pointer fields, PF2 mailbox transmit/receive dwords, valid/ack bits, mailbox interrupt enables, and VMHV compact mailbox data/valid/ack bits.

The header does not encode access permissions, reset values, legal enum values, polling requirements, or write-one-to-clear semantics. Status-looking fields such as `*_STATUS`, `*_DONE`, `*_PENDING`, `*_CURRENT`, or `*_SENT` should be validated against hardware documentation or call-site conventions before treating them as writable controls.

## Dependencies

This `_sh_mask` header segment depends on the corresponding NBIO 7.11.0 register offset/address definitions, especially:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

Runtime users depend on AMDGPU register access helpers and generated register tables that pair register addresses with these field names. Semantic interpretation depends on the NBIO 7.11.0 hardware register database and surrounding AMDGPU code that knows when fields are safe to write, poll, clear, or preserve.

Neighboring chunks are needed because the requested range begins inside a register definition and this file is generated as one large contiguous macro namespace.

## Risks And Invariants

- The chunk begins at mask definitions for `GDC1_S2A_MISC_CNTL`; its shift definitions and register comment are in the previous chunk. A comment-only inventory would miss that partial register.
- Some register comments have no visible macros in this range, such as `RCC_DWNP_DEV0_3_PCIE_LC_SPEED_CNTL` and `BIF_BX_PF2_BIF_ATOMIC_ERR_LOG`. They are generated placeholders or registers with no exposed fields in this header segment, not executable omissions.
- Repetition is intentional across BIOS scratch registers, DPA substate allocation registers, NBIF address LUT entries, HDP engine bitmaps, mailbox dwords, and GDC2 doorbell ranges. Instance numbers and engine names must not be collapsed without checking hardware identity.
- Shift/mask pairing is precision-sensitive. Mixing a `BIF_BX2` field with `BIF_BX_PF2`, `RCC_DWN`, `RCC_DWNP`, `RCC_EP`, or `GDC2` names can compile but target unrelated bits.
- Reserved engine fields in HDP bitmaps consume real bits. Consumers should preserve or set them only according to the hardware protocol for the affected flush/invalidate operation.
- Full-register masks and high-bit masks are `L`-suffixed constants such as `0xFFFFFFFFL` and `0x80000000L`; callers should treat them as unsigned register bit patterns and avoid signed arithmetic assumptions.
- Read/modify/write users must preserve reserved bits and unrelated fields. This header provides bit positions only, not safe write masks for whole registers.
- Reset, BACO, doorbell, interrupt-clear, HDP flush, and mailbox handshake fields can have hardware-visible side effects when written by external code; safe ordering is outside this chunk.

## Unresolved Cross-Chunk References

- The previous chunk is required for the complete `GDC1_S2A_MISC_CNTL` definition, including its register comment and all visible shift macros before the masks at lines 56585-56595.
- The companion `nbio_7_11_0_offset.h` file is required to map these field definitions to concrete register addresses.
- Driver source outside this header is required to identify active NBIO 7.11.0 call sites, helper macros, access width, polling loops, and which fields are status, clear-on-write, read-only, or latched controls.
- Hardware documentation or the original generated register database is required to verify reset values, legal field encodings, reserved-bit handling, and safe programming order for PCIe error handling, BACO, doorbells, HDP flush/invalidate, mailbox handshakes, and GDC2 doorbell fencing.

