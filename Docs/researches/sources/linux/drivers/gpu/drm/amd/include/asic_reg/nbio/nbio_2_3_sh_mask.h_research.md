# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_26cf168b1dc0_0001: lines 1-2541
- chunk_31ed2d718dcb_0002: lines 2542-4962
- chunk_b58153730513_0003: lines 4963-7405
- chunk_54a4c1ed01af_0004: lines 7406-9850
- chunk_5f250268d8e8_0005: lines 9851-12326
- chunk_d58d62aacd5b_0006: lines 12327-14797
- chunk_c73d46a4c1e9_0007: lines 14798-17178
- chunk_a19209164598_0008: lines 17179-19557
- chunk_733a42effdf2_0009: lines 19558-21962
- chunk_615d19c06f88_0010: lines 21963-24411
- chunk_93d8fb20fafe_0011: lines 24412-26862
- chunk_a578527ae49e_0012: lines 26863-29353
- chunk_06030e3b0843_0013: lines 29354-31785
- chunk_5eafa08a286f_0014: lines 31786-34220
- chunk_48b2d3810097_0015: lines 34221-36651
- chunk_ea7caaebd060_0016: lines 36652-39082
- chunk_08064d4f30ee_0017: lines 39083-41512
- chunk_26ad6b02149f_0018: lines 41513-43940
- chunk_8179f024d232_0019: lines 43941-46373
- chunk_5a20b12786ab_0020: lines 46374-48800
- chunk_db51888f73e0_0021: lines 48801-51472
- chunk_7b7e5562cce5_0022: lines 51473-54219
- chunk_32e6414a4bc7_0023: lines 54220-56637
- chunk_bae7dfcb262f_0024: lines 56638-59061
- chunk_bf9fc9e7110e_0025: lines 59062-61496
- chunk_782bff87d35a_0026: lines 61497-63918
- chunk_3b98518dfebe_0027: lines 63919-66351
- chunk_74175e0542e8_0028: lines 66352-68770
- chunk_d8f059aa95db_0029: lines 68771-71199
- chunk_7d226f4ab849_0030: lines 71200-73620
- chunk_2faaa7b4dff4_0031: lines 73621-76046
- chunk_342e1dbb2ec1_0032: lines 76047-78469
- chunk_b020f360c885_0033: lines 78470-81022
- chunk_2ec30f793fb9_0034: lines 81023-83647
- chunk_4ccf26f7f9f1_0035: lines 83648-86286
- chunk_94cfd7628cdb_0036: lines 86287-88769
- chunk_3d6434972345_0037: lines 88770-91207
- chunk_ba81ad2cad73_0038: lines 91208-93650
- chunk_e6d583d79cbc_0039: lines 93651-96087
- chunk_b5f4f645fd2f_0040: lines 96088-98566
- chunk_1918dd239f56_0041: lines 98567-101016
- chunk_ab5bbf434aa9_0042: lines 101017-103437
- chunk_220d5829b298_0043: lines 103438-105872
- chunk_228d81adf670_0044: lines 105873-108292
- chunk_9ff93b534da1_0045: lines 108293-110724
- chunk_69bcac118fcb_0046: lines 110725-113144
- chunk_6f7b68ce64fe_0047: lines 113145-115572
- chunk_98670d76f188_0048: lines 115573-117994
- chunk_be4f0e35d48f_0049: lines 117995-120339

## Synthesized Findings

### chunk_26cf168b1dc0_0001 lines 1-2541

# Chunk Research: chunk_26cf168b1dc0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 1-2541

## Scope

This chunk is the opening slice of the generated AMD NBIO 2.3 register shift/mask header. It starts with the AMD MIT-style license and opens the `_nbio_2_3_SH_MASK_HEADER` include guard, then defines bitfield `__SHIFT` and `_MASK` macros for early NBIO, BIF, RCC, GDC, MSI-X, and PCIe SWUS configuration registers.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. It defines 2,138 `#define` lines across 14 visible `addressBlock` sections. The requested range ends in the middle of the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` field list: shifts and the first five masks are visible through `VGA_DEC_MASK`, while the remaining masks start on line 2542 and are outside this chunk.

## APIs And Data Defined

- The public API surface is a generated set of macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros give the field's low bit position, usually as a hex literal such as `0x0`, `0x8`, or `0x1f`.
- `_MASK` macros give the field mask after shifting, commonly as `0x...L`; narrow PCI configuration fields sometimes use 8-bit or 16-bit masks such as `0xFFL` or `0xFFFFL`.
- The file does not define register offsets. Consumers pair this header with the matching NBIO offset header and MMIO/SMN/PCI config access helpers.

Major visible register groups are:

- Indexed access and scratch spaces: `BIF_BX_PF_MM_INDEX`, `BIF_BX_PF_MM_DATA`, `BIF_BX_PF_MM_INDEX_HI`, `SYSHUB_INDEX*_OVLP`, `PCIE_INDEX*`, `PCIE_DATA*`, `SBIOS_SCRATCH_*`, and `BIOS_SCRATCH_*`.
- Interrupt-control and remap bits for RLC, VCE, UVD, GFX MMIO CAM windows, and SYSHUB indexed/data access.
- RCC strap registers: `RCC_BIF_STRAP0` through `RCC_BIF_STRAP6`, `RCC_DEV0_PORT_STRAP0` through `RCC_DEV0_PORT_STRAP9`, and endpoint-function straps for `RCC_DEV0_EPF0_*` and `RCC_DEV0_EPF1_*`.
- Endpoint and downstream PCIe controls: `EP_PCIE_*`, `DN_PCIE_*`, common `PCIE_*` controls, DPA capability/substate allocation fields, LTR controls, error controls, RX/TX controls, and link-speed strap enables.
- RCC device-level controls: error interrupt control, BACO/reset/VDM/margining, GPUIOV region, peer ranges, bus and config controls, XDMA aperture bounds, bus-number lists, requester ID restore, link power controls, and arbitration controls.
- BIF block controls: `BUS_CNTL`, reset, interrupt, CLKREQ pad control, doorbell control and interrupt status/clear/disable bits, framebuffer read/write enables, transaction-pending fields, BACO controls/timers, address LUTs, remapped HDP flush controls, ring-buffer pointers, mailbox index, MP1 interrupt, GPUIOV config sizes, and pad controls.
- PF-only BIF fields: BME status, atomic error logging, doorbell GPA aperture base/control, HDP flush request/done bits for CP0-CP9 and SDMA0/1, transaction pending, LUT bypass, transmit/receive mailbox buffers, mailbox control/interrupt bits, and VMHV mailbox fields.
- GDC and doorbell-routing fields: A2S/S2A mapping, response/reorder/tag allocation, NGDC clock gating and power gating, reserved registers, per-client doorbell ranges for SDMA/IH/MMSCH/ACV, and doorbell fence controls.
- GFX MSI-X table/PBA fields for four visible vectors: message address low/high, message data, mask bit, and four pending bits.
- The start of the PCIe SWUS config-decode block `PSWUSCFG0_0_*`, covering vendor/device ID, command/status, class/revision, cache/latency/header/BIST, bridge bus-number and aperture registers, interrupt line/pin, and a partial bridge-control field list.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by driver code and generated register-access macros.

The typical consuming flow is:

1. A source file includes `nbio_2_3_sh_mask.h` with `nbio_2_3_offset.h`.
2. Register helper macros select a register offset and use `__SHIFT`/`_MASK` constants to compose, extract, or update bitfields.
3. MMIO, indirect MMIO, SMN, or PCI configuration accessors read or write the resulting register value.
4. Hardware state changes in NBIO/BIF/RCC/GDC/PCIe blocks according to the selected field.

Visible in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, and SMU/power-management code such as `navi10_ppt.c`, `sienna_cichlid_ppt.c`, and BACO helpers. For example, power-management code tests `RCC_BIF_STRAP0__STRAP_PX_CAPABLE_MASK` to decide PX/BACO behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe mutable hardware state for NBIO 2.3: PCIe capabilities, link speed straps, interrupt enables/status bits, error reporting, reset behavior, doorbell routing, address translation/LUTs, BACO power state, ring buffer pointers, mailbox handshakes, MSI-X message state, and GDC arbitration/power-gating controls.
- Many fields are read-only strap or status fields from the driver's perspective, while others are writable control, clear, enable, mask, or disable bits. The header does not encode access policy; consumers must know whether a field is strap-derived, write-one-to-clear, sticky status, or normal read/write control.
- Multi-bit fields require both mask and shift to preserve neighboring fields. Examples include PCIe payload/link/latency encodings, aperture sizes, DPA power allocation, A2S response mapping, tag allocation, BACO timers, and bus/device/function identifiers.
- Several paired status/clear patterns are visible, such as mailbox valid/ack handshakes, BIF doorbell interrupt status/clear/disable groups, BME status with clear bit, atomic error log fields with clear bits, and HDP flush request/done bitmaps.

## Dependencies

- The matching offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only defines field positions and masks.
- Accessor code depends on AMDGPU MMIO, indirect MMIO, SMN, and PCI config helpers outside this header. The indexed registers `BIF_BX_PF_MM_INDEX`, `SYSHUB_INDEX`, and `PCIE_INDEX` imply indirect-address/data programming sequences defined elsewhere.
- Power-management and BACO paths depend on strap fields such as `RCC_BIF_STRAP0__STRAP_PX_CAPABLE_MASK`, link-speed fields, BACO control fields, and reset/power-status fields.
- SR-IOV and virtualization paths depend on endpoint-function strap fields, GPUIOV config-size fields, PF/VF BIF mailbox fields, VMHV mailbox fields, and BME/transaction-pending status.
- Doorbell, HDP flush, and ring-buffer paths depend on BIF/GDC doorbell range, fence, interrupt, and writeback pointer fields.
- PCIe error handling depends on AER/error-control/status masks across endpoint, downstream, RCC, and SWUS config blocks.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any wrong shift or mask silently corrupts field extraction or read-modify-write operations and can program unrelated hardware bits.
- Mask and shift pairs must stay consistent. Multi-bit masks should align with their shift and width; a mismatch could pass compilation but write an invalid field.
- Macro names are part of the API. AMDGPU register helpers often token-paste register and field names, so renaming or changing suffixes can break compilation even if values are unchanged.
- Many fields are active-low or disabling controls, such as `*_DIS`, `*_IGNORE_*`, and error-report disable bits. A consumer that treats all enables/disables uniformly can invert behavior.
- Status/clear fields sharing a register require careful read-modify-write handling. Writing a full register value assembled from masks can accidentally clear sticky error or interrupt status bits.
- The visible header is generated and architecture-specific. Similar names in NBIF or later NBIO headers may have different bit positions, so values should not be generalized across ASIC generations.
- The include guard is opened here but closes much later in the 120,339-line file. This chunk is not a standalone compilable header.
- The chunk boundary splits `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, so any local completeness check will report missing masks for fields whose `__SHIFT` macros are visible in this chunk.

## Unresolved Cross-Chunk References

- Lines after 2541 contain the rest of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, subsequent `PSWUSCFG0_0_*` PCIe SWUS configuration fields, many later replicated PF/VF/device blocks, and the closing `#endif`.
- Absolute register addresses and base-index information are outside this chunk and require the matching `nbio_2_3_offset.h` plus the access path used by each consumer.
- Field access semantics, reset defaults, and write-one-to-clear behavior are not encoded in this header; they must be confirmed from hardware documentation or consuming driver code.
- The reason for generated gaps, reserved fields, and duplicated layouts across endpoint functions is external to this chunk.
- The exact call paths that program each field are outside the requested range, including NBIO setup, BACO/power-management, SR-IOV mailbox handling, PCIe error handling, doorbell setup, and HDP flush logic.


### chunk_31ed2d718dcb_0002 lines 2542-4962

# Chunk Research: chunk_31ed2d718dcb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 2542-4962

## Scope

This chunk is a generated AMD NBIO register bitfield header segment. It contains only preprocessor constants: 2,157 `#define` entries in the requested range, split into 1,076 `__SHIFT` constants and 1,081 `_MASK` constants. There are no functions, structs, enums, executable statements, initialization routines, or direct control-flow constructs in this chunk.

The line range starts inside the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` register block inherited from the previous chunk and continues through a large `PSWUSCFG0_0` PCI/PCIe capability map. At line 4657 it crosses an address-block comment into `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, beginning the `BIF_CFG_DEV0_EPF0_0` PCI config-space field definitions. The range ends mid-register in `BIF_CFG_DEV0_EPF0_0_LINK_STATUS`; only the first two shift definitions for that register are visible here.

## APIs And Exported Surface

The exported API is a macro namespace consumed by C code that needs to pack, extract, compare, or update hardware register fields. Each field generally appears as:

- `<REGISTER>__<FIELD>__SHIFT`, giving the bit offset.
- `<REGISTER>__<FIELD>_MASK`, giving the bit mask in register-width form.

The visible `PSWUSCFG0_0` macro families cover PCI bridge/configuration fields and PCIe capability structures, including:

- Bridge and vendor/adapter capability metadata: `EXT_BRIDGE_CNTL`, `VENDOR_CAP_LIST`, `ADAPTER_ID_W`.
- Power management capability and status/control fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe base capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`.
- PCIe capability 2/link 2 fields: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and subsystem/vendor capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data fields, `SSID_CAP_LIST`, `SSID_CAP`, `MSI_MAP_CAP_LIST`, `MSI_MAP_CAP`.
- PCIe extended capability headers and payloads: vendor-specific, virtual-channel, device serial number, advanced error reporting, secondary PCIe, ACS, multicast, LTR, ARI, L1 PM substate, ESM, data-link feature, PHY 16GT, margining, CCIX, and CCIX transfer fields.

The visible `BIF_CFG_DEV0_EPF0_0` macro families begin a separate endpoint-function PCI config-space namespace:

- Standard PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- Early capability fields through `PMI_*`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, and the beginning of `LINK_CNTL`/`LINK_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative and follows hardware register layout order:

1. Completion of the `PSWUSCFG0_0_IRQ_BRIDGE_CNTL` masks that began before line 2542.
2. Sequential PCI/PCIe capability definitions for `PSWUSCFG0_0`.
3. Extended capability definitions, including repeated per-lane blocks for equalization, ESM, 16GT PHY, margining, and CCIX-related fields.
4. Transition to a new address block comment at line 4657.
5. Start of `BIF_CFG_DEV0_EPF0_0` standard PCI config-space and capability definitions.

Consumers provide all runtime behavior by including this header and using the constants with register access helpers, usually read/modify/write operations or field extraction helpers elsewhere in the AMDGPU driver.

## State And Data Model

This chunk models register state indirectly. It does not allocate or mutate software state. The constants describe how to address bitfields inside hardware or PCI config-space registers.

Important state domains represented here include:

- PCI command/status state: I/O, memory, bus-master, parity, SERR, interrupt disable, capability list, error status, and transaction state fields.
- PCIe device/link state: payload size, read-request size, error enables, FLR/initiate-reset bits, link speed, link width, ASPM/PM controls, retraining, bandwidth-management interrupts, and negotiated link status.
- Power management state: power state, PME enable/status, D-state support, auxiliary current, bus-power enable, and data select/scale fields.
- Advanced error reporting state: uncorrectable/correctable status, masks, severity, first-error pointer, ECRC controls, multiple header logging, TLP prefix logging, and lane error reporting.
- Lane training/equalization state: per-lane downstream/upstream port preset, receiver preset hints, 16GT equalization control, 20GT/25GT ESM lane equalization fields, and margining control/status fields for lanes 0-15.
- Extended PCIe features: ACS, multicast, LTR, ARI, L1 PM substates, ESM capability groups, data-link feature exchange, CCIX headers/capabilities/control/status, and transfer capability/control.

Masks are expressed with `L` integer suffixes. Most masks are 16-bit or 32-bit values, but consumers should still use integer types wide enough for the target register value and avoid signed-extension assumptions when composing values.

## Dependencies

This chunk depends on the broader generated header context:

- The include guard and file-level generator disclaimer are outside this range.
- Register address or offset macros are likely defined in sibling headers or earlier/later parts of the same generated ASIC register set. This chunk only defines field shifts and masks, not register addresses.
- It is intended for Linux AMDGPU/NBIO code that includes ASIC register headers and uses common register macros/helper functions to apply masks and shifts.
- The semantic meaning of each field comes from PCI, PCIe, CCIX, and AMD NBIO hardware specifications; this header only encodes bit positions.

There are no local includes or direct references to functions, types, or symbols inside the chunk.

## Risks And Review Notes

- Because this is generated hardware metadata, hand edits are high risk. A one-bit shift or mask error can cause incorrect PCIe capability reporting, broken link training, bad power-management behavior, false error status interpretation, or unintended FLR/link control operations.
- The chunk starts in the middle of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`; the corresponding shift definitions are in the previous chunk, while this chunk begins with remaining masks. Any merged report should treat that register as cross-chunk.
- The chunk ends in the middle of `BIF_CFG_DEV0_EPF0_0_LINK_STATUS`; masks and remaining fields for that register continue in the next chunk. Consumers need both chunks for the complete register definition.
- Repeated lane blocks for lanes 0-15 are mechanically patterned. These are easy to audit by pattern, but also vulnerable to copy/generator drift where one lane has a mismatched mask, shift, or speed suffix.
- Several capability groups have similarly named fields across `PSWUSCFG0_0` and `BIF_CFG_DEV0_EPF0_0`. Namespace prefixes are the main disambiguator; accidental prefix substitution would silently target the wrong register block.
- Some control fields are operationally sensitive, including `INITIATE_FLR`, `RETRAIN_LINK`, error masks/severity, CCIX/ESM controls, and L1 PM substate controls. Incorrect use by consumers can alter device/link behavior, not just read status.

## Unresolved Cross-Chunk References

- Previous chunk: completes the beginning of `PSWUSCFG0_0_IRQ_BRIDGE_CNTL`, including shift definitions and earlier PCI bridge/configuration fields.
- Earlier/later chunks: provide file-level include guard context, register-address definitions if present, and other NBIO register families outside this range.
- Next chunk: completes `BIF_CFG_DEV0_EPF0_0_LINK_STATUS` and continues the `BIF_CFG_DEV0_EPF0_0` endpoint function capability map.
- External source files: actual readers/writers of these macros must be inspected elsewhere in the AMDGPU driver to determine which fields are read-only status, write-one-to-clear, write-sensitive controls, or firmware-owned values.


### chunk_b58153730513_0003 lines 4963-7405

# Chunk Research: chunk_b58153730513_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 4963-7405

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header. It contains preprocessor constants for PCI/PCIe configuration-space bitfields, mostly for `BIF_CFG_DEV0_EPF0_0` and the beginning of `BIF_CFG_DEV0_EPF1_0`.

The range is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, storage, or executable statements. The public surface is 2,093 visible `#define` lines, each naming either a field shift (`...__SHIFT`) or a field mask (`..._MASK`) for a hardware register field.

The chunk starts in the middle of the EPF0 PCIe capability area, immediately after the EPF0 link-status shift fields from the previous chunk. It then covers EPF0 PCIe capability, interrupt, virtualization, error-reporting, lane-equalization, lane-margining, resizable-BAR, and GPU IOV vendor-specific registers. Near line 7129 it transitions to a new address block, `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, and begins the EPF1 config-space register field definitions through the visible start of `BIF_CFG_DEV0_EPF1_0_LINK_CAP`.

## APIs And Data Defined

- The exported API is the generated macro namespace `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`.
- EPF0 PCIe capability and control fields include `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X message registers, virtual-channel resources, device serial number, advanced error reporting, BAR controls, power budget, dynamic power allocation, secondary PCIe capability, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH, data-link feature, 16 GT/s PHY, and PCIe margining capability fields.
- Error-reporting macros model both status and policy registers: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- Repeated per-lane families are defined for 16 GT/s equalization and margining. `LANE_0` through `LANE_15` equalization macros expose downstream/upstream 16 GT/s TX presets. The margining section exposes per-lane control and status fields for receiver number, margin type, usage model, and payload.
- SR-IOV and VF-related macros expose total/initial/current VF counts, first VF offset, VF stride, VF device ID, supported/system page sizes, VF BARs, migration-state array offset, and VF resizable BAR capability/control fields.
- The EPF0 GPU IOV vendor-specific block defines interrupt enable/status bits for VFs, reset control, HVVM mailbox words, context and framebuffer partition metadata, P2P-over-XGMI enable bits, per-VF framebuffer size/offset pairs for VF0 through VF30, and scheduler data words for UVDSCH, VCESCH, GFXSCH, and UVD1SCH.
- The EPF1 portion starts a second endpoint-function namespace with conventional PCI config fields: vendor/device IDs, command, status, revision/class/header/BIST, BARs, subsystem IDs, ROM base, capability pointer, interrupt line/pin, vendor capability, power-management capability/status, PCIe capability, device capability/control/status, and the visible start of link capability.

## Control Flow

There is no runtime control flow inside this chunk. The macros participate in control flow indirectly when driver code uses register access helpers that token-paste register and field names.

Typical use is:

1. A consumer includes `nbio_2_3_offset.h` for register offsets and `nbio_2_3_sh_mask.h` for bit positions.
2. Code reads or prepares a register value through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, `REG_SET_FIELD`, or `WREG32_FIELD15`.
3. The helper expands the register name and field name into this header's `__SHIFT` and `_MASK` macros.
4. The shifted/masked value is extracted from, or inserted into, the hardware register word.

The visible chunk can therefore affect driver behavior anywhere one of these PCIe/NBIO fields is read or written: PCIe link setup, MSI/MSI-X interrupt capability interpretation, error handling, SR-IOV and GPU virtualization setup, mailbox handshakes, reset signaling, framebuffer partition reporting, ACS/ATS/PASID controls, or link equalization/margining diagnostics.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware register layout state. Consumers use them to encode and decode state held in PCIe configuration registers and vendor-specific NBIO registers.
- EPF0 state represented here includes completion timeout capability/control, PCIe link speed and equalization status, MSI/MSI-X configuration, VC arbitration, AER status/masks/severity, ECRC/header/TLP-prefix logging, BAR sizing, DPA/power budget, ACS/ATS/PASID/page request, SR-IOV VF enumeration and VF BARs, 16 GT/s equalization, PCIe margining, VF resizable BARs, and GPU IOV mailbox/framebuffer/scheduler metadata.
- EPF1 state represented here begins a parallel endpoint-function config space. It covers conventional PCI identity/classification, command/status bits, BARs, PM capability/control, PCIe capability, device capability/control/status, and the first visible link-capability fields.
- Many fields are single-bit booleans, but several masks encode multi-bit values: link widths/speeds, timeout ranges, payload/request sizes, BAR sizes, power-scale fields, VF counts/offsets/strides, scheduler dwords, and per-VF framebuffer size/offset pairs.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; it supplies register addresses such as `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*`. This chunk supplies only field layout, not register offsets.
- The paired default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; defaults are meaningful only when interpreted through the offset and mask/shift definitions.
- Direct include users in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Display resource files include the NBIO 2.3 offset header for register addresses, while field-level use of this shift/mask header is concentrated in NBIO, SMU, and virtualization code.
- Macro consumers depend on AMD register helper conventions from the broader amdgpu/SOC15 stack, especially helpers that infer `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names from macro arguments.
- Similar generated NBIO versions, such as `nbio_7_2_0_sh_mask.h` and `nbio_7_4_offset.h`, expose related PCIe/GPU IOV register families. They are useful for comparison but are separate ASIC contracts.

## Risks And Invariants

- The main invariant is exact hardware-register-map fidelity. Any changed shift or mask can silently encode the wrong bits in PCIe configuration or vendor-specific NBIO state.
- Shift and mask pairs must remain consistent. For a field with shift `N`, the mask must cover the intended bit range at that position; mismatches will make `REG_GET_FIELD` and `REG_SET_FIELD` extract or write incorrect values.
- Token-pasting consumers require exact macro spelling. Renaming `BIF_CFG_DEV0_EPF0_0_PCIE_*` or field suffixes can break builds even when the numeric values are still correct.
- EPF0 and EPF1 namespaces are intentionally similar but not interchangeable. Copying fields between endpoint functions can compile while targeting the wrong PCI function's config-space layout.
- Repeated lane and VF blocks are regular but high-risk for off-by-one mistakes. The lane sections must preserve `LANE_0` through `LANE_15` numbering, and the GPU IOV framebuffer/mailbox sections must preserve VF bit ordering and VF framebuffer index ordering.
- Some field names appear to preserve generated-source spelling, including names such as `DRS_SUPPORTEDRESERVED` and `TPH_REQR_EXTND_TPH_REQR_SUPPORED`. These apparent typos may be part of the macro ABI and should not be manually corrected without checking all generated headers and users.
- Several vendor-specific GPU IOV fields are broad masks over many VF bits. Misinterpreting bit order could route interrupts, acknowledgements, valid flags, resets, or framebuffer allocations to the wrong VF/PF.
- Because this is a generated header, manual edits are unusually risky. Regeneration from the authoritative register database is safer than hand-maintaining individual masks.

## Unresolved Cross-Chunk References

- The first lines of this chunk continue `BIF_CFG_DEV0_EPF0_0_LINK_STATUS`; the comment header and early shift definitions for that register begin before line 4963.
- The chunk ends before the rest of `BIF_CFG_DEV0_EPF1_0_LINK_CAP` and all later EPF1 PCIe capability, MSI/MSI-X, SR-IOV, and vendor-specific fields. EPF1 coverage cannot be considered complete from this chunk alone.
- The include guard, file license, earlier NBIO/BIF/RCC register fields, and later closing `#endif` are outside this range.
- Numeric register addresses for these field layouts are unresolved within this file and must be read from `nbio_2_3_offset.h`.
- Reset/default values for the visible registers are unresolved within this chunk and must be read from `nbio_2_3_default.h`.
- Runtime semantics for GPU IOV mailbox, VF reset, interrupt enable/status, and framebuffer partition fields depend on consumers such as `mxgpu_nv.c` and NBIO/SRIOV firmware behavior, which are outside this chunk.


### chunk_54a4c1ed01af_0004 lines 7406-9850

# Chunk Research: chunk_54a4c1ed01af_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 7406-9850

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header for AMD GPU PCIe/NBIO configuration registers. It contains only C preprocessor constants: no functions, structs, enums, executable statements, or include directives appear in this range.

The chunk begins inside the `BIF_CFG_DEV0_EPF1_0_LINK_CAP` mask group, continues through most of the `BIF_CFG_DEV0_EPF1_0` PCIe capability, extended-capability, SR-IOV, ATS/PASID/PRI, lane training, margining, AER, and GPU IOV vendor-specific field definitions, and then switches at line 9601 to the next address block, `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`. It ends inside the `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` mask group after `EXTENDED_TAG_EN_MASK`, so the remainder of that register and later EPF2 registers are outside this chunk.

The visible range contains 2,092 `#define` lines: 1,047 `__SHIFT` constants and 1,045 `_MASK` constants. Most definitions, 1,881 of them, belong to `BIF_CFG_DEV0_EPF1_0`; the remaining 211 visible definitions belong to `BIF_CFG_DEV0_EPF2_0`.

## APIs And Data Defined

The public API surface is a generated macro namespace for register bitfield extraction and update. Each field is usually represented by a pair:

- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>__SHIFT`, the bit position.
- `BIF_CFG_DEV0_EPF*_0_<REGISTER>__<FIELD>_MASK`, the bit mask already shifted into register position.

Major visible EPF1 register families include:

- PCIe link and device capabilities: `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus 16 GT/s capability/control/status and per-lane equalization fields.
- MSI/MSI-X capability structures: capability list headers, message control, message address/data, masks, pending bits, MSI-X table, and PBA fields.
- PCIe extended capability headers and feature blocks: vendor-specific, VC, port VC, VC0/VC1 resources, device serial number, AER, resizable BAR, power budget, dynamic power allocation, secondary PCIe, ACS, ATS, page request interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, PHY 16 GT/s, and margining.
- AER fields: uncorrectable error status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, AtomicOp egress blocking, and TLP prefix blocking; correctable error status/mask bits; advanced error capability/control bits including ECRC generation/check and header-log controls.
- Per-lane training and diagnostics: PCIe lane 0-15 equalization control fields, 16 GT/s per-lane equalization fields, lane error status, margining port capability/status, and lane 0-15 margining control/status fields.
- Address translation and virtualization fields: ACS controls, ATS controls, PRI/page-request controls and status, PASID capabilities/controls, multicast controls, ARI controls, and SR-IOV capability/control/status/VF-count/VF-BAR fields.
- GPU IOV vendor-specific fields: GPUIOV enhanced capability and header fields, SR-IOV shadow, interrupt enable/status bits for GFX/UVD/UVD1/VCE/HVVM mailbox events, soft PF FLR, HVVM mailbox DW0-DW2, context and framebuffer accounting, scheduler offsets, regions, P2P-over-XGMI enablement, VF0-VF30 framebuffer slices, and UVDSCH/VCESCH/GFXSCH/UVD1SCH DWORD payload registers.

The EPF2 portion starts a new PCI configuration function block and defines fields for standard PCI header and early PCIe capability registers: vendor/device ID, command/status, revision and class-code bytes, cache-line and latency registers, header/BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant/max latency, vendor and PMI capability headers, power-management capabilities/status/control, SBRN, FLADJ, DBESL/DBESLD, PCIe capability header, PCIe device capability, and the start of PCIe device control.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow indirectly through call sites that include this header and use token-pasted register/field names in MMIO configuration helpers.

The typical consuming flow is:

1. An NBIO or GPU virtualization source file includes `nbio_2_3_sh_mask.h` together with a matching offset header such as `nbio_2_3_offset.h`.
2. Code names a register and field through generated macros or helper wrappers.
3. A read/modify/write helper uses the field mask to clear the target bits and uses the shift constant to place the new field value.
4. The resulting register value is written through PCI config-space or MMIO accessors for NBIO/PCIe state.

Because the file is data-only, all branch behavior, polling, retries, interrupt handling, and error recovery live in consuming code. Within this chunk, the only "ordering" signal is the generated register layout: related field pairs are grouped under `//<REGISTER>` comments and consumers rely on exact macro names rather than textual order.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that consumers may inspect or mutate.

Visible state categories include:

- PCIe link state and policy: link disable, retrain, common clock, ASPM/L1 substate policy, target link speed, hardware autonomous width/speed disable, link bandwidth interrupt enable/status, equalization request/completion/phase status, and 16 GT/s controls.
- PCIe device state: completion timeout programming, relaxed ordering, no-snoop, extended tags, payload and read-request sizes, FLR initiation, power management, and error-reporting enables.
- Interrupt routing and delivery: MSI/MSI-X enablement, table/PBA metadata, GPUIOV interrupt enable/status bits, mailbox transmit/receive validity and acknowledgement bits.
- Error reporting state: AER correctable and uncorrectable status, masks, severity, first-error pointer, ECRC enablement, and header/TLP prefix log DWORDs.
- Translation and isolation state: ACS redirect/isolation controls, ATS enablement and STU, PRI enable/reset/status, PASID enablement and width, multicast receive/block vectors, and ARI function grouping.
- Virtualization state: SR-IOV VF enablement, VF migration metadata, VF counts and strides, VF BARs, GPUIOV VF framebuffer allocation, PF/VF mailbox state, scheduler offsets, context location/offset, and P2P-over-XGMI enablement.
- Power and latency metadata: LTR latency values/scales, DPA capability/status/control/substate allocation, PCI power-management capability/status/control, and power budget fields.

The field masks use literal hexadecimal constants with `L` suffixes and cover 8-bit, 16-bit, and 32-bit register fields. Some full-register payload fields intentionally have `0xFFFFFFFFL` masks and shift `0x0`.

## Dependencies

Known direct include users in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The companion offset header is required to locate the registers whose fields are described here. In this generated register family, offsets commonly use names like `cfgBIF_CFG_DEV0_EPF1_0_*` or `cfgBIF_CFG_DEV0_EPF2_0_*` in `nbio_2_3_offset.h`, while this chunk supplies the bit positions and masks.

Consumers also depend on AMDGPU/NBIO register access helpers and macro conventions that combine register offsets with masks and shifts. The chunk does not define those helpers, but its names must match the token-pasting and field-selection patterns used by `nbio_v2_3.c`, SR-IOV/MxGPU code, and SMU power-management code.

Neighbor generated NBIO headers such as `nbio_7_2_0_sh_mask.h` and `nbio_7_4_offset.h` expose similar GPUIOV and EPF2 register shapes for other IP versions. Those files are useful for comparison, but this chunk is the NBIO 2.3 contract and should not be mechanically replaced with a different IP version's constants.

## Risks And Invariants

- Exact generated-name fidelity is the main invariant. Renaming or reformatting a macro can break token-pasting consumers even when the numeric value is unchanged.
- Shift/mask pairs must remain consistent. For a single-bit field, `MASK` should normally be `1 << SHIFT`; for multi-bit fields the low bit of the mask should match the shift and the width must match the hardware spec.
- Some fields intentionally use nested names ending in `MASK`, producing identifiers such as `...__DLP_ERR_MASK_MASK`. These are generated field-mask macros for a hardware field named `DLP_ERR_MASK`, not duplicate mistakes.
- The chunk starts and ends mid-register-family. Line 7406 contains only the final masks for `LINK_CAP` from an earlier chunk; line 9850 ends before the remaining `DEVICE_CNTL` masks. Pair-count or block-completeness checks must account for neighboring chunks.
- GPUIOV mailbox and interrupt fields are sensitive virtualization surfaces. Incorrect masks can acknowledge, miss, or spuriously enable PF/VF events, including command-complete, hang recovery, FLR-needed, VM-busy transition, and mailbox-valid/ack events.
- SR-IOV, ACS, ATS, PRI, PASID, ARI, and P2P-over-XGMI fields affect isolation and address-translation behavior. A bad field definition can compile cleanly but weaken device isolation or break VF provisioning.
- AER status, mask, and severity fields use parallel register layouts. Copy/paste errors across status/mask/severity groups are easy to miss because the macro names differ while the bit positions often match.
- Repeated lane and VF blocks are regular but not interchangeable. Lane 0-15 equalization/margining macros and VF0-VF30 framebuffer macros must preserve instance numbers exactly.
- Full-register payload masks such as scheduler DWORDs, header logs, TLP prefix logs, BAR values, and MC vectors should not be narrowed by generic field-width assumptions.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `BIF_CFG_DEV0_EPF1_0_LINK_CAP`, including the shift definitions and earlier masks for the same register that this chunk completes.
- The following chunk contains the remaining `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` masks and the rest of the EPF2 PCIe capability/configuration field definitions.
- Absolute register addresses are outside this chunk and require the matching NBIO 2.3 offset header and any base-address/PCI-config access conventions used by the caller.
- Default reset values are outside this chunk and would need the matching NBIO default header or ASIC register database.
- Runtime semantics, locking, polling, write-one-to-clear behavior, posted-write ordering, and reset sequencing cannot be proven from this data-only header; they must be resolved in the NBIO, MxGPU, SR-IOV, and SMU consumers.
- The generator source for this ASIC register map is not visible here, so authoritative explanations for reserved gaps, duplicated layouts, and IP-version differences remain external.


### chunk_5f250268d8e8_0005 lines 9851-12326

# Chunk Research: chunk_5f250268d8e8_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 9851-12326

## Scope

This chunk is a mid-file slice of the generated NBIO 2.3 shift/mask header. It defines C preprocessor constants for register field shifts and masks, not executable code. The visible range covers the tail of `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL`, the rest of the `BIF_CFG_DEV0_EPF2_0` PCI configuration bitfields from device status through TPH steering table entry 63, a complete `BIF_CFG_DEV0_EPF3_0` PCI configuration bitfield block through its TPH steering table entry 63, and the start of the `nbio_nbif0_syshub_mmreg_syshubdirect` block through part of `SYSHUB_TRANS_IDLE_SOCCLK`.

The range contains 2,121 visible `#define` lines: 1,069 `__SHIFT` macros and 1,052 `_MASK` macros. It has no function definitions, structs, enums, inline helpers, include directives, or include-guard boundaries.

## APIs And Data Defined

The public API surface is a set of generated macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers use these constants to extract, test, clear, and compose bitfields after reading or before writing the corresponding MMIO or PCI configuration register.

The first section continues `BIF_CFG_DEV0_EPF2_0`, beginning with the final masks for `DEVICE_CNTL`. Visible EPF2 register groups include:

- PCIe device/link capability and control registers: `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability registers: capability list pointers, message control, address/data registers, mask and pending bits, table location, and PBA location.
- SATA capability and indexed-data-pair registers.
- PCIe vendor-specific and advanced error reporting fields, including uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Enhanced capability blocks for resizable BAR-like BAR capabilities/control, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester state.
- `BIF_CFG_DEV0_EPF2_0_PCIE_TPH_ST_TABLE_0` through `_63`, each exposing lower and upper 8-bit steering-tag entries.

The second section starts at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and defines the same style of field API for `BIF_CFG_DEV0_EPF3_0`. It includes the conventional PCI configuration header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, ROM base, capability pointer, interrupt/min/max latency fields), vendor and power-management capability registers, PCIe device/link capability and control registers, MSI/MSI-X, SATA, AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, TPH requester, and TPH steering table bitfields.

The final visible section starts at `// addressBlock: nbio_nbif0_syshub_mmreg_syshubdirect`. It defines SYSHUB SOCCLK power/clock-control fields:

- `SYSHUB_DS_CTRL_SOCCLK` for host client, DMA client, and global SYSHUB SOCCLK deep-sleep allows/enables.
- `SYSHUB_DS_CTRL2_SOCCLK` for the deep-sleep timer.
- `SYSHUB_BGEN_ENHANCEMENT_BYPASS_EN_SOCCLK` and `SYSHUB_BGEN_ENHANCEMENT_IMM_EN_SOCCLK` for HST/DMA bgen bypass and immediate-enable bits.
- The first part of `SYSHUB_TRANS_IDLE_SOCCLK`, with shift macros for VF0 through VF30 and PF transaction-idle bits plus masks for VF0 through VF9 visible inside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants.

The typical consumer flow is:

1. A driver source includes the matching NBIO offset header and this shift/mask header.
2. Code reads or prepares a register value through AMDGPU/NBIO register access helpers.
3. A field is extracted with a mask and shift, or a new field value is shifted and masked into a register word.
4. The resulting word is written back to PCI configuration, indirect NBIO, or MMIO address space depending on the register family.

The chunk indirectly affects control flow because feature detection and hardware programming can branch on fields defined here, such as PCIe link speed/width, error status bits, MSI/MSI-X enablement, ACS/PASID/ARI capability bits, TPH requester state, DPA substate state, and SYSHUB idle/deep-sleep state.

## State And Data Effects

The chunk itself has no mutable state and performs no hardware access. Its constants describe hardware state layout.

State interpreted or controlled by consumers includes:

- PCI/PCIe command and status state for EPF3, including memory access, bus mastering, SERR, interrupt disable, target/master abort, parity, and capability-list state.
- PCIe device/link capability, negotiated link, link training, ASPM/power-management, completion timeout, LTR, OBFF, emergency power reduction, ten-bit tag, and FLR-related state across EPF2 and EPF3.
- MSI/MSI-X message routing state, including enable bits, table size, function mask, table offset/BIR, and PBA offset/BIR.
- Advanced error reporting state, including uncorrectable/correctable status, masks, severity, ECRC controls, first-error pointer, header logs, and prefix logs.
- PCIe enhanced capability state for BAR sizing/control, power budget data, DPA substates, ACS controls, PASID enablement, ARI function groups, TPH requester controls, and TPH steering entries.
- SYSHUB clock/power state, including SOCCLK deep-sleep controls, bgen behavior, and transaction-idle indicators for virtual functions and the physical function.

Field width is encoded only by mask values; no type system enforces it. Most registers are 16-bit or 32-bit layouts, and the literal suffix `L` is used throughout the generated constants.

## Dependencies

- This file depends conceptually on the companion NBIO 2.3 offset/address header for the actual register offsets. This chunk only defines field layout, not where registers live.
- Consumers depend on AMDGPU/NBIO register access helpers and token-pasting macros that combine register names with `__SHIFT` and `_MASK` suffixes.
- The EPF2/EPF3 PCI configuration fields mirror PCI/PCIe architectural capabilities: PCI command/status, PCIe capability, MSI/MSI-X, AER, ACS, PASID, ARI, TPH, DPA, and power-budgeting semantics. Correct interpretation requires the PCIe spec-level meaning of those fields plus ASIC-specific register access paths.
- The SYSHUB fields depend on NBIO/SYSHUB power-management code that understands SOCCLK deep-sleep, bgen, transaction-idle, VF/PF indexing, and clock-gating sequencing.
- Neighbor generated blocks in this same header define similar field layouts for other endpoint functions, ports, physical functions, and virtual functions. The repeated naming pattern is part of the generated macro contract.

## Risks And Invariants

- The primary invariant is generated hardware-register fidelity. A single wrong shift or mask can make the driver read the wrong status bit or write unrelated control bits.
- Shift and mask pairs must stay synchronized. For example, a field shifted by `0x10` must have a mask covering the same bit positions; this header has no local validation logic.
- Token-pasting consumers require exact names. Renaming `BIF_CFG_DEV0_EPF3_0_PCIE_ACS_CNTL__SOURCE_VALIDATION_EN_MASK` or changing the EPF/function suffix would break compile-time references even if the value were unchanged.
- EPF2 and EPF3 blocks are highly repetitive but not interchangeable. Copying a constant between endpoint-function prefixes would compile if the consumer name also changed, but could target the wrong PCI function's configuration space.
- Some macro names naturally contain repeated words such as `MASK_MASK` for fields whose hardware field name itself includes `MASK`. These are generated names, not obvious duplicates to simplify.
- This requested range starts after the `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL` comment and its shift definitions, so chunk-local analysis sees only the tail masks for that register.
- This requested range ends before all `SYSHUB_TRANS_IDLE_SOCCLK` masks and the following SYSHUB registers. Chunk-local completeness checks must treat that register as split across chunks.

## Unresolved Cross-Chunk References

- Lines before 9851 contain the start of `BIF_CFG_DEV0_EPF2_0_DEVICE_CNTL`, including its register comment and shift definitions for fields whose masks begin this chunk.
- Earlier chunks define the opening of `nbio_2_3_sh_mask.h`, other NBIO address blocks, prior endpoint-function field groups, and likely the matching include guard context.
- Lines after 12326 contain the remaining `SYSHUB_TRANS_IDLE_SOCCLK` masks for VF10 through VF30 and PF, followed by additional SYSHUB registers such as timers, clock-gating controls, doorbell reset, scratch, and later blocks.
- Register offsets, base indexes, and address-space selection are outside this chunk; they must be resolved from companion offset/base headers and consumer register-access macros.
- Actual call sites that interpret or program these fields are outside the chunk, so access ordering, read-modify-write rules, write-one-to-clear behavior, and reset-time sequencing cannot be proven from this slice alone.


### chunk_d58d62aacd5b_0006 lines 12327-14797

# Chunk Research: chunk_d58d62aacd5b_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 12327-14797

## Scope

This chunk is part of a generated AMD NBIO 2.3 register shift/mask header. It contains only C preprocessor `#define` constants and register-group comments; there are no functions, structs, inline helpers, conditionals, or executable control flow. The exposed API surface is the macro names consumed by low-level AMDGPU/NBIO code when packing or extracting register bitfields.

The line range starts in the middle of the `SYSHUB_TRANS_IDLE_SOCCLK` mask list and ends in the middle of the `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` definition.

## APIs And Macro Groups

The macros follow the file-wide generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted bit mask.

Major register groups visible in this chunk:

- `SYSHUB_*_SOCCLK`, `SYSHUB_*_SHUBCLK`, and `SYSHUB_*_LCLK` fields for system-hub idle status, timers, medium-grain clock-gating controls, scratch registers, class masks, hang behavior, doorbell reset, deep-sleep controls, and USB selection.
- `HST_CLK0_*_CNTL` and `DMA_CLK0_*` fields for FLR/link-reset-on-reset behavior, QoS mode/min/max/static override values, and read/write WRR weights.
- `NIC400_*` interconnect fields for issue override controls, ASIB QoS enable/mode bits, outstanding transaction limits, AW/AR rate parameters, target/ki flow-control latencies, and QoS ranges.
- `SION_*` fields in address block `nbio_nbif0_nbif_sion_SIONDEC`, covering CL0-CL3 read response, write response, request, and pool-credit allocation 64-bit register pairs, plus SION clock-gating soft overrides and livelock/watchdog settings.
- `SHUB_*` reset fields in address block `nbio_nbif0_gdc_rst_GDCRST_DEC`, including PF FLR reset, GFX driver reset, link reset, PF0 VF FLR reset, hard/soft reset enables, and SDP port reset bits.
- `GDCL_*`, `GDCSOC_*`, and `GDCSHUB_*` RAS fields in address block `nbio_nbif0_gdc_ras_gdc_ras_regblk`, including central status bits, leaf control enables, leaf misc controls, and leaf status flags.
- `BIF_CFG_DEV0_SWDS_*` PCI/PCIe configuration-space fields in address block `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, including vendor/device IDs, command/status, class/revision/header/BIST, BARs, bridge bus/window registers, interrupt and bridge control, power management capability, PCIe capability, device/link/slot capability and control/status, MSI, SSID, vendor-specific enhanced capability, virtual-channel capability, serial number, AER, secondary PCIe capability, lane equalization, ACS, data-link feature, 16GT PHY capability, and lane margining registers.

## Control Flow

There is no runtime control flow in this chunk. The effective usage pattern is compile-time symbolic access: driver code includes this header, reads or writes a hardware register through separate address definitions and MMIO helpers, and applies these shift/mask constants to compose or decode field values.

Repeated macro families imply external control paths, but those paths are not implemented here:

- Reset flows can set `SHUB_*_RST` and `*_RESET_EN` fields.
- Clock and power-management flows can set `SYSHUB_MGCG_*`, `SYSHUB_DS_*`, PCIe PM, and link-control fields.
- Error-handling/RAS flows can inspect or program `GDCSOC_RAS_*`, `GDCSHUB_RAS_*`, and PCIe AER status/mask/severity fields.
- PCIe training/tuning flows can inspect link status, program link controls, and use per-lane equalization/margining fields.

## State

The header defines no software-owned state. The state represented by these macros lives in hardware registers:

- Single-bit booleans: enables, reset requests, status flags, interrupt enables, error indicators, and capability flags.
- Packed numeric fields: QoS values, outstanding transaction counts, WRR weights, latency thresholds, bus numbers, address window fields, port numbers, VC IDs, lane presets, margining receiver/type/payload data, and AER first-error pointers.
- Full-width fields: scratch registers, BAR/address/log values, SION 32-bit halves of 64-bit burst/slot/credit values, PCIe header logs, and TLP prefix logs.

Many registers are logically paired or repeated across instances. Examples include SION `REG0`/`REG1` low/high halves, CL0-CL3 repeated SION resources, NIC400 ASIB0/ASIB1 QoS families, GDCSOC leaf0-leaf5 RAS families, PCIe lane0-lane15 equalization families, and lane0-lane4 margining control/status families visible before the chunk ends.

## Dependencies

This chunk depends on the surrounding generated register map for useful context:

- Address/offset macros for these registers are not in this line range. Consumers need the matching `nbio_2_3_offset.h` or adjacent register-definition header to know where these bitfields apply.
- Register access helpers are external to this header, typically AMDGPU/NBIO MMIO or indexed-register helpers.
- Field meanings are tied to AMD NBIO 2.3 hardware and PCI/PCIe specifications; this header only encodes bit positions and masks.
- Earlier and later lines in the same header complete repeated macro families split by the chunk boundaries.

## Risks

- Because this is generated hardware contract data, incorrect edits to any mask or shift would silently corrupt register programming.
- The chunk has repeated families with near-identical names; copy/paste or search-based updates can easily target the wrong instance, lane, clock domain, or leaf.
- Several fields use `_MASK_MASK` suffixes where the register field itself is named `*_MASK`; consumers must distinguish generated naming from typographical errors.
- Some definitions expose broad `0xFFFFFFFFL` fields. Callers must still respect register access size, write-one-to-clear behavior, reserved bits, and hardware-specific side effects that are not documented here.
- The reset and RAS macros represent high-impact hardware control/status paths; misuse can reset functional blocks, mask errors, or alter error propagation.
- PCIe bridge/window and capability macros are mixed with AMD-specific extended capability fields; code using them must preserve PCI/PCIe semantics and reserved bits.

## Unresolved Cross-Chunk References

- Lines before 12327 contain the start of `SYSHUB_TRANS_IDLE_SOCCLK`, including shift definitions and masks for VF0-VF9. This chunk only covers masks for VF10-VF30 and PF.
- The address block that precedes the initial `SYSHUB_*` and `NIC400_*` macros is outside this chunk, so the exact register block context for lines 12327-12706 is inherited from earlier lines.
- Lines after 14797 complete `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` with its margin payload shift and all masks, then continue the remaining lane-5 and later lane margining definitions.
- Any merged per-file report should reconcile this chunk with adjacent chunks to avoid treating split macro families as incomplete hardware definitions.


### chunk_c73d46a4c1e9_0007 lines 14798-17178

# Chunk Research: chunk_c73d46a4c1e9_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 14798-17178

## Scope Summary

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It exports preprocessor constants only: no functions, structs, enums, storage, or executable control flow are defined here. The visible slice contains 2,165 `#define` entries, split almost exactly into field shift constants and field mask constants: 1,083 `__SHIFT` defines and 1,082 `_MASK` defines.

The chunk starts inside the `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` register field block and ends inside the `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` block. It therefore depends on adjacent chunks for complete lane-5 context at the beginning and complete `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` plus following EPF0 strap blocks at the end.

## API Surface

The public API is the macro namespace consumed by AMDGPU NBIO, SMU, and SR-IOV mailbox code. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for extracting or inserting the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for isolating the field in a 32-bit register value.

The visible exported groups cover these main register families:

- `BIF_CFG_DEV0_SWDS_LANE_5..15_MARGINING_LANE_CNTL` and `..._STATUS`: PCIe lane margining command/status fields for receiver number, margin type, usage model, and payload.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data accessor fields in the `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` address block.
- `RCC_STRAP0_RCC_BIF_STRAP0..6`: strap fields for BIF identity, virtualization, ASPM/LTR, link reset, doorbell, DLF, margining, S5 access, and timer/power-brake behavior.
- `RCC_STRAP0_RCC_DEV0_PORT_STRAP0..9`: downstream/root-port capability straps for device ID, subsystem IDs, PCIe capabilities, link speed/width, latency, ACS, atomic ops, virtual channels, port/bus/device/function numbering, and power budget data.
- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP*`: endpoint-function straps for device/revision IDs, SR-IOV, class code, ARI/AER/ACS/ATS/PASID/page-request capabilities, MSI/MSI-X, FLR/PME, BAR aperture sizing, VGA disable, VF BAR/MSI fields, and aperture resize support.
- `RCC_EP_DEV0_0_EP_PCIE_*`: endpoint PCIe control/status fields, including interrupt control/status, config decode enables, LTR transmit control, DPA capability/control/substate allocation, PME timer, TX/RX control, requester ID, error control, and speed straps.
- `RCC_DWN_DEV0_0_DN_PCIE_*`: downstream device control, hidden config decode, RX/FLR, bus, function strap, clock PM, and completion timeout fields.
- `RCC_DWNP_DEV0_0_*` plus `RCC_DEV0_0_RCC_*`: downstream-port/RCC common controls for error handling, RX policy, link speed, link bandwidth notification, VDM support, margining capability parameters, bus/PMI behavior, feature-control policy, link-down entry/exit, common link timers, requester ID restore, LTR latency, and MH arbitration.
- `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`: BME-low DMA status/clear and unsupported atomic-operation error/clear bits.
- `DOORBELL_SELFRING_GPA_APER_*`: self-ring doorbell GPA aperture base and control fields.
- `HDP_*_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE`: HDP register/memory flush controls and per-engine flush request/done bits for CP0-CP9 and SDMA0-SDMA1.
- `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, and `MAILBOX_*`: transaction pending status, GFX address LUT bypass, and VF/PF mailbox transmit/receive/control/interrupt fields.
- `BIF_VMHV_MAILBOX`: VM/HV mailbox command, data, valid/ack, and interrupt bits.
- `SHADOW_*`, `SUC_INDEX`, and `SUC_DATA`: shadow PCI configuration register fields and SUC indirect access fields.
- `RCC_STRAP1_*`, `RCC_DEV1_PORT_STRAP*`, and `RCC_DEV2_PORT_STRAP*`: a second/internal strap namespace plus DEV1/DEV2 port strap replicas for the same classes of downstream-port, BIF, and EPF0 capability fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is compile-time macro substitution by consumers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_NO_KIQ`, and `WREG32_NO_KIQ`. Consumer code reads or writes a register offset from `nbio_2_3_offset.h`, combines it with the field constants from this header, then masks/shifts values into hardware register words.

The chunk influences runtime paths indirectly:

- HDP flush paths in `amdgpu/nbio_v2_3.c` use the related `BIF_BX_PF_GPU_HDP_FLUSH_DONE__*` masks from the same header family, while this chunk exposes the shorter `GPU_HDP_FLUSH_REQ`/`GPU_HDP_FLUSH_DONE` aliases for the same CP/SDMA bit layout in this address block.
- Doorbell self-ring aperture setup in `amdgpu/nbio_v2_3.c` uses `DOORBELL_SELFRING_GPA_APER_EN`, `...MODE`, and `...SIZE` fields with the `BIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL` register. This chunk contains the unprefixed `DOORBELL_SELFRING_GPA_APER_CNTL` field aliases for the same control bit layout.
- SR-IOV mailbox handling in `amdgpu/mxgpu_nv.c` reads and writes `MAILBOX_MSGBUF_*` and `MAILBOX_INT_CNTL` registers whose field definitions are visible here.
- SMU power code in `pm/swsmu/smu11/navi10_ppt.c` and `sienna_cichlid_ppt.c` includes this header and reads BIF strap fields to derive platform capabilities.

## State Model

This header declares no C state, but its constants describe persistent hardware state in NBIO/RCC/BIF register blocks:

- Strap registers represent boot/configuration state for PCIe root-port and endpoint-function capabilities. Many are read as capability descriptors, but some AMDGPU paths also write selected strap-timer fields when programming ASPM/LTR policy.
- Margining registers represent lane-specific PCIe margining command/status state across lanes 5-15 in this slice.
- Doorbell self-ring aperture registers define a base address and enable/mode/size state for GPU doorbell routing.
- HDP flush request/done registers represent synchronization state for CP and SDMA engines.
- Mailbox registers are shared communication state between guest/host or VF/PF contexts, with valid/ack and interrupt bits carrying protocol state.
- Shadow and SUC registers model indirect or shadowed configuration state, not ordinary driver-owned memory.

Because these are MMIO/config-register fields, stale or incorrect masks can change hardware behavior even though the header itself has no runtime state.

## Dependencies

Primary compile-time dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`: provides the matching `mm*` register offsets and base indices. This chunk only provides field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`: companion default-value header included with this mask header by NBIO code.
- AMDGPU register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, `RREG32_SOC15`, `WREG32_SOC15`, and no-KIQ accessors, which rely on the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.

Observed local consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The header also shares naming and bit-layout patterns with other generated ASIC headers, but this chunk should be interpreted specifically as NBIO 2.3 data.

## Risks

- Boundary incompleteness: line 14798 starts after three lane-5 control shifts already appeared in the previous chunk, and line 17178 stops before the remaining `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` masks. Any automated per-register summary must merge adjacent chunks before declaring complete register coverage.
- Alias ambiguity: this file contains both prefixed and unprefixed versions of similar field layouts in different address blocks. For example, `BIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL__*` appears elsewhere in the same header, while this chunk contains `DOORBELL_SELFRING_GPA_APER_CNTL__*`. Consumers must pair the correct field namespace with the correct `mm*` offset.
- Hardware safety: single-bit errors in fields like `ERR_REPORTING_DIS`, `AER_*`, `ACS_*`, `PASID_*`, `ATS_*`, `SRIOV_*`, mailbox valid/ack, or HDP flush done/request masks can cause security, virtualization, interrupt, error-reporting, or cache-coherency failures.
- Generated-header drift: these macros likely originate from an ASIC register database. Manual edits risk diverging from hardware specifications and from companion offset/default headers.
- Register width assumptions: masks are 32-bit-style constants with an `L` suffix. Consumers should continue using unsigned 32-bit register access patterns to avoid sign/width surprises on unusual build targets.
- Duplicate repeated strap layouts for DEV0/DEV1/DEV2 and `RCC_STRAP0`/`RCC_STRAP1` are easy to confuse during manual lookup. A textually similar field may target a different physical port or internal strap block.

## Unresolved Cross-Chunk References

- Previous chunk: completes `BIF_CFG_DEV0_SWDS_LANE_5_MARGINING_LANE_CNTL` setup by defining the lane-5 receiver number, margin type, and usage model shifts before line 14798. It also contains lanes 0-4 and the earlier broader register context.
- Next chunk: completes `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` by adding the missing masks for FLR, PME support, interrupt pin, and aux power support, then continues with `RCC_STRAP1_RCC_DEV0_EPF0_STRAP5`, `STRAP8`, and likely more EPF/port/VF strap fields.
- Whole-file merge should reconcile the short aliases in this chunk with fully qualified `BIF_BX_PF_*` and VF-specific variants elsewhere in the same header.
- Runtime semantics for many strap fields are not encoded in this header; they require the NBIO register specification or consumer code in `nbio_v2_3.c`, SMU PPT files, and SR-IOV mailbox code.


### chunk_a19209164598_0008 lines 17179-19557

# Chunk Research: chunk_a19209164598_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 17179-19557

## Scope

This chunk is a generated AMD NBIO 2.3 register field mask header segment. It contains preprocessor constants only: `_SHIFT` values for bit positions and `_MASK` values for bit fields. There are no C functions, structs, variables, branches, or runtime side effects in this range.

The chunk contains 2,171 `#define` entries and 5 explicit `addressBlock` comment boundaries. It starts in the middle of `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` and ends in the middle of `NBIF_SDP_VWR_VCHG_DIS_CTRL`, so both edge registers require neighboring chunks for complete per-register coverage.

## APIs And Exports

The exported API surface is the macro namespace consumed by AMDGPU/NBIO code that reads, writes, or composes register fields. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position.
- `<REGISTER>__<FIELD>_MASK` for the already-shifted mask.

Major macro families visible in this chunk:

- `RCC_STRAP1_RCC_DEV0_EPF0_*` and `RCC_STRAP1_RCC_DEV0_EPF1_*`: endpoint function strap fields for device 0 functions 0 and 1. Visible fields cover PCI IDs/revisions, function enable, D-state support, PASID, AER/ACS/ATS, MSI/MSI-X, PME, FLR, BAR/aperture sizing, TPH, SR-IOV mapping, class code, and resize BAR capability.
- `RCC_DEV0_EPF2_*` through `RCC_DEV0_EPF6_*`: additional device 0 endpoint function strap masks. These repeat the same field pattern with function-specific omissions such as simplified BAR/TPH support on later functions.
- `RCC_DEV1_EPF0_*` and `RCC_DEV2_EPF0_*`: endpoint function 0 strap masks for devices 1 and 2, including device/revision IDs, function enable, PASID, AER/ACS, ARI, MSI, PME, BAR/aperture, and class-code fields.
- `RCC_DEV0_1_RCC_*`: common RCC control fields in `addressBlock: nbio_nbif0_rcc_dev0_RCCPORTDEC`, including VDM support, bus-control overrides, feature-control/chicken bits, link-down entry/exit, PME blocking, requester ID restore, LTR switch latency, multi-host arbitration, and PCIe margining parameters.
- `RCC_EP_DEV0_1_*`: endpoint-side PCIe controls in `addressBlock: nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, including scratch, error/interrupt control/status, malformed atomic handling, hidden configuration decode enables, LTR transmit policy, TPH strap support, DPA capability and substate power allocations, PME service timer, requester ID, RX/TX controls, AER header log timers, and link speed strap enables.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*`: downstream and downstream-port PCIe controls, including reserved/scratch fields, HWINIT write lock, UR/LTR handling, extended tag override, FLR extend mode, hidden config decode, downstream strap F0, clock PM, completion timeout, AER log timers, RX ignore controls, link speed, link bandwidth notification, multifunction strap, and LTR info from endpoint.
- `BIFC_*`, `BIF_*`, `NBIF_*`, and `SMN_MST_*`: misc BIF/NBIF controls in `addressBlock: nbio_nbif0_bif_misc_bif_misc_regblk`, including interrupt line polarity/enable, outstanding VC allocation, miscellaneous BIF control, BME and atomic error logs, DMA attribute overrides, performance counters, power gating, SMN master behavior, virtual wire controls, clock gating, deep sleep, and selected interrupt vector controls.

## Control Flow

There is no executable control flow. The only ordering is declaration order in the generated header:

1. Complete the tail masks for `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4`.
2. Define endpoint-function strap fields for device 0 functions 0-6, plus devices 1 and 2 function 0.
3. Enter RCC common register blocks for device 0/1, then endpoint, downstream, and downstream-port address blocks.
4. Enter the BIF miscellaneous register block and enumerate general controls, error logs, arbitration/credit controls, PASID and virtual wire controls, power/clock controls, and SMN master controls.
5. Stop inside `NBIF_SDP_VWR_VCHG_DIS_CTRL`; its final `SDP_VWR_VCHG_SWDS_P0_DIS_MASK` appears just after this chunk.

Consumers are expected to combine the macros with register offsets from companion NBIO 2.3 offset headers and with local read/modify/write helpers. The control-flow risk is therefore indirect: if a caller uses the wrong function/device macro family, the compiled field operation will target a valid bit pattern but the wrong hardware semantic.

## State And Hardware Semantics

The macros describe persistent hardware register state rather than software-owned variables. Important state groups visible here:

- PCIe configuration straps: function enable, device IDs, class codes, D1/D2 support, PME, FLR, MSI/MSI-X, PASID, AER, ACS, ATS, ARI, TPH, resize BAR, SR-IOV VF mapping, ROM/register/framebuffer/doorbell apertures, and class-code fields.
- PCIe endpoint/downstream policy: UR reporting, LTR handling, hidden register decode, malformed atomic operation behavior, request attributes, requester IDs, interrupt enable/status fields, error reporting disable/timeout fields, RX ignore controls, link speed straps, and link bandwidth notification disable.
- Error state: BME low logs, RCC/BIH BME logs, per-function atomic unsupported-request logs and clear bits, MP4 DMA error logs, PASID error log/clear bits, AER header log timer-expired bits, and SMN/register-interface error policy fields.
- Arbitration/credit/performance state: outstanding VC allocation, multi-host arbitration, GSI/SDP/GMI request and completion arbitration, WRR weights, credit thresholds, performance counter enable/reset/select/value fields, and block-level bypass controls.
- Power and clock state: NBIF power-gating hysteresis/enable/exit behavior, LCLK medium-grain clock gating, LCLK deep sleep timer, D-state INTx behavior, PME interrupt disable controls, and power-brake request.
- SMN and virtual-wire state: SMN zero-byte write/read controls, posted mask enable, multi-transaction-ID disable, error-response data policy, SMN/SDP virtual wire disable/reset delay/trigger/default-revision controls, and per-function endpoint virtual wire change disable fields.

Several registers expose write-one-to-clear style naming through `CLEAR_*` fields. This header does not encode access type, so callers must rely on register documentation or existing driver conventions before modifying these bits.

## Dependencies

This chunk depends on the rest of `nbio_2_3_sh_mask.h` for adjacent macros in the same generated namespace. It also depends on companion generated headers, typically offset or default-value headers in the same `asic_reg/nbio` area, because masks alone do not identify register addresses.

Runtime users likely include AMDGPU NBIO and PCIe management code that uses Linux kernel register access helpers such as `RREG32`, `WREG32`, or AMD-specific SMN/MMIO helpers. This chunk itself includes no headers and declares no dependency through `#include`.

The macro values use `L`-suffixed integer constants. Consumers should treat them as 32-bit register field masks even when the C type is `long`; this matters on 64-bit builds where `long` is wider than the hardware register.

## Risks

- Boundary incompleteness: line 17179 starts after the `_SHIFT` entries and some masks for `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4`; line 19557 stops before `NBIF_SDP_VWR_VCHG_DIS_CTRL__SDP_VWR_VCHG_SWDS_P0_DIS_MASK`. Per-register analysis must merge adjacent chunks.
- Repeated function families make copy/paste or scripted generation errors hard to spot. `DEV0_F0` through `DEV0_F7` style fields often share bit positions but differ in feature presence.
- Some field names imply negative polarity or debug/chicken behavior, such as `*_DIS`, `*_IGNORE_*`, `*_DROP_*`, `*_BYPASS_*`, `*_FORCE_*`, and `*_CHICKEN_*`. Misinterpreting polarity can silently disable error handling, power management, or PCIe protocol checks.
- Error log and clear fields share registers in several places. Writing a combined mask without preserving access semantics can clear diagnostic state or fail to clear latched bits as intended.
- Endpoint, downstream, and downstream-port blocks contain similarly named PCIe controls with different prefixes. Using `RCC_EP_DEV0_1_*` masks on a downstream register, or the reverse, can produce valid-looking bit operations with incorrect behavior.
- Strap fields may be sampled or write-once in hardware. The visible `NBIF_STRAP_WRITE_CTRL__NBIF_STRAP_WRITE_ONCE_ENABLE` macro suggests write constraints that are not fully represented by this mask-only file.

## Unresolved Cross-Chunk References

- The complete `RCC_STRAP1_RCC_DEV0_EPF0_STRAP4` definition begins before line 17179. The current chunk includes only the final masks for FLR, PME, interrupt pin, and aux power support.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP0` through earlier strap fields for device 0 function 0 are outside this range and are needed to understand the full F0 strap set.
- `NBIF_SDP_VWR_VCHG_DIS_CTRL` continues at line 19558 with `SDP_VWR_VCHG_SWDS_P0_DIS_MASK`, outside this chunk.
- The next virtual-wire register, `NBIF_SDP_VWR_VCHG_RST_CTRL0`, starts immediately after this range and should be considered with the SMN/SDP virtual-wire controls summarized here.
- Register offsets, reset values, and access attributes are not in this chunk. They must be resolved from neighboring generated NBIO 2.3 headers or hardware documentation during final per-file synthesis.


### chunk_733a42effdf2_0009 lines 19558-21962

# Chunk Research: chunk_733a42effdf2_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 19558-21962

## Scope

This chunk is a middle slice of the generated AMD NBIO 2.3 shift/mask header. It defines preprocessor constants for register bit positions (`__SHIFT`) and bit masks (`_MASK`) across NBIF SDP voltage-change/reset controls, A2S/SDP bridge controls, RCC PFC PCIe function-control blocks, BIF reset and RAS blocks, SUM index/data accessors, and the first large portion of the `BIF_CFG_DEV0_EPF0` PCI/PCIe configuration space.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The chunk starts mid-register with the final visible `NBIF_SDP_VWR_VCHG_DIS_CTRL` mask at line 19558, then covers complete adjacent register groups until it ends mid-register in `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` at line 21962; the remaining `DPA_CAP` masks and following DPA registers are outside this requested range.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This line window contains 2,160 visible `#define` entries: 1,081 shift constants and 1,079 mask constants. The two-entry imbalance is due to the chunk start and end splitting register definitions across chunk boundaries.
- The opening SDP voltage-change group defines reset-override enables, reset-override values, and trigger bits for endpoint functions F0-F7 plus `SWDS_P0`, using low bits 0-7 and bit 24.
- The `BIFC_A2S_*` group exposes SDP disconnect hysteresis, read-response error mapping, WRR read/write weights, response reorder controls, tag FIFO behavior, VC tag allocations, class/attribute mapping, and completion-buffer reservations.
- Four repeated RCC PFC address blocks appear for `AMDGFX`, `AMDGFXAZ`, `USB`, and `PD_CONTROLLER`. Each has LTR latency/requirement fields, PME restore fields, sticky restored PCIe error status, saved TLP header/prefix log words, and auxiliary power override fields.
- The BIF reset block defines hard reset enables, self soft reset bits, driver/VPU reset bits, reset timing/mode controls, transaction-idle status for up to 31 VFs plus soft-PF, PF FLR control for PF0-PF7, interrupt status/mask bits for instance reset, PF FLR, D3hot-to-D0, power, PF D-state, and PF0 VF FLR events, explicit PF/VF FLR reset trigger registers, PF D-state target/ack values, D3hot-to-D0 reset controls, port D-state values, and USB SHUB reset behavior.
- The BIF RAS block defines central RAS interrupt/event disable controls, central and leaf status fields, per-leaf error injection and interrupt/event controls, per-leaf status for link-down and parity errors, IOHUB RAS interrupt control, and RAS viewer data from IOHUB.
- The SUM block defines full-width `SUM_INDEX` and `SUM_DATA` fields.
- The `BIF_CFG_DEV0_EPF0_*` block covers conventional PCI config fields, BARs, ROM base, capability pointers, adapter IDs, PMI capability/status, PCIe capability/device/link registers, MSI/MSI-X registers, vendor-specific enhanced capability registers, virtual channel capability/resource registers, device serial number registers, advanced error reporting status/mask/severity/log registers, BAR enhanced capability registers, power-budget enhanced capability registers, and the start of dynamic power allocation capability fields.

## Control Flow

There is no runtime control flow inside this chunk. The macros are compile-time constants consumed by register access helpers and field-update macros.

The typical consuming flow is:

1. NBIO-related C files include `nbio_2_3_offset.h` for register addresses and this `nbio_2_3_sh_mask.h` file for field layout.
2. Code reads or writes an MMIO/SMN register via helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, or no-KIQ variants.
3. Field helpers such as `REG_SET_FIELD` and `WREG32_FIELD15` paste the register and field tokens into the matching `__SHIFT` and `_MASK` macros.
4. The computed value is written back to hardware, changing reset, interrupt, RAS, PCIe config, power-management, or virtualization behavior.

Because the macros are token-pasted by consumers, their names are part of the API. A field rename or suffix change can break compilation even if the numeric values are unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to manipulate hardware state in NBIO, including reset sequencing, PF/VF FLR handling, D-state transitions, PCIe error reporting, power-management capability state, MSI/MSI-X capability state, BAR sizing/control metadata, RAS interrupt/event routing, and PCIe virtual-channel/resource configuration.
- Many fields represent status bits rather than controls, especially FLR idle/status, interrupt status, RAS leaf/central status, PCI status, PCIe link/device status, and AER corrected/uncorrected error status.
- Several fields are control or policy bits whose writes can have immediate hardware effects: reset enable/trigger fields, interrupt masks, error masks/severity bits, PME enable/status restore fields, LTR requirement fields, D-state target fields, ECRC enable fields, VC arbitration fields, and power-budget/DPA capability fields.
- Full-width fields such as TLP header logs, TLP prefix logs, BAR base values, SUM data, and serial number dwords must be treated as whole-register data fields, not narrow bit flags.

## Dependencies

- Direct include users in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; it supplies the register addresses that pair with these field masks and shifts.
- The companion default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; consumers may compare or initialize register values against those defaults.
- Field manipulation depends on AMDGPU register macros and helpers defined outside this chunk, including `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, and `SOC15_REG_OFFSET`.
- Some similarly named NBIF headers, such as `nbif_6_3_1_offset.h` and `nbif_6_3_1_sh_mask.h`, expose related register maps for other IP versions. They are useful for comparison but are not substitutes for this NBIO 2.3 contract.

## Risks And Invariants

- Exact bit positions are the primary invariant. A wrong shift or mask can silently write the wrong hardware bit, which is especially risky for reset, FLR, interrupt masking, PCIe AER, RAS, and power-state fields.
- Shift and mask definitions must remain paired by register and field name. This chunk intentionally violates local pairing at the boundaries because line 19558 is only a trailing mask from the previous register and line 21962 ends before all `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` masks are visible.
- Field widths vary from single bits to full 32-bit data words. Treating full-width logs, BARs, or SUM data as flag fields would corrupt diagnostics or configuration data.
- Several repeated register families use near-identical field layouts across PF0-PF7, VF0-VF30, RAS leaf0-leaf4, and PCIe BAR1-BAR6. Copy/paste or generated-name drift can compile cleanly while targeting the wrong function, VF, leaf, or BAR.
- Some mask names intentionally include repeated suffix words, for example fields under `*_ERR_MASK` produce macro names ending in `_MASK_MASK`. This is generated naming, not necessarily an error.
- Status, mask, and severity registers in AER use similar field sets with different semantics. Confusing status bits with mask or severity bits can hide errors, misclassify errors, or clear/log the wrong condition.
- Reset and FLR fields have sequencing implications. Consumers must honor surrounding hardware protocols and idle/status polling; this header only gives bit positions, not safe ordering rules.
- PCI/PCIe config-space fields include standard host-visible capability semantics. Incorrect masks can affect enumeration, BAR sizing, MSI/MSI-X setup, power management, or link capability reporting.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `NBIF_SDP_VWR_VCHG_DIS_CTRL`; this chunk only includes its final `SWDS_P0_DIS_MASK`.
- The following chunk contains the rest of `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` masks and subsequent DPA substate/control registers.
- Register offsets for every field in this chunk are outside this file and must be resolved through `nbio_2_3_offset.h`.
- Runtime ordering and hardware access policy are outside this chunk, mainly in NBIO, SR-IOV, SMU, reset, RAS, and PCIe configuration code.
- The generated source database for NBIO 2.3 is not present here, so the authoritative reason for reserved gaps, omitted bits, and repeated layouts must be inferred from neighboring generated headers or vendor register specifications.


### chunk_615d19c06f88_0010 lines 21963-24411

# Chunk Research: chunk_615d19c06f88_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` lines 21963-24411.

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains C preprocessor constants only, with 2,100 `#define` entries in this line range. There are no functions, structs, storage objects, includes, conditionals, or executable statements.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` mask list, continues through late PCIe extended-capability masks for device 0 endpoint function 0, covers the full visible GPU IOV vendor-specific capability block for EPF0, then switches at line 23524 to the `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block and documents EPF1 PCI config-space masks through the first fields of `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`.

## API Surface

The public API is a flat macro namespace used by AMDGPU/NBIO code to encode and decode hardware register fields:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` or `<REGISTER>__<FIELD>__MASK` gives the corresponding bit mask. This file uses the generated double-underscore field convention, for example `BIF_CFG_DEV0_EPF1_COMMAND__BUS_MASTER_EN_MASK`.

Major EPF0 register families in this chunk:

- PCIe Dynamic Power Allocation: tail of `PCIE_DPA_CAP`, latency indicator, DPA status/control, and eight substate power allocation registers.
- PCIe secondary and lane equalization: secondary enhanced capability list, link control 3, lane error status, and Gen3 per-lane equalization control for lanes 0-15.
- PCIe access/translation capabilities: ACS enhanced cap/cap/control, ATS enhanced cap/cap/control, Page Request Interface control/status/capacity/allocation, PASID enhanced cap/cap/control, and multicast capability/control/address/block registers.
- PCIe link/power/virtualization capabilities: LTR, ARI, SR-IOV capability/control/status, initial/total/current VFs, VF offset/stride/device ID, page size, VF BAR base addresses, and VF migration state array offset.
- Requester and link feature capabilities: TPH requester capability/control, data link feature capability/status, 16 GT/s PHY capability list, 16 GT/s link cap/control/status, 16 GT/s parity mismatch status, and per-lane 16 GT/s equalization controls.
- PCIe lane margining: margining capability/status and lane 0-15 margining control/status masks.
- VF resizable BAR capability: VF resize BAR enhanced capability list and BAR1-BAR6 capability/control masks.
- AMD GPU IOV vendor-specific capability: GPUIOV enhanced-cap list and VSEC header, SR-IOV shadow, interrupt enable/status, soft PF FLR, HVVM mailbox DW0-DW2, context location/offset, total framebuffer accounting, per-engine schedule offsets, region selection, P2P over XGMI enable, VF0-VF30 framebuffer size/offset registers, and UVD/VCE/GFX/UVD1 scheduling data words.

Major EPF1 register families in this chunk:

- Standard PCI config fields: vendor/device ID, command/status, revision/class code, cache line, latency, header/BIST, BAR1-BAR6, CIS pointer, subsystem/adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power management: vendor cap list, PMI cap list, PM capability, and PM status/control.
- PCIe base capability: PCIe cap list/cap, device cap/control/status, link cap/control/status, device cap2/control2/status2, link cap2/control2/status2.
- Interrupt capabilities: MSI cap/message control/address/data/mask/pending fields and MSI-X cap/message control/table/PBA fields.
- EPF1 vendor-specific and virtual channel capabilities: VSEC enhanced capability/header payload placeholders, VC enhanced-cap list, port VC caps/control/status, and VC0/VC1 resource caps/control/status.
- Device serial number and AER: serial-number enhanced capability and DW1/DW2, advanced error reporting enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- EPF1 BAR and power budget capabilities: BAR enhanced capability list, BAR1-BAR6 size support/control, power budget enhanced capability list, data selector, and the beginning of power budget data fields.

## Control Flow

There is no local control flow. Downstream control flow is created by C code that includes this header and combines these constants with register offsets and MMIO/config-space access helpers.

Typical use patterns implied by the constants are:

- Encode writes with `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD__MASK`.
- Decode reads with `(reg & REGISTER__FIELD__MASK) >> REGISTER__FIELD__SHIFT`.
- Poll status fields such as DPA substate status, PCIe lane/link equalization status, page request response/status bits, SR-IOV VF state, GPUIOV mailbox valid/ack bits, MSI/MSI-X pending or mask bits, VC negotiation status, and AER status fields.
- Change hardware behavior by writing control fields such as DPA substate control, ACS/ATS/PASID/PRI/ARI/SR-IOV enables, link retrain/disable/speed/equalization controls, margining lane commands, VF resizable BAR sizing, GPUIOV interrupt enables, soft PF FLR, power-management state/control bits, MSI/MSI-X enables, VC controls, and AER masks/severity settings.

## State Represented

The macros describe hardware-visible state, not C memory state:

- PCIe endpoint identity and config state for EPF1, including IDs, class code, command/status, BARs, ROM BAR, subsystem IDs, interrupts, and capability pointers.
- PCIe capability state for both the late EPF0 capability area and the beginning/middle of EPF1: power management, device/link capabilities, link status, MSI/MSI-X, virtual channels, AER, BAR sizing, and power budget data.
- Advanced PCIe protocol features: DPA, ACS, ATS, PRI/page requests, PASID, multicast, LTR, ARI, SR-IOV, TPH, data link features, 16 GT/s equalization, lane margining, and resizable BAR support.
- Virtualization and GPU IOV state: SR-IOV VF counts/stride/BARs/page size, GPUIOV VSEC identity, VF enable and selected VF number shadow, PF/VF mailbox state, GPUIOV interrupt enable/status bits for GFX/UVD/UVD1/VCE and HVVM mailbox events, soft PF FLR, per-VF framebuffer allocation, total framebuffer accounting, schedule-table offsets, and P2P-over-XGMI enable bits.
- Error and reliability state: PCI legacy status errors, PCIe device errors, AER uncorrectable/correctable status/mask/severity fields, AER header/TLP prefix logs, 16 GT/s parity mismatch status, and lane error status.

## Dependencies

This chunk is usable only together with the rest of the generated AMD register interface:

- Matching register address macros are expected in companion NBIO 2.3 offset/address headers. This chunk provides bit positions and masks only.
- Earlier and later lines of `nbio_2_3_sh_mask.h` provide adjacent registers and chunk-boundary-completed definitions.
- Driver code must provide the MMIO/config-space read-modify-write helpers and any wrapper macros that pair offsets with these field constants.
- Hardware semantics depend on the NBIO/PCIe/IP specifications. The macro names identify fields but do not encode reset values, access permissions, write-one-to-clear behavior, read side effects, or sequencing requirements.

## Risks

- The line range is boundary-sensitive. It starts after the first two `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` mask lines and therefore only includes the last three masks for that register; the full shift list and earlier masks are in the previous chunk.
- The range ends in the middle of `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`. It includes all six shift macros and only the `BASE_POWER_MASK`; the remaining masks, `PCIE_PWR_BUDGET_CAP`, and later EPF1 DPA fields continue after line 24411.
- These generated macros are global, untyped C preprocessor symbols. Misselecting an EPF0 macro for EPF1, or vice versa, can silently encode the wrong hardware register field if offsets are also wrong.
- Many fields control safety-sensitive PCIe behavior. Incorrect masks or shifts around bus mastering, memory access, link retrain/disable, SR-IOV VF BARs, soft PF FLR, MSI/MSI-X masking, AER severity/mask, ATS/PASID/PRI, ACS, ARI, DPA, VC allocation, or lane margining can lead to device hangs, bad DMA exposure, lost interrupts, incorrect error reporting, or malformed PCIe capability advertisement.
- Status and log fields may have side effects that are not documented here. Names such as `*_STATUS`, `*_PENDING`, `*_HDR_LOG*`, `*_TLP_PREFIX_LOG*`, mailbox valid/ack fields, and AER error bits need external access semantics before read/modify/write use.
- Repeated lane and VF register patterns are easy to handle incorrectly with hand-written loops because lanes 0-15, VFs 0-30, mailbox DW1/DW2, and BAR1-BAR6 each use different macro names rather than indexed constants.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP`, including its shift macros and the `SUBSTATE_MAX`/`TRANS_LAT_UNIT` masks, plus earlier EPF0 power-budget capability fields.
- Previous EPF0 context: this chunk is late in the `bif_cfg_dev0_epf0_bifcfgdecp` register block, so earlier EPF0 standard PCI config, PM, PCIe base, MSI/MSI-X, VC, AER, BAR, and power-budget fields are outside this range.
- Next chunk: continues `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA` masks after `BASE_POWER_MASK`, then likely adds EPF1 power budget cap, DPA capability fields, and later EPF1 extended capabilities.
- Companion offset/default headers: register offsets, base instances, reset values, field access types, and register-level side effects must be correlated outside this chunk before using these constants to modify driver behavior.


### chunk_93d8fb20fafe_0011 lines 24412-26862

# Chunk Research: chunk_93d8fb20fafe_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 24412-26862

## Scope

This chunk is a generated-style AMD NBIO 2.3 register field mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include guard boundaries are defined in this range.

The range defines 2,101 field macros: 1,048 `__SHIFT` constants and 1,053 `_MASK` constants. The macro API follows the AMD register-header convention where `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed bit mask. These masks are paired with address/config-offset constants from `nbio_2_3_offset.h`.

The chunk starts mid-register at `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`, covers the remainder of the `DEV0_EPF1` PCIe capability and GPUIOV/VSEC area, then begins the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block and covers `DEV0_EPF2` PCI/PCIe config fields through `BIF_CFG_DEV0_EPF2_PCIE_DPA_STATUS`.

## APIs And Data Defined

The visible API is a large set of public macro names consumed through normal C inclusion. Major field groups include:

- `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_*` tail fields: data scale, PM substate/state, type, power rail, and system allocated capability.
- `BIF_CFG_DEV0_EPF1_PCIE_DPA_*`: Dynamic Power Allocation extended capability list, capability, latency indicator, status, control, and substate power allocations 0-7.
- `BIF_CFG_DEV0_EPF1_PCIE_SECONDARY_*`, `LINK_CNTL3`, lane error status, and 16 lane equalization control registers for Gen3-style equalization presets and hints.
- `BIF_CFG_DEV0_EPF1_PCIE_ACS_*`, `ATS_*`, `PAGE_REQ_*`, `PASID_*`, `MC_*`, `LTR_*`, `ARI_*`, `SRIOV_*`, and `TPH_REQR_*` extended capability fields. These describe access control, address translation services, page request interface, process address space IDs, multicast, latency tolerance reporting, alternative routing-ID interpretation, SR-IOV controls/VF BARs, and TPH requester controls.
- `BIF_CFG_DEV0_EPF1_DATA_LINK_FEATURE_*` and `PCIE_PHY_16GT_*`: data link feature capability/status, 16 GT/s link cap/control/status, parity mismatch status, and 16 per-lane 16 GT/s equalization control fields.
- `BIF_CFG_DEV0_EPF1_PCIE_MARGINING_*`: margining capability/status and per-lane margining control/status fields for lanes 0-15.
- `BIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR*`: VF resizable BAR extended capability and six VF BAR cap/control pairs.
- `BIF_CFG_DEV0_EPF1_PCIE_VENDOR_SPECIFIC_*_GPUIOV`: GPUIOV VSEC capability header, SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox words, context/FB accounting, region and P2P-over-XGMI controls, per-VF frame-buffer allocations for VF0-VF30, and scheduling data words for UVD, VCE, GFX, and UVD1 engines.
- `BIF_CFG_DEV0_EPF2_*` conventional PCI config fields: vendor/device ID, command, status, revision/class/header/BIST, BARs, subsystem IDs, ROM base, capability pointer, interrupts, vendor capability, power-management capability/status, SBRN/FLADJ/DBESL, PCIe capability, device/link capability/control/status, MSI and MSI-X, SATA capability/IDP, and vendor-specific capability fields.
- `BIF_CFG_DEV0_EPF2_PCIE_ADV_ERR_RPT_*`: AER extended capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- `BIF_CFG_DEV0_EPF2_PCIE_BAR*`, `PWR_BUDGET_*`, and the first `DPA_*` fields through DPA status.

Repeated register families are part of the API surface. Important repeated sets include EPF1 lanes 0-15, EPF1 margining lanes 0-15, EPF1 VF frame-buffer records VF0-VF30, EPF1 scheduler data words 0-8 for several engines, EPF2 BAR1-BAR6 cap/control pairs, AER log words 0-3, and DPA substate allocation slots.

## Control Flow

There is no runtime control flow in this chunk. The constants influence driver control flow indirectly when included code builds or decodes PCIe/NBIO register values.

Typical consuming flow:

1. A driver source includes `nbio_2_3_offset.h` for register or config-space addresses and `nbio_2_3_sh_mask.h` for field layout.
2. Register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or direct mask/shift expressions use these macro names through token pasting.
3. The composed values are written to PCI config or MMIO-backed NBIO registers, or read back to branch on hardware status.

The visible groups map to several conceptual flows outside this header: PCIe capability enumeration, link training/equalization and margining, SR-IOV VF enablement and BAR sizing, GPUIOV mailbox/interrupt/status handling, PCI power management, MSI/MSI-X setup, AER error reporting, power budgeting, and DPA state control.

## State And Data Effects

This chunk has no local mutable state and performs no reads or writes. Its constants describe stateful hardware fields:

- EPF1 capability fields describe a virtualized endpoint function with SR-IOV, PASID/ATS/PRI, ACS, ARI, LTR, TPH, DPA, resizable VF BAR, GPUIOV, mailbox, and per-engine scheduling state.
- EPF1 GPUIOV fields expose interrupt enables/status bits for GFX/UVD/UVD1/VCE command completion, hang recovery/FLR requests, VM-busy transitions, and HVVM mailbox events. HVVM mailbox DW1/DW2 pack per-VF transmit acknowledge and receive-valid bits for VF0-VF30 plus PF bits.
- EPF1 frame-buffer fields describe total FB available/consumed and per-VF FB size/offset pairs. P2P-over-XGMI fields separately expose VF and PF enable bits.
- EPF2 fields describe a second endpoint function's PCI config header and capability space, including command/status bits, link/device controls, MSI/MSI-X, SATA capability, AER logs, power budgeting, and DPA status.

Incorrect values here would not corrupt memory in the header itself, but would misprogram or misdecode hardware state in consumers.

## Dependencies

- Direct include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`, each including both `nbio_2_3_offset.h` and this mask header.
- Display resource files include `nbio_2_3_offset.h` without the mask header in the checked include search, so this chunk is mainly relevant to NBIO, SMU, and virtualization-related code paths.
- The matching offset header uses config-space names with an inserted function instance, such as `cfgBIF_CFG_DEV0_EPF1_0_PCIE_DPA_CAP` and `cfgBIF_CFG_DEV0_EPF2_0_VENDOR_ID`, while this mask header omits that `_0` component in field macro names. Consumers must use the correct address macro family and field macro family together.
- Common AMDGPU register helpers rely on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings. Renaming a field is an API break even if the numeric value is unchanged.
- Many similar values appear in other NBIO/NBIF generation headers, but this chunk is NBIO 2.3-specific generated hardware contract data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can enable the wrong PCIe feature, clear the wrong error bit, alter VF memory exposure, or mis-handle mailbox status.
- Macro names are ABI-like within the source tree because token-pasting helpers derive names from register and field identifiers.
- Repeated lane, VF, BAR, log, and scheduler-word blocks must remain aligned with their instance suffixes. Copy/paste mistakes in generated blocks may compile cleanly while targeting the wrong VF, lane, or BAR.
- Some fields intentionally use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every field is narrow or safe for partial updates without read-modify-write handling.
- EPF1 GPUIOV and EPF2 PCIe capability fields are security-sensitive in virtualized deployments: SR-IOV enablement, VF BAR size/base fields, P2P-over-XGMI, mailbox valid/ack bits, AER masks, ATS/PASID/PRI, and ACS controls affect isolation, peer access, and host/guest coordination.
- The file is generated-style data. Manual edits risk divergence from AMD's register database and from the companion offset/default headers.

## Unresolved Cross-Chunk References

- Lines 24404-24411 immediately before this chunk contain the `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA` heading plus its `BASE_POWER` mask and all shift definitions. This chunk starts with the remaining masks for that register.
- Lines after 26862 continue `BIF_CFG_DEV0_EPF2_PCIE_DPA_*` with DPA control and substate power allocation registers, followed by later EPF2 extended capabilities such as ACS/PASID outside this chunk.
- The full header's include guard, earlier NBIO register families, earlier EPF1 base PCI config fields, EPF0/other address blocks, later EPF2 groups, and closing `#endif` are outside this range.
- Absolute register/config offsets are not defined here. They live in `nbio_2_3_offset.h`, whose EPF1/EPF2 config names often include `_0` instance tokens absent from these field macros.
- Runtime semantics for mailbox ordering, SR-IOV enable sequences, AER handling, and link training live in driver source files and firmware/hardware contracts outside this chunk. A local search found includes of this header but no direct textual references to the specific EPF1 GPUIOV or EPF2 field names in this line range, so some fields may be consumed only indirectly, by generated tables, by firmware, or by out-of-tree code.


### chunk_a578527ae49e_0012 lines 26863-29353

# Chunk Research: chunk_a578527ae49e_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Line range: 26863-29353

## Scope

This chunk is part of the generated AMD NBIO 2.3 register shift/mask header. It contains preprocessor constants only: each register field is represented by a `__SHIFT` macro and a matching `_MASK` macro. There are no functions, types, storage definitions, or executable control flow in the chunk.

The visible range covers three main regions:

- The tail of `BIF_CFG_DEV0_EPF2` PCIe extended capabilities, starting at `BIF_CFG_DEV0_EPF2_PCIE_DPA_CNTL`.
- A full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` section for endpoint function `EPF3`.
- The start and most of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, ending just before the next `EPF0_VF1` command mask lines are complete.

## APIs And Exports

The chunk exports C preprocessor macros used by AMDGPU code to assemble, mask, and decode NBIO/PCIe config-space register fields. The naming contract is:

- `REGISTER__FIELD__SHIFT` gives the bit offset for `FIELD`.
- `REGISTER__FIELD_MASK` gives the shifted mask for `FIELD`.
- Register comments such as `//BIF_CFG_DEV0_EPF3_DEVICE_CAP` group macros but are not C declarations.
- Address-block comments identify generated register namespaces and are relevant to matching these field masks with offset/default headers.

Known direct consumers of this header in the tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`

The macros are not self-sufficient register addresses. They depend on corresponding offset/default headers, including `nbio_2_3_offset.h` and `nbio_2_3_default.h`, to identify register locations and reset values.

## Register Groups

Lines 26863-27313 finish the `EPF2` PCIe capability block:

- Dynamic Power Allocation: `PCIE_DPA_CNTL` and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7`.
- Access Control Services: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL`.
- PASID: `PCIE_PASID_ENH_CAP_LIST`, `PCIE_PASID_CAP`, and `PCIE_PASID_CNTL`.
- ARI: `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.
- TPH requester: `PCIE_TPH_REQR_ENH_CAP_LIST`, `PCIE_TPH_REQR_CAP`, and `PCIE_TPH_REQR_CNTL`.
- TPH steering table entries: `PCIE_TPH_ST_TABLE_0` through `_63`, each with lower and upper 8-bit entries.

Lines 27318-28636 define `EPF3` config fields. This is a broad endpoint function register map:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class, cache line, latency, header, BIST, BARs, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management and PCIe capability fields: vendor capability, PMI capability/status, SBRN, FLADJ, DBESL/DBESLD, PCIe capability list, device/link capability/control/status and their version 2 equivalents.
- Interrupt capability fields: MSI and MSI-X capability list, message control, address/data/mask/pending registers, MSI-X table and PBA.
- SATA capability and index/data fields.
- Vendor-specific extended capability fields.
- Advanced error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- BAR, power budget, DPA, ACS, PASID, ARI, TPH requester, and TPH steering-table extended capability fields.

Lines 28640-29333 begin `EPF0_VF0`, a virtual-function config-space block:

- Standard PCI config header fields for VF0, matching the layout pattern used for `EPF3`.
- PCIe capability fields for VF0: device/link capability/control/status and capability version 2 registers.
- MSI/MSI-X capability fields.
- Vendor-specific extended capability fields.
- Advanced error reporting fields, including error status/mask/severity and TLP header/prefix logs.
- ATS and ARI extended capability fields near the end of the chunk.

Lines 29336-29353 enter the next address block, `EPF0_VF1`, and include only the beginning of VF1: vendor ID, device ID, and command-field shifts through `FAST_B2B_EN`. The matching `INT_DIS` shift and all command masks continue beyond this chunk.

## Control Flow

There is no runtime control flow. The effective flow is compile-time textual inclusion:

1. A C source includes `nbio_2_3_sh_mask.h`.
2. Callers include or otherwise know matching register offsets.
3. Register helper code combines a value with `FIELD_MASK` and `FIELD__SHIFT` to set or read bits.

The generated file order mirrors hardware register/address-block order. Cross-register "next pointer" fields in capability list macros model PCI/PCIe capability-chain data, but this header does not traverse those chains.

## State Model

The chunk does not store state. It describes hardware-visible state encoded in PCI/NBIO config registers:

- Command/status bits gate device access, bus mastering, interrupts, parity/SERR behavior, and error status.
- Device/link control and status fields represent negotiated PCIe link state, error reporting enables, payload sizes, read request sizes, link retraining, clocking, ASPM, bandwidth notifications, and FLR initiation.
- MSI/MSI-X fields describe interrupt enablement, vector counts, table/PBA locations, masks, pending state, and 64-bit message addressing.
- AER fields represent correctable/uncorrectable error latches, masks, severity policy, ECRC controls, first-error pointer, and captured TLP header/prefix logs.
- DPA/power-budget/PMI fields describe power-state, allocation, and power-management metadata.
- ACS/PASID/ARI/ATS/TPH fields describe isolation, address-translation, function-routing, and traffic-processing capabilities.

Mutating these registers from driver code would change hardware or virtual-function behavior, but this header only supplies bit constants.

## Dependencies

This chunk depends structurally on the rest of the generated register suite:

- Offset macros in the matching NBIO 2.3 offset header provide register addresses. Masks here are ambiguous without those addresses.
- Default macros in `nbio_2_3_default.h` define reset values for some registers, for example defaults exist for `smnBIF_CFG_DEV0_EPF2_PCIE_DPA_CNTL_DEFAULT` and `smnBIF_CFG_DEV0_EPF0_VF0_PCIE_ATS_CNTL_DEFAULT`.
- Shared AMDGPU register helper macros/functions outside this header normally perform read-modify-write, field extraction, and shifted-value construction.
- Other ASIC generation headers contain near-identical field names for related NBIO/NBIF versions, so users must include the header matching the active ASIC generation.

The file-level include guard appears before this chunk, so duplicate inclusion protection is handled outside the line range.

## Risks

- Because these are generated constants, any single incorrect shift or mask silently corrupts register programming at compile time. There is no type checking that `BIF_CFG_DEV0_EPF3_*` masks are used with `EPF3` offsets or that `EPF0_VF0` masks are used with VF0 offsets.
- The chunk contains repeated register layouts across `EPF2`, `EPF3`, and `EPF0_VF0`. Copy/paste or generator template defects can be hard to spot because many fields legitimately share identical masks.
- Some names preserve generated spelling, including `TPH_REQR_EXTND_TPH_REQR_SUPPORED` and `DRS_SUPPORTEDRESERVED`. Consumers must use the exact generated identifiers.
- The line range cuts through logical blocks at both ends. The first visible `EPF2` DPA block starts after preceding DPA capability/status definitions, and the final `EPF0_VF1_COMMAND` block is incomplete.
- Macros use integer literals with `L` suffix. In expression contexts that mix signed/unsigned widths, callers should rely on established register helper macros rather than ad hoc arithmetic.
- AER, ACS, ATS, PASID, ARI, and FLR-related fields can affect isolation, error containment, interrupt delivery, or address translation. Wrong masks in driver writes could cause security or stability issues in SR-IOV/virtual-function paths.

## Unresolved Cross-Chunk References

- The start of the `EPF2` DPA capability chain is before line 26863. Earlier chunks are needed to connect `DPA_CAP`, `DPA_LATENCY_INDICATOR`, and `DPA_STATUS` with the DPA control/allocation macros in this chunk.
- `EPF2` itself begins in an earlier chunk. This range only contains its late PCIe extended-capability tail.
- The `EPF3` section likely continues from address/offset definitions outside this header and may be referenced by surrounding `nbio_2_3_offset.h` rows not visible here.
- `EPF0_VF0` begins in this chunk but its relationship to the physical function and other VFs requires neighboring chunks and the offset header.
- `EPF0_VF1_COMMAND` continues after line 29353. The masks for the visible VF1 command shifts are not in this chunk, so the VF1 command register is unresolved here.
- File-level purpose and generation provenance require earlier header prologue and later closing sections, outside this line range.


### chunk_06030e3b0843_0013 lines 29354-31785

# Chunk Research: chunk_06030e3b0843_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 29354-31785

## Scope

This chunk is a generated AMD NBIO 2.3 register field-mask header slice. It exports C preprocessor macros only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers under `BIF_CFG_DEV0_EPF0_VF*`. There are no functions, structs, executable statements, branches, loops, locks, or direct MMIO/config-space reads in this range.

The slice starts in the middle of `BIF_CFG_DEV0_EPF0_VF1_COMMAND`, covering only the `INT_DIS` shift and all visible `COMMAND` masks, then continues through the rest of VF1's visible PCI/PCIe capability and extended capability macros. It fully covers the VF2 and VF3 BIF config blocks. It then covers VF4 from `VENDOR_ID` through the first four mask definitions of `LINK_CNTL2`, ending before the rest of `LINK_CNTL2` and the following VF4 `LINK_STATUS2` and extended capability registers.

## Exported APIs and Macro Families

- `BIF_CFG_DEV0_EPF0_VF1_*` macros in this range complete the tail of VF1 `COMMAND`, define VF1 `STATUS`, revision/class/header/BIST fields, BAR and ROM base address fields, subsystem adapter ID, capability pointer, interrupt line/pin/min/max latency fields, PCIe capability structure fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER fields, header/TLP prefix logs, ATS fields, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF2_*` macros cover a complete generated virtual-function block. The block starts at the `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` address-block marker and includes vendor/device IDs, command/status, class-code bytes, BIST/header/BARs, standard PCIe capability registers, MSI/MSI-X capability registers, vendor-specific capability registers, AER, ATS, and ARI.
- `BIF_CFG_DEV0_EPF0_VF3_*` macros mirror the VF2 block under the `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp` address-block marker. The visible register families and bit layouts match the VF2 shape.
- `BIF_CFG_DEV0_EPF0_VF4_*` macros begin the VF4 block under the `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` marker. This chunk includes standard PCI config fields through PCIe link capability/control/status and device capability/control/status 2. The range ends partway through `LINK_CNTL2`, after `TARGET_LINK_SPEED`, compliance entry, autonomous speed disable, and selectable deemphasis masks.
- Common standard PCI fields include `COMMAND` bits for I/O, memory, bus mastering, special cycles, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits for interrupt status, capability list, parity/system errors, target/master aborts, and DEVSEL timing; and class/revision/header/BIST fields.
- Common PCIe capability fields include device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2, MSI and MSI-X structures, AER status/mask/severity/capability/log registers, ATS capability/control, and ARI capability/control.

## Control Flow and Programming Model

This header has no executable control flow. The visible programming model is the hardware field layout that driver code elsewhere uses with register access helpers and companion address headers.

- Standard PCI configuration flows are represented by fields such as `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`, `CAP_LIST`, BAR `BASE_ADDR`, subsystem IDs, interrupt line/pin, and capability-list `CAP_ID`/`NEXT_PTR` fields.
- PCIe device/link setup flows are represented by device capabilities, payload/read-request sizing, error-reporting enables, relaxed ordering/no-snoop controls, FLR initiation, link speed/width, ASPM/power-management controls, link retraining, bandwidth notification, and current link status.
- PCIe 2.0+ controls are represented by completion-timeout settings, ARI forwarding, atomic operation controls, ID-based ordering, LTR, OBFF, 10-bit tag requester support, end-to-end TLP prefix blocking, supported link speeds, SKP ordered-set support, and equalization/deemphasis controls.
- Interrupt programming is represented by MSI and MSI-X capability fields: enable bits, vector count fields, 64-bit address support, per-vector masking, MSI address/data/mask/pending registers, MSI-X table/PBA BAR indicators, table/PBA offsets, function mask, and MSI-X enable.
- Error handling is represented by AER fields: uncorrectable status/mask/severity bits, correctable status/mask bits, ECRC generation/check controls, first-error pointer, multi-header receive controls, header logs, and TLP prefix logs.
- IOMMU/virtualization-related PCIe capabilities are represented by ATS and ARI fields, including invalidate queue depth, page-aligned/global invalidate support, STU, ATC enable, ARI next-function number, ARI function-group capability, and ARI function-group enable/select bits.

## State Represented

The macros describe hardware-visible PCI/PCIe configuration state for NBIO/BIF virtual functions, not software-owned variables.

- Identity and enumeration state: vendor ID, device ID, revision ID, programming interface, subclass, base class, header type, and BIST capability/start/completion bits.
- Resource mapping state: BAR1-BAR6 base address fields, ROM base address, CardBus CIS pointer, adapter subsystem vendor/device IDs, capability pointer, interrupt line and pin, and latency/grant bytes.
- Command/status state: access enables, bus mastering, error-response enables, interrupt disable/status, capability-list presence, abort/system-error/parity status, and transaction pending state.
- PCIe device/link state: max payload support and size, max read request size, extended tag and phantom function settings, FLR capability/initiation, link speed/width, ASPM and clock power management controls, retraining status, data-link active status, slot clock, bandwidth-management/autonomous bandwidth interrupts, and DRS signaling bits.
- Extended device/link state: completion timeout support/value/disable, ARI, atomic operations, ID-based ordering, LTR, OBFF, 10-bit tags, TLP prefix support/blocking, emergency power reduction, FRS support, link speed support, SKP ordered-set support, RTM presence detect, crosslink, and deemphasis/compliance fields.
- MSI/MSI-X interrupt state: capability IDs/chaining pointers, MSI enable/multiple-message settings, MSI addresses/data/masks/pending bits, MSI-X table size, function mask, enable bit, table BIR/offset, and PBA BIR/offset.
- AER and diagnostic state: uncorrectable/correctable error status and masks, uncorrectable severity selection, ECRC capability/control, first-error pointer, TLP/header log registers, TLP prefix log registers, and vendor-specific scratch registers.
- ATS/ARI state: enhanced capability headers, ATS invalidate queue depth and ATC enable fields, ARI next-function/function-group capabilities, and ARI control fields.

## Dependencies and Consumers

This slice depends only on the C preprocessor and the AMD generated register-header naming convention. The macros are usable only when paired with companion register offset/base-index definitions for NBIO 2.3, because this file supplies field shifts and masks but not register addresses.

Expected consumers are AMDGPU NBIO/BIF/SR-IOV and PCIe configuration code that composes values, preserves unrelated bits, polls status, or decodes config-space fields using an address macro plus these `__SHIFT`/`_MASK` constants. The chunk itself does not define helper functions, value enums, reset defaults, access widths, write-one-to-clear behavior, locking requirements, or sequencing rules.

The repeated VF1-VF4 macro layout implies generated data shared across virtual functions of device 0 endpoint function 0. Cross-file consumers must select the correct VF instance namespace; the preprocessor will not prevent accidental use of the wrong `VF*` macro with a different register address.

## Risks

- The chunk begins at line 29354 inside `BIF_CFG_DEV0_EPF0_VF1_COMMAND`; the earlier `COMMAND` shift macros and the preceding VF1 vendor/device fields are outside this range. A merged report must not treat VF1 as complete from this chunk alone.
- The chunk ends at line 31785 inside `BIF_CFG_DEV0_EPF0_VF4_LINK_CNTL2`; the remaining `LINK_CNTL2` masks and subsequent VF4 `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions are outside this range.
- The generated naming pattern includes double `MASK` suffixes for fields whose hardware names already end in `MASK`, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers must distinguish the register name from the generated field-mask suffix.
- Many fields are write-sensitive hardware controls: BARs, bus mastering, memory access, interrupt enable/disable, FLR initiation, link retraining, completion timeout control, AER masks/severity, ATS enable, and ARI control. Incorrect read-modify-write masking can alter unrelated PCIe configuration bits.
- Error-status, mask, severity, and log registers share similar field names across multiple VF instances. Copy/paste or script-generated drift could route a VF2 operation through VF3/VF4 masks or vice versa without compile-time type checking.
- Multi-bit fields expose bit width only, not valid encodings or units. Payload size, read request size, ASPM, link speed, link width, completion timeout, OBFF, deemphasis, function group, and capability pointer values require PCIe spec and AMD hardware context.
- This header does not document access ordering or virtualization ownership. Some fields may be read-only, write-one-to-clear, hypervisor-controlled, or shadowed for SR-IOV virtual functions in ways not visible from masks alone.

## Unresolved Cross-Chunk References

- Lines before 29354 contain the beginning of VF1's block, including at least `DEVICE_ID` and the first `COMMAND` shift macros needed to describe VF1 completely.
- Lines after 31785 continue VF4 `LINK_CNTL2` masks, then likely define VF4 `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields to match the complete VF2/VF3 pattern.
- Companion NBIO 2.3 offset/base-index headers are required to bind these field definitions to actual BIF config-space register addresses.
- Driver source outside this generated header is required to resolve legal values, register access permissions, SR-IOV virtualization behavior, write-clear semantics, polling/timeout expectations, and any sequencing around FLR, link retraining, AER handling, ATS, or ARI enablement.


### chunk_5eafa08a286f_0014 lines 31786-34220

# Chunk Research: chunk_5eafa08a286f_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 31786-34220

## Scope

This chunk is part of a generated AMDGPU NBIO 2.3 ASIC register shift/mask header. It exports C preprocessor constants only; there are no functions, structs, enums, storage definitions, includes, or executable statements in this line range. The visible constants describe bit positions and bit masks for PCI/PCIe configuration-space style registers under `BIF_CFG_DEV0_EPF0_VF*`, covering virtual functions VF4 through VF8.

The chunk starts inside the tail of the VF4 block, contains complete VF5 and VF6 blocks, contains almost all of VF7, and ends shortly after the VF8 block begins.

## APIs And Exports

The public API surface is the set of `#define` macros consumed by other driver code that reads, writes, or composes NBIO/BIF configuration registers. Each register field is generally emitted as two macros:

- `<REGISTER>__<FIELD>__SHIFT`: zero-based bit offset for the field.
- `<REGISTER>__<FIELD>_MASK`: pre-shifted mask for the field.

Visible macro families:

- `BIF_CFG_DEV0_EPF0_VF4_*`: 292 macros in this chunk. The VF4 portion starts at `LINK_CNTL2` mask tail lines 31786-31789, then continues with `LINK_STATUS2`, MSI/MSI-X capability fields, vendor-specific capability fields, Advanced Error Reporting fields, TLP/header logging fields, ATS fields, and ARI fields through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF5_*`: 614 macros. This is a complete visible address block beginning at line 32120, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF6_*`: 614 macros. This is a complete visible address block beginning at line 32816, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF7_*`: 614 macros. This is a complete visible address block beginning at line 33512, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF8_*`: 9 macros. The chunk opens the VF8 address block at line 34208 and includes `VENDOR_ID`, `DEVICE_ID`, and the first five `COMMAND` field shifts.

Register groups visible for full VF5/VF6/VF7 blocks include:

- Basic PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, and latency grant fields.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, and corresponding 64-bit variants; `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability fields: vendor-specific capability header/scratch fields, Advanced Error Reporting capability and status/mask/severity fields, header log and TLP prefix log fields, ATS capability/control fields, and ARI capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Macros are grouped under comment headers naming each register.
2. Each register group lists `__SHIFT` macros first, followed by matching `_MASK` macros.
3. Full virtual-function blocks repeat the same register group order for VF5, VF6, and VF7.
4. The file-level include guard exists outside this chunk; this slice relies on that outer header context.

Driver code that includes this header will use these macros in its own control flow, typically by masking and shifting register values or by constructing write values. That consuming logic is not visible here.

## State And Data Model

The chunk has no mutable state. It models hardware state through constants:

- Single-bit fields use masks such as `0x0001L`, `0x0020L`, or `0x8000L`.
- Multi-bit fields use masks spanning contiguous bit ranges, such as `COMMAND` enable bits, PCIe payload/read-request sizes, link widths/speeds, OBFF encodings, error pointer fields, MSI/MSI-X table sizes, and capability-list pointers.
- 32-bit registers or logs often use `0xFFFFFFFFL`, including BARs, scratch registers, MSI masks/pending bits, AER header logs, and TLP prefix logs.
- The VF5/VF6/VF7 blocks are structurally identical in this chunk, implying a generated per-virtual-function register map where the VF number is encoded in the macro prefix rather than in a parameterized API.

The hardware-visible state described by these macros includes PCI command/status bits, PCIe link training/equalization state, MSI/MSI-X state, AER uncorrectable/correctable error state and masks, ECRC controls, ATS enablement, and ARI function-group controls.

## Dependencies

Visible dependencies are compile-time and convention-based:

- C preprocessor support for macro substitution.
- The outer include guard `_nbio_2_3_SH_MASK_HEADER`, defined near the top of the file outside this chunk.
- Companion register address headers are likely required by consumers, because this file provides only field shifts and masks, not register offsets. The corresponding address definitions are outside this chunk.
- Consumers must know the AMDGPU register access helpers and field helper idioms used elsewhere in the driver, such as masking with `_MASK` and shifting by `__SHIFT`. Those helpers are not defined here.
- The semantic meaning of fields depends on PCI/PCIe specifications and AMD NBIO/BIF hardware documentation; this generated header only encodes field positions.

No local header includes, external symbols, or type dependencies appear within lines 31786-34220.

## Risks And Edge Cases

- The chunk begins mid-register: lines 31786-31789 are only the mask tail for `BIF_CFG_DEV0_EPF0_VF4_LINK_CNTL2`; the associated comment and shift macros are in the previous chunk. A per-file merge must join this with the prior chunk to avoid presenting VF4 `LINK_CNTL2` as incomplete.
- The chunk ends mid-register: VF8 `COMMAND` begins at line 34215 but only shift macros through `MEM_WRITE_INVALIDATE_EN` are included by line 34220. The remaining VF8 `COMMAND` shifts and all masks continue in the next chunk.
- The generated macro names are very long and differ mainly by VF number or by `STATUS`/`MASK`/`SEVERITY`; copy/paste or generated-data drift would be hard to spot manually. Consumers rely on exact spelling.
- Several macros have repeated words by convention, such as `*_MASK_MASK`, because the field name itself contains `MASK`. This is intentional in generated register headers but can look suspicious to manual reviewers.
- Numeric literals use the `L` suffix. On kernel-supported C targets this is normal, but consumers should avoid assumptions about signedness beyond the intended bitmask use.
- Any mismatch between `_SHIFT` and `_MASK` values would silently produce incorrect field extraction or writes. This chunk is not self-validating.
- VF5/VF6/VF7 duplicate layouts suggest generated consistency, but the chunk does not prove that the matching register address offsets exist or that all VFs are implemented on every ASIC variant.

## Unresolved Cross-Chunk References

- VF4 begins before this line range. Earlier chunks should cover the start of the `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp` address block and all VF4 PCI/PCIe fields before the `LINK_CNTL2` mask tail seen here.
- VF4 `LINK_CNTL2` is split: this chunk contains only masks for `XMIT_MARGIN`, `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS`; prior lines contain the register header and the corresponding shift macros.
- VF8 continues after this line range. Later chunks should cover the remainder of `BIF_CFG_DEV0_EPF0_VF8_COMMAND`, its masks, and the rest of the VF8 register-map block.
- File-level include guard closure and any following address blocks are outside this chunk.
- The merged report should reconcile this `_sh_mask.h` file with companion address-offset headers and actual AMDGPU call sites if whole-file dependency analysis requires concrete users of these macros.


### chunk_48b2d3810097_0015 lines 34221-36651

# Chunk Research: chunk_48b2d3810097_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` lines 34221-36651.

## Scope

This chunk is a generated AMD NBIO 2.3 register bitfield header slice. It contains preprocessor definitions only: 2,149 `#define` entries, split into 1,075 `__SHIFT` macros and 1,074 `*_MASK` macros. There are no C functions, structs, storage objects, or runtime branches in the range.

The visible address block is `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`, describing PCI configuration-space and PCIe extended-capability bitfields for device 0, endpoint function 0 virtual functions. The chunk starts inside `VF8_COMMAND`, covers the rest of VF8, all of VF9 and VF10, and ends inside `VF11_LINK_CNTL2`.

## API Surface

The API exposed by this chunk is a flat macro namespace consumed by C code that includes `nbio_2_3_sh_mask.h`:

- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit position for packing or extracting a field.
- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK` gives the field mask.

Virtual-function coverage in this line range:

- `VF8`: tail of `COMMAND` plus `STATUS` through `PCIE_ARI_CNTL`.
- `VF9`: complete register mask/shift sequence from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF10`: complete register mask/shift sequence from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF11`: `VENDOR_ID` through the `__SHIFT` entries for `LINK_CNTL2`; matching `LINK_CNTL2` masks begin just after this chunk.

Major register families repeated for the covered virtual functions:

- Conventional PCI config header: vendor/device ID, command/status, revision and class code bytes, cache line, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem/vendor adapter ID, ROM BAR, capability pointer, legacy interrupt line/pin, and min/max latency.
- PCIe capability: capability list header, PCIe capability flags, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X: MSI capability list/control, message address/data/mask/pending fields for 32-bit and 64-bit layouts, MSI-X capability list/control, table offset/BIR, and PBA offset/BIR.
- Vendor-specific PCIe extended capability: enhanced capability list fields, vendor-specific header fields, and two vendor-specific payload registers.
- Advanced Error Reporting: AER enhanced capability list, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control fields, header log dwords, and TLP prefix log dwords.
- ATS and ARI extended capabilities: ATS enhanced capability list/capability/control and ARI enhanced capability list/capability/control fields.

## Control Flow

There is no executable control flow in the chunk. All behavior occurs in downstream driver code after preprocessing. Expected use patterns are:

- Compose a field value for a config-space write with `(value << SHIFT) & MASK`.
- Extract a field from a read register value with `(reg & MASK) >> SHIFT`.
- Test single-bit status or capability fields directly using the mask.
- Use status, mask, and severity fields to classify PCIe/AER conditions or to suppress selected reporting paths.

The repeated VF8-VF11 pattern implies downstream code can select an offset from `nbio_2_3_offset.h` and pair it with the corresponding shift/mask macro from this header for a specific virtual function. This chunk itself does not select the VF, perform reads/writes, or enforce any ordering.

## State Represented

The macros describe hardware-visible PCIe configuration state rather than C state:

- Endpoint identity and layout: vendor ID, device ID, revision, class/subclass/programming interface, header type, BARs, ROM BAR, subsystem IDs, and capability pointer.
- Command and status state: I/O and memory access enable, bus mastering, SERR, interrupt disable, immediate readiness, interrupt status, capability list presence, target/master abort indicators, system error, and parity error status.
- PCIe advertised capabilities: maximum payload support, phantom functions, extended tags, L0s/L1 latency, role-based error reporting, slot power fields, FLR capability, supported link speeds, link width, ASPM-related capabilities, OBFF, LTR, atomics, ten-bit tags, FRS, crosslink support, DRS-related fields, and 8 GT/s equalization status.
- PCIe controls: error reporting enables, relaxed ordering, max payload/read request size, extended tag, no-snoop, FLR initiation, completion timeout policy, ARI forwarding, atomic op request/egress controls, IDO, LTR, emergency power reduction request, OBFF, end-to-end TLP prefix blocking, link disable/retrain/common-clock/interrupt controls, and target link speed/compliance controls.
- Interrupt message state: MSI enable, multiple-message capability/enable, 64-bit MSI support, per-vector masking, MSI address/data/mask/pending registers, MSI-X table and PBA metadata.
- AER state: data link, surprise-down, poison, flow-control, completion timeout, completer abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, uncorrectable internal, MC blocked, atomic egress blocked, TLP prefix blocked, correctable receiver/bad TLP/DLLP/replay/timer/advisory/internal/header-log-overflow errors, header log contents, and TLP prefix log contents.
- ATS/ARI state: capability IDs/versions/next pointers, invalidation queue depth, STU, ATC enable, ARI function group capability/enablement, and next-function number.

## Dependencies

This header slice is only one part of the generated register interface:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the matching `cfgBIF_CFG_DEV0_EPF0_VF8_0_*`, `VF9_0_*`, `VF10_0_*`, and `VF11_0_*` config offsets.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h` supplies reset/default values for these same VF config registers.
- The file-level include guard and copyright/header context are outside this chunk near the top of `nbio_2_3_sh_mask.h`.
- Direct include users in the AMDGPU tree include `amdgpu/nbio_v2_3.c`, `amdgpu/mxgpu_nv.c`, and SMU11 power-management files such as `navi10_ppt.c` and `sienna_cichlid_ppt.c`. Exact runtime use of these VF8-VF11 constants was not visible in this chunk.
- Hardware semantics, access permissions, write-one-to-clear behavior, reset side effects, and PCIe capability-chain rules are not encoded in the macros and must come from AMD NBIO/PCIe documentation or companion generated metadata.

## Risks

- Chunk boundary risk: the range begins after the first `VF8_COMMAND` shift definitions and ends before the `VF11_LINK_CNTL2` mask definitions, so neither boundary register is complete in this report.
- Generated macro names are global C preprocessor symbols. Any duplicate or stale generated name can silently affect driver compilation or field selection.
- Shift/mask constants are untyped integer literals using the `L` suffix. Consumers must avoid accidental sign/width assumptions when combining them with 32-bit register values.
- The repeated VF blocks are highly regular. A single copied bit-position error would be hard to notice in review but could affect only one virtual function, causing asymmetric SR-IOV behavior.
- Several fields control or report disruptive hardware state, including bus mastering, memory access, FLR initiation, link disable/retrain, completion timeout, AER masks/severity, MSI/MSI-X masking, ATS ATC enable, and ARI forwarding. Misuse can lead to lost interrupts, bad PCIe capability advertisement, failed VF reset, incorrect error handling, or broken DMA reachability.
- The header documents field layout only. It does not say whether status bits are sticky, read-clear, write-one-to-clear, reserved-on-write, or hardware-owned.

## Unresolved Cross-Chunk References

- Previous chunk: contains the `addressBlock` comment for `VF8` and the beginning of `BIF_CFG_DEV0_EPF0_VF8_COMMAND`, including `IO_ACCESS_EN` through `MEM_WRITE_INVALIDATE_EN` shift definitions.
- Next chunk: contains the remaining `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` mask definitions, `VF11_LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, ARI fields, and likely following virtual-function blocks.
- Earlier/later chunks of the same file are needed to see whether VF0-VF7 and VF12+ follow the same generated layout and to identify any exceptions in the virtual-function sequence.
- Companion offset/default headers must be correlated before using these constants in code changes, because this chunk provides bit layout but not register addresses or reset values.


### chunk_ea7caaebd060_0016 lines 36652-39082

# Chunk Research: chunk_ea7caaebd060_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 36652-39082

## Scope

This chunk is part of AMD NBIO 2.3's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, runtime branches, storage definitions, or direct MMIO accesses in this line range.

The visible namespace is the PCIe/BIF configuration mask surface for virtual functions under `BIF_CFG_DEV0_EPF0_VF*`. The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2`, covers the remainder of VF11's PCIe extended capability fields, contains complete VF12 and VF13 configuration blocks, contains almost all of VF14, and ends at the first shift macro for VF15 `VENDOR_ID`.

## APIs And Register Macro Surface

The practical API exposed by this chunk is a generated macro contract consumed by AMDGPU/NBIO register helpers and any code that needs to compose or extract PCI/PCIe configuration-space fields for SR-IOV-style virtual functions.

VF11 coverage is a tail segment:

- `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` tail masks for target link speed, compliance entry, hardware autonomous speed disable, selectable de-emphasis, transmit margin, modified compliance, compliance SOS, and compliance de-emphasis.
- `BIF_CFG_DEV0_EPF0_VF11_LINK_STATUS2`, MSI, MSI-X, vendor-specific enhanced capability, advanced error reporting, ATS, and ARI register field masks and shifts.

VF12 and VF13 are full repeated blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`:

- Standard PCI configuration identity and header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, six BAR-style `BASE_ADDR_*` registers, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- PCIe capability list and base PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: MSI capability pointer and message control, message address low/high, message data, per-vector masks/pending bits, 64-bit message data/mask/pending aliases, MSI-X message control, table location, and PBA location.
- PCIe vendor-specific capability fields: enhanced capability header, VSEC header, and two full-width scratch registers.
- PCIe Advanced Error Reporting fields: enhanced capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log dwords, and four TLP prefix log dwords.
- ATS and ARI extended capability fields: ATS capability/control and ARI enhanced capability/capability/control.

VF14 repeats the same surface from `VENDOR_ID` through `PCIE_ARI_CNTL`, except the chunk boundary ends before any subsequent VF14 continuation or VF15 block beyond `VF15_VENDOR_ID__VENDOR_ID__SHIFT`.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers select these macros by register and field name, then combine masks and shifts with address definitions from companion NBIO headers to perform reads, writes, read-modify-writes, field extraction, polling, or interrupt/error handling elsewhere.

The field names imply the hardware control paths used by code outside this header:

- Standard PCI config control enables memory access, I/O access, bus mastering, SERR, parity response, fast back-to-back, and interrupt disable bits.
- PCIe device/link programming controls payload size, read request size, relaxed ordering, no-snoop, extended tags, function-level reset initiation, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, link retraining, link disable, common clock, link bandwidth interrupts, target link speed, and compliance controls.
- Status paths expose PCI error bits, pending transactions, link training and negotiated speed/width, link equalization phases, downstream component presence, DRS message receipt, and AER correctable/uncorrectable error conditions.
- Interrupt capability paths expose MSI/MSI-X enablement, vector count fields, message addresses/data, table/PBA BAR indicators, mask bits, and pending bits.
- Extended capability paths expose vendor-specific scratch fields, AER logs, ATS enable/STU, and ARI function-group controls.

Actual sequencing, locking, device reset timing, PCI config access rules, and error recovery live in AMDGPU/NBIO implementation code outside this generated mask header.

## State

The chunk defines hardware state layout, not software-owned state. Important state classes include:

- PCI identity and configuration state: vendor/device IDs, revision/class codes, header/BIST fields, BAR and ROM base fields, subsystem IDs, capability pointers, interrupt routing fields, and command/status bits.
- PCIe capability state: maximum payload and link capabilities, FLR capability, link speed/width capability and status, ASPM/power-management fields, role-based error reporting, captured slot power, completion timeout support, LTR/OBFF support, atomic operation support, 10-bit tag support, emergency power reduction, and FRS support.
- PCIe control state: error-reporting enables, payload/request sizing, relaxed ordering, no-snoop, FLR request, completion-timeout disable/value, ARI forwarding, atomic operation request/egress blocking, IDO enablement, LTR enablement, OBFF enablement, link retrain/disable, autonomous speed/width disable, and compliance-mode controls.
- Interrupt state: MSI/MSI-X capability IDs and next pointers, MSI enable/count/64-bit/per-vector masking, message address/data, vector masks and pending bits, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Error reporting state: AER uncorrectable and correctable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, replay rollover/timer, advisory nonfatal, and header-log overflow.
- ATS/ARI state: ATS invalidate queue depth, page-aligned request and global invalidate support, STU, ATC enable, ARI MFVC/ACS function-group capability/enable bits, function group, and next function number.

## Dependencies

This fragment depends directly only on the C preprocessor and the surrounding header context, but the constants are useful only with matching AMD NBIO 2.3 register definitions.

Key external dependencies are:

- The companion NBIO 2.3 register offset/address header that defines the corresponding `BIF_CFG_DEV0_EPF0_VF*` register addresses.
- AMDGPU/NBIO register accessor helpers that expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- PCI/PCIe and SR-IOV configuration handling code that maps these virtual-function config blocks to actual hardware functions.
- Hardware register-generation inputs or AMD register specifications for reset values, access types, write-one-to-clear behavior, reserved-bit policy, and VF-specific availability.

The repeated VF12/VF13/VF14 structure indicates a generated per-virtual-function template. Consumers must pair each macro with the same VF instance's register address macro; this header alone does not enforce that pairing.

## Risks

- A wrong shift or mask in this generated data compiles cleanly and can silently program or decode the wrong PCIe config bit.
- The chunk begins mid-register at `VF11_LINK_CNTL2`, so the full field set for that register is split across chunks.
- The chunk ends at `VF15_VENDOR_ID__VENDOR_ID__SHIFT`; the matching `VF15_VENDOR_ID__VENDOR_ID_MASK` and the rest of VF15 are outside this chunk.
- Fields whose hardware names include `MASK` generate identifiers ending in `_MASK_MASK`, for example error-mask registers. String tooling must distinguish the field name from the generated mask suffix.
- Several fields are status, mask, severity, log, enable, or request bits. The macro names do not encode access semantics such as read-only, write-one-to-clear, sticky status, reserved bits, or required polling delays.
- `0x80000000L`, `0xFFF00000L`, and other high-bit `L`-suffixed masks should be used through existing register helpers to avoid signedness-sensitive arithmetic or ad hoc type assumptions.
- The VF blocks are highly repetitive. Manual edits, search/replace, or generated-report merging can easily mix VF12, VF13, VF14, and neighboring VF11/VF15 symbols.

## Unresolved Cross-Chunk References

- Lines before 36652 contain the earlier fields of `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` and prior VF11 register groups.
- Lines after 39082 contain the rest of `BIF_CFG_DEV0_EPF0_VF15_VENDOR_ID` and subsequent VF15 configuration registers.
- Register offsets, reset values, access permissions, and side-effect semantics are not present in this `*_sh_mask.h` fragment and must be resolved from companion generated headers and AMDGPU/NBIO implementation code.
- Runtime users of these macros are not visible here; sequencing and behavior are inferred from field names and standard PCIe/NBIO generated-header conventions.


### chunk_08064d4f30ee_0017 lines 39083-41512

# Chunk Research: chunk_08064d4f30ee_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 39083-41512

## Scope

This chunk is a generated-style slice of the NBIO 2.3 shift/mask header. It contains only C preprocessor constants for PCI/PCIe configuration-space bitfields on NBIF0 device 0 endpoint function 0 virtual functions. There are no functions, structs, enums, storage objects, include directives, conditionals, loops, or executable statements in the requested range.

The range covers the tail edge of the `VF15_VENDOR_ID` definition, nearly all of `BIF_CFG_DEV0_EPF0_VF15`, complete `BIF_CFG_DEV0_EPF0_VF16` and `BIF_CFG_DEV0_EPF0_VF17` address blocks, and the beginning of `BIF_CFG_DEV0_EPF0_VF18` through part of `LINK_CAP2`. Within the requested lines there are 2,147 `#define` entries: 1,075 `__SHIFT` constants and 1,072 `_MASK` constants. The imbalance is a chunk-boundary effect: line 39083 includes `VF15_VENDOR_ID__VENDOR_ID_MASK` while its matching shift is on line 39082, and the chunk ends after only the first three `VF18_LINK_CAP2` masks.

## APIs And Data Defined

The exported API is the AMDGPU register-field macro naming convention:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for a field.
- `REGISTER__FIELD_MASK` gives the bit mask for the field, usually with an `L` suffix.
- Consumers pair these definitions with matching config-space offset macros from `nbio_2_3_offset.h` and token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`.

The visible register families repeat a PCIe virtual-function configuration layout:

- `VF15`: starts in this chunk with `VENDOR_ID` mask only, then defines `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, BARs 1-6, CIS pointer, subsystem adapter ID, ROM base address, interrupt line/pin, min grant/max latency, PCIe capability registers, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, AER registers, header/TLP-prefix logs, ATS capability/control, and ARI capability/control.
- `VF16`: complete address block in this range, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF17`: complete address block in this range, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF18`: begins at its address block and continues through conventional PCI config fields, PCIe capability registers, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and the first part of `LINK_CAP2`. The rest of `LINK_CAP2` and later VF18 capability registers are outside the requested range.

Key field groups include:

- PCI command/status controls: I/O, memory, bus mastering, SERR, interrupt disable, capability-list presence, parity and abort status, and DEVSEL timing.
- Identity/classification fields: vendor ID, device ID, revision, program interface, subclass, base class, header type, and BIST bits.
- Addressing fields: six base-address registers, ROM base, CardBus CIS pointer, subsystem vendor/device ID, MSI address/data/mask/pending fields, MSI-X table and PBA fields.
- PCIe capability fields: device type, slot implemented flag, interrupt message number, max payload support/size, extended tag, phantom function, no-snoop, relaxed ordering, FLR, link speed/width, ASPM/PM support, clock power management, link retrain/disable/status, link bandwidth notifications, link status 2 equalization flags, and PCIe 2.0+ device/link control fields.
- Error-reporting fields: AER enhanced capability list, uncorrectable error status/mask/severity bits, correctable error status/mask bits, advanced error capability/control, ECRC generation/check controls, multiple-header logging, completion timeout logging, and header/TLP prefix log data.
- Virtualization/IOMMU related capability fields: ATS capability/control fields such as invalidation queue depth, page-aligned request, global invalidate support, STU, and ATC enable; ARI capability/control fields for MFVC/ACS groups, next function number, and ARI function group.

## Control Flow

There is no local runtime control flow. This header only contributes compile-time constants used by other C code to construct masks, extract fields, or encode writes to PCI/PCIe configuration registers.

Typical consuming flow:

1. A NBIO 2.3 consumer includes `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. The caller names a register and field through a helper macro or direct bit operation.
3. The helper token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header.
4. The resulting value is used with the matching `cfg...` offset macro and the driver's MMIO or config-space access path.

This chunk can affect control decisions indirectly. Fields such as PCI command enable bits, status/error bits, AER status bits, link training/status bits, transactions-pending status, FLR initiation, ATS enable, ARI forwarding, MSI/MSI-X controls, and link bandwidth notifications may be used by driver code or firmware-mediated paths to decide whether to enable capabilities, mask errors, poll for state transitions, or report hardware faults.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware-owned state layout.

Consumers using these definitions may read or modify PCIe virtual-function configuration state, including memory/bus-master enables, interrupt disable state, BAR contents, MSI/MSI-X delivery configuration, PCIe payload/read-request sizing, link power-management controls, link retrain/disable behavior, AER masks and severity routing, ATS translation behavior, and ARI function-group controls. Incorrect constants in this header would not fail locally; they would silently shift reads/writes to the wrong bit positions when the macros are consumed.

For `VF15`, `VF16`, and `VF17`, the chunk provides a mostly complete capability layout from conventional PCI config through ATS/ARI. For `VF18`, state coverage is intentionally incomplete at the end of the range, so any analysis of VF18 MSI/MSI-X, vendor-specific, AER, ATS, or ARI state must continue in the following chunk.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. It provides `cfgBIF_CFG_DEV0_EPF0_VF15_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF16_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF17_0_*`, and `cfgBIF_CFG_DEV0_EPF0_VF18_0_*` config offsets corresponding to these field layouts.
- Direct local include sites for this NBIO 2.3 shift/mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related AMDGPU config/MMIO helpers provide token-pasting and access behavior. This file only supplies field constants.
- PCI, PCI Express, SR-IOV, ATS, ARI, MSI/MSI-X, and AER architectural definitions are external semantic dependencies. The header names fields but does not specify legal sequencing, reset values, access permissions, write-one-to-clear behavior, or virtualization policy.
- The address-block comments identify NBIF0 VF blocks. Other instances and similarly named `_1` blocks appear elsewhere in the oversized generated file, so consumers must use the matching offset namespace and instance for the intended hardware block.

## Risks And Invariants

- Macro names are API. A typo, dropped underscore, suffix change, or mismatched register prefix can break token-pasting consumers at compile time or route a direct bit operation to a wrong constant.
- Each field's shift and mask must remain synchronized. A correct-looking mask with the wrong shift, or vice versa, can silently encode a different field.
- The repeated `VF15`, `VF16`, `VF17`, and `VF18` layouts are highly mechanical. Copy-generation mistakes are easy to miss because many fields share identical masks across functions.
- Boundary-local completeness checks must account for adjacent chunks. The requested range begins after `VF15_VENDOR_ID__VENDOR_ID__SHIFT` and ends before the remaining `VF18_LINK_CAP2` masks and following VF18 registers.
- Some fields have names that include `MASK` as part of the PCIe AER field name, producing constants such as `...PCIE_UNCORR_ERR_MASK__DL_PROTOCOL_ERR_MASK_MASK`. This double `MASK` spelling is intentional under the generator convention and should not be normalized by hand.
- Error and control fields can have side effects when written by consumers. Examples include AER status bits, FLR initiation, link retrain/disable, ATS enable, MSI/MSI-X enable/mask bits, and PCI command bits.
- Reserved or unusually named fields, such as `DRS_SUPPORTEDRESERVED`, should not be interpreted as safe to write solely from this header. Hardware documentation and existing driver sequences are required.
- Masks use `L`-suffixed integer constants, including full-width `0xFFFFFFFFL` values. Consumers should preserve the expected integer width/sign assumptions when porting or refactoring helper logic.

## Unresolved Cross-Chunk References

- Line 39082, immediately before the requested range, contains `BIF_CFG_DEV0_EPF0_VF15_VENDOR_ID__VENDOR_ID__SHIFT`; this chunk contains only the matching mask.
- Lines before 39083 also contain the `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp` marker and the end of the preceding `VF14` block.
- Lines after 41512 complete `BIF_CFG_DEV0_EPF0_VF18_LINK_CAP2` with `LOWER_SKP_OS_RCV_SUPPORT`, `RTM1_PRESENCE_DET_SUPPORT`, `RTM2_PRESENCE_DET_SUPPORT`, and `DRS_SUPPORTEDRESERVED` masks, then continue with `VF18_LINK_CNTL2`, `VF18_LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- The file-level license, include guard, earlier NBIO register families, later NBIO register families, and final `#endif` are outside this range.
- The offset header is required to map these field layouts to actual config offsets; this chunk alone cannot identify the numeric register address used by an access path.
- Runtime sequencing, polling timeouts, reset behavior, access restrictions, and hardware/firmware ownership rules are not represented in this macro-only slice.


### chunk_26ad6b02149f_0018 lines 41513-43940

# Chunk Research: chunk_26ad6b02149f_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 41513-43940

## Scope

This chunk is a generated C preprocessor register field header for AMD NBIO 2.3 BIF configuration space masks and shifts. It contains no functions, structs, storage definitions, or executable statements. Its API surface is the set of `#define` constants named as:

`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

The chunk starts inside the VF18 PCIe capability register group, covers complete VF19 and VF20 address blocks, and ends inside the VF21 ARI capability group.

## Register API Surface

The visible virtual function coverage is:

- VF18: partial tail of `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`, beginning with the final masks for `LINK_CAP2`, then covering `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, vendor-specific PCIe capability, AER, ATS, and ARI registers through `PCIE_ARI_CNTL`.
- VF19: complete `nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp` block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF20: complete `nbio_nbif0_bif_cfg_dev0_epf0_vf20_bifcfgdecp` block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF21: partial `nbio_nbif0_bif_cfg_dev0_epf0_vf21_bifcfgdecp` block, from `VENDOR_ID` through the first mask in `PCIE_ARI_CAP`.

The macros expose bit positions and masks for standard PCI configuration fields:

- Identification and command/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class registers, cache line, latency, header, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: MSI capability list/control/address/data/mask/pending registers and MSI-X capability list/control/table/PBA registers.
- Vendor-specific PCIe capability: enhanced capability list, VSEC header, and two scratch registers.
- Advanced Error Reporting: AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log words, and TLP prefix log words.
- Address translation and routing capabilities: ATS enhanced capability/cap/control and ARI enhanced capability/cap/control. VF21's ARI cap is incomplete in this chunk.

## Control Flow

There is no runtime control flow. The effective "flow" is textual inclusion by C/C++ translation units that need these generated bit constants. Call sites are expected to combine a register value with the matching `_MASK` and `_SHIFT` macros for field extraction or update.

The chunk follows a repeated declaration order per VF address block. For the complete VF19 and VF20 blocks, the sequence is conventional PCI header fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific extended capability fields, AER fields, ATS fields, and ARI fields. VF18 and VF21 are partial because the chunk boundary cuts through larger generated output.

## State

This chunk defines compile-time constants only. It introduces no mutable state, no static data, and no symbols with linkage.

State represented by the macros lives in hardware registers, not in this header. The field names indicate PCIe state such as command enables, error statuses, link status, MSI/MSI-X configuration, AER logs, ATS enablement, and ARI grouping. Consumers must use the proper register address definitions from companion headers when reading or writing hardware.

## Dependencies

The macros depend on naming and layout consistency with companion AMD register headers, typically address-offset headers for the same ASIC/IP block. This file supplies field masks and shifts only; it does not define register addresses or access helpers.

The generated constants are consumed through the C preprocessor and therefore depend on include order only to the extent that users include this file or a wrapper before referencing the macro names. There are no in-file includes visible in this chunk.

The underlying semantic dependency is the NBIO 2.3 hardware register specification for `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp` through `vf21_bifcfgdecp`. The repeated VF layout implies that drivers can use corresponding VF-specific register address macros plus these masks/shifts to access per-virtual-function PCIe configuration fields.

## Risks

- Because this is generated hardware-interface data, any incorrect mask or shift can silently corrupt field extraction or writes. The most sensitive fields in this chunk include command bits, bus mastering, MSI/MSI-X enable/mask bits, AER status/mask/severity bits, ECRC enables, ATS enablement, and ARI controls.
- Macro names are long and highly repetitive. Manual edits are error-prone, especially across VF19/VF20/VF21 copies where the same register fields differ only by VF number.
- Masks use `L`-suffixed constants. On normal kernel-supported targets this is expected, but consumers should still treat them as register-width constants and avoid signed arithmetic surprises in ad hoc code.
- The chunk boundary leaves incomplete logical register definitions at both ends. Any per-chunk analysis that assumes all registers are complete would miss the leading VF18 `LINK_CAP2` shift definitions and the trailing VF21 `PCIE_ARI_CAP` remaining masks plus `PCIE_ARI_CNTL`.
- There are no local compile-time assertions tying `_SHIFT` and `_MASK` values together. Correctness relies on generator accuracy and downstream build coverage.

## Unresolved Cross-Chunk References

- Lines before 41513 contain the beginning of the VF18 block, including `DEVICE_CNTL2`, `DEVICE_STATUS2`, the `LINK_CAP2` comment, and the `LINK_CAP2` shift definitions plus early masks. This chunk starts with the remaining `LINK_CAP2` masks before `LINK_CNTL2`.
- Lines after 43940 complete `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CAP` with `ARI_ACS_FUNC_GROUPS_CAP_MASK` and `ARI_NEXT_FUNC_NUM_MASK`, then define `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CNTL`. The following chunk also begins the VF22 address block.
- The matching register-address definitions are not visible in this chunk. Consumers need the corresponding NBIO 2.3 offset/header files to map these mask/shift macros to actual MMIO or configuration-space offsets.
- Whole-file context is needed to confirm the complete VF range and whether each VF block is generated identically outside this slice.


### chunk_8179f024d232_0019 lines 43941-46373

# Chunk Research: chunk_8179f024d232_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 43941-46373

## Scope

This chunk is a data-only slice of the generated NBIO 2.3 shift/mask header. It defines C preprocessor constants for PCI/PCIe configuration-space register bitfield shifts and masks under the `BIF_CFG_DEV0_EPF0_VF*` namespace. There are no functions, structs, enums, includes, conditionals, or executable statements in this range.

The range contains 2,146 visible `#define` lines. It starts in the tail of the `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_*` capability definitions, then contains complete-looking address-blocks for virtual functions `VF22`, `VF23`, and `VF24`, and ends partway through the `VF25` address-block. The visible address-block comments are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf22_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp`

The visible register-comment counts are one register tail for `VF21`, 79 registers each for `VF22`, `VF23`, and `VF24`, and 37 registers for the beginning of `VF25`.

## APIs And Data Defined

The public API surface is the macro namespace itself. Each field is exposed as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the low-bit position of the field
- `<REGISTER>__<FIELD>_MASK`, the mask for the field within the register value

The only `VF21` material in this chunk is the end of the ARI capability area. It defines `BIF_CFG_DEV0_EPF0_VF21_PCIE_ARI_CNTL` fields for `ARI_MFVC_FUNC_GROUPS_EN`, `ARI_ACS_FUNC_GROUPS_EN`, and `ARI_FUNCTION_GROUP`; the preceding `VF21_PCIE_ARI_CAP` masks are also visible at the first lines, but the `ARI_CAP` comment and shifts begin outside this chunk.

For `VF22`, `VF23`, and `VF24`, the chunk repeats the same generated PCI configuration and PCIe capability layout with only the VF number changed in each macro name. The repeated layout includes:

- PCI header identity and class fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, and `BIST`.
- BAR and legacy configuration fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific and advanced error-reporting fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, `PCIE_VENDOR_SPECIFIC2`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable error status/mask/severity, correctable error status/mask, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

The beginning of `VF25` repeats the same layout from `VENDOR_ID` through `DEVICE_STATUS2`. The requested range ends immediately after `BIF_CFG_DEV0_EPF0_VF25_DEVICE_STATUS2__RESERVED_MASK`, before the rest of the `VF25` capability and interrupt/error/ATS/ARI registers appear.

Field families are standard PCI/PCIe bit layouts. Examples include command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, `INT_DIS`), status bits (`INT_STATUS`, target/master abort flags, parity/system-error flags), device-control fields (`MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `INITIATE_FLR`), link capability/control/status fields (`LINK_SPEED`, `LINK_WIDTH`, `RETRAIN_LINK`, `DL_ACTIVE`), MSI/MSI-X address/table/PBA fields, AER status/mask/severity bits, and ATS/ARI controls.

## Control Flow

There is no runtime control flow in this chunk. The header is a generated compile-time bitfield map.

The expected consuming flow is:

1. AMDGPU/NBIO code includes this shift/mask header together with the matching register offset header.
2. Register access helpers or direct bit manipulation code use the `__SHIFT` and `_MASK` macros to encode field values before writes or decode field values after reads.
3. PCIe configuration, SR-IOV virtual-function setup, interrupt setup, AER handling, ATS setup, and ARI handling code operate on hardware registers using these constants.

Bad values in this chunk would affect control flow indirectly. For example, a wrong `COMMAND__BUS_MASTER_EN_MASK`, `DEVICE_CNTL__INITIATE_FLR_MASK`, `LINK_STATUS__DL_ACTIVE_MASK`, MSI/MSI-X mask, or AER status bit could cause downstream driver code to make the wrong branch or write the wrong hardware bit even though no C branch appears in this header.

## State And Data Effects

The chunk itself has no mutable state, performs no I/O, and allocates no data. Its constants describe hardware state layout for virtual-function PCI configuration spaces.

Hardware state represented by the visible fields includes:

- identity, class, revision, cache/latency, header, BIST, BAR, ROM, subsystem, and interrupt-line/pin fields for `VF22` through the visible part of `VF25`;
- PCI command/status control bits that enable I/O, memory, bus mastering, SERR, and interrupt disable behavior;
- PCIe capability state for payload size, read request size, error reporting enables, FLR, link capabilities, link controls, current link status, link equalization/status2 fields, and newer device capability/control fields such as ARI forwarding, atomic ops, IDO, LTR, OBFF, ten-bit tags, and end-to-end TLP prefix blocking;
- MSI and MSI-X capability state for message control, message addresses/data, per-vector masking, pending bits, table offset/BIR, and PBA offset/BIR;
- PCIe vendor-specific and AER state, including uncorrectable/correctable error status, masks, severity selection, first-error pointer, ECRC controls, multiple-header recording, header logs, and TLP prefix logs;
- ATS and ARI extended capability state, including invalidation queue depth, STU, enable bits, function group capabilities, next function number, and ARI function group control.

Reserved fields, including `DEVICE_STATUS2__RESERVED`, are part of the ABI-like register contract. Consumers should preserve reserved bits in read-modify-write sequences unless the hardware programming guide explicitly says otherwise.

## Dependencies

- This file supplies bit layout only. Register addresses are expected from the matching NBIO 2.3 offset header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`.
- Consumers depend on AMDGPU register access conventions that combine register names with generated `__SHIFT` and `_MASK` suffixes.
- The macro namespace depends on SR-IOV virtual-function naming: `BIF_CFG_DEV0_EPF0_VF21`, `VF22`, `VF23`, `VF24`, and `VF25`. Code that computes VF register names mechanically must keep the VF instance number aligned with the matching offset macros.
- The visible address-block names indicate NBIF0 BIF configuration decode paths. Correct use likely also depends on the matching NBIO/NBIF indexed configuration access path, not only on these masks.
- PCIe capability-list fields (`CAP_ID`, `NEXT_PTR`, enhanced capability `CAP_ID/CAP_VER/NEXT_PTR`) depend on the hardware capability chain being consistent with the corresponding offsets and capability headers.
- AER, ATS, ARI, MSI, and MSI-X semantics come from the PCIe specification and AMD hardware integration; this generated header does not document ordering, side effects, or write-1-to-clear behavior.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. A single mask or shift typo can compile cleanly while causing incorrect PCI configuration, interrupt setup, error handling, or VF reset behavior.
- The repeated `VF22`/`VF23`/`VF24` layouts are intentionally near-identical. Refactoring, deduplicating, or normalizing names would break the macro API because the VF-specific register names are the contract consumed by driver code.
- The range starts mid-definition family. The `VF21_PCIE_ARI_CAP` context begins before line 43941, so this chunk alone cannot validate the complete `VF21` ARI capability block.
- The range ends after `VF25_DEVICE_STATUS2`, not after a complete `VF25` address-block. A chunk-local parser must not conclude that `VF25` lacks `LINK_CAP2`, MSI/MSI-X, AER, ATS, or ARI definitions.
- Some masks are full-width or high-bit values with an `L` suffix, such as BAR/header-log masks and AER masks. Downstream code must avoid unintended signed narrowing or type-size assumptions when combining these constants.
- Fields with similar names across capability versions can have different widths and positions. For example, base PCI status bits, PCIe device status, `DEVICE_STATUS2`, and AER error status are separate registers and must not be mixed.
- Several fields control or report high-impact PCIe behavior: `INITIATE_FLR`, MSI/MSI-X enable/mask bits, AER status/mask/severity bits, ATS enable/STU fields, and ARI forwarding/function-group fields. Incorrect writes can change VF availability, interrupt delivery, error reporting, or address-translation behavior.
- Reserved fields are explicitly present. Treating reserved masks as writable scratch bits risks future hardware incompatibility or undefined register behavior.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of the `VF21` ARI capability definitions, including the full `PCIE_ARI_ENH_CAP_LIST` and the beginning of `PCIE_ARI_CAP`. This chunk only contains the tail of `VF21_PCIE_ARI_CAP` and all of `VF21_PCIE_ARI_CNTL`.
- The following chunk is needed to complete the `VF25` address-block. Based on the complete `VF22`-`VF24` pattern, the missing `VF25` continuation should include `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X, vendor-specific, AER, ATS, and ARI registers.
- Register offsets and address calculation are outside this shift/mask slice and must be resolved from the matching generated offset header.
- Actual callers are outside this chunk, so access ordering, locking, read-modify-write policy, write-1-to-clear handling, and reserved-bit preservation cannot be confirmed from this range alone.
- The generator or hardware register database that produced this file is not visible in this chunk, so instance counts, capability ordering, and field-width authority remain external to the local text.


### chunk_5a20b12786ab_0020 lines 46374-48800

# Chunk Research: chunk_5a20b12786ab_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 46374-48800

## Scope

This chunk is a generated AMD NBIO 2.3 bitfield shift/mask header segment for PCI configuration space registers under `BIF_CFG_DEV0_EPF0` virtual functions. It contains preprocessor definitions only; there are no functions, structs, enums, executable statements, or local algorithms.

The range starts inside the `VF25` register block at `BIF_CFG_DEV0_EPF0_VF25_LINK_CAP2`, includes the tail of `VF25`, then contains complete-looking generated blocks for `VF26` and `VF27`, and ends in the `VF28` block at `BIF_CFG_DEV0_EPF0_VF28_PCIE_ATS_CNTL`. The next visible line after the range begins `VF28` ARI definitions, so `VF28` is not complete in this chunk.

Visible address blocks and boundaries:

- `VF25` tail: no local `addressBlock` comment in-range; begins at `BIF_CFG_DEV0_EPF0_VF25_LINK_CAP2` and runs through `BIF_CFG_DEV0_EPF0_VF25_PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp`: complete repeated virtual-function config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp`: complete repeated virtual-function config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`: starts at `VENDOR_ID` and continues through `PCIE_ATS_CNTL`; `PCIE_ARI_*` definitions continue after the requested line range.

## APIs And Data Defined

- Public API surface is generated C macro constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,142 visible `#define` lines. They define numeric bit positions and masks; no register offsets are defined here.
- `VF25` coverage includes PCIe link capability/control/status 2 fields, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, PCIe Advanced Error Reporting fields, header/TLP prefix log fields, ATS fields, and ARI fields.
- `VF26` and `VF27` each define the same repeated PCI config layout:
  - Standard PCI header fields: vendor/device IDs, command/status, revision/class codes, cache line, latency, header type, BIST, BARs, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
  - PCIe capability fields: capability list header, PCIe capability metadata, device/link capabilities, controls, statuses, and PCIe 2.0 capability/control/status registers.
  - MSI and MSI-X fields: capability list pointers, enable bits, multi-message capability/enable, 64-bit support, per-vector masking capability, message address/data, masks, pending bits, MSI-X table/PBA BIR and offsets, function mask, and enable.
  - Vendor-specific enhanced capability fields: enhanced capability header, vendor-specific header, and two full-width scratch registers.
  - Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
  - ATS and ARI fields: enhanced capability headers, ATS invalidation/page/global support, STU and ATC enable, ARI function group capabilities/enables, and next-function/function-group fields.
- `VF28` repeats the same layout through ATS. Its visible part includes standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP log, TLP prefix log, and ATS definitions, but its ARI definitions are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMDGPU/NBIO register access code and generated register helper layers.

The implied usage flow is:

1. A driver source includes this shift/mask header with the matching NBIO offset header.
2. Register access helpers select a register by symbolic name and use token-pasted `__SHIFT` and `_MASK` constants to encode or decode fields.
3. Read/modify/write helpers clear the masked bits, shift a caller-provided value by the field shift, and write the resulting value to PCI configuration/MMIO-backed hardware registers.
4. Hardware observes configuration changes for SR-IOV virtual functions, PCIe link state, interrupt capabilities, AER reporting, ATS translation behavior, or ARI function routing.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- Consumers can use these definitions to mutate PCI command bits such as I/O access, memory access, bus mastering, parity/SERR behavior, and interrupt disable for `VF26`, `VF27`, and `VF28`.
- PCIe control fields expose stateful hardware behavior: max payload/read request size, relaxed ordering, no-snoop, extended tags, phantom functions, aux power, corrected/nonfatal/fatal/unsupported error reporting, link retraining, common clock configuration, extended sync, hardware autonomous width/speed disable, target link speed, compliance mode, and de-emphasis controls.
- MSI/MSI-X definitions map interrupt delivery state: MSI enable and vector count, 64-bit address/data fields, masks and pending bits, MSI-X enable/function mask, table location, and pending-bit-array location.
- AER definitions expose hardware error state and policy. Status fields report errors; mask fields suppress reporting; severity fields classify uncorrectable errors; capability/control fields expose ECRC generation/checking, multi-header recording, TLP prefix log presence, and completion-timeout logging.
- ATS/ARI fields control or report PCIe enhanced capability state: ATS invalidate queue depth, page-aligned request support, global invalidate support, ATC enable, STU value, ARI multifunction/ACS function group capabilities, next function number, and ARI function group selection.
- Full-width fields such as BARs, scratch registers, header logs, TLP prefix logs, MSI masks, MSI pending bits, and message high address use `0xFFFFFFFFL` masks and are intended to expose entire 32-bit register payloads.

## Dependencies

- The matching register address definitions are expected in the corresponding NBIO 2.3 offset header, likely `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only supplies field layout.
- Consumers depend on AMD register helper macros that combine offsets, shifts, and masks, commonly via generated `REG_GET`, `REG_SET`, `REG_UPDATE`, or equivalent NBIO/AMDGPU accessors.
- The semantic register model depends on PCI/PCIe capability layouts: base PCI config header, PCIe capability structure, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI.
- The SR-IOV virtual-function numbering is encoded in macro names (`VF25` through `VF28`). Call sites or generated tables must select the matching VF instance; the macro layer does not enforce consistency.
- Correctness depends on the external ASIC register database that generated this file. This chunk does not include reset values, access permissions, write-one-to-clear behavior, or side-effect annotations beyond field names.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask compiles cleanly but can read or write the wrong hardware bit.
- Shift/mask pairs must stay synchronized: every `<REGISTER>__<FIELD>__SHIFT` should correspond to the same `<REGISTER>__<FIELD>_MASK` with compatible bit width.
- Repeated VF blocks should preserve identical layouts where hardware repeats the same virtual-function config space. `VF26`, `VF27`, and visible `VF28` definitions appear structurally repeated; generator drift would be difficult to catch by compilation alone.
- The chunk starts at a mid-block boundary. `VF25` standard header, first-generation PCIe capability, and device capability/control/status definitions are in the previous chunk, so a per-file merger must avoid treating this range as a complete `VF25` block.
- The chunk ends at another mid-block boundary. `VF28_PCIE_ARI_ENH_CAP_LIST`, `VF28_PCIE_ARI_CAP`, and `VF28_PCIE_ARI_CNTL` begin after line 48800, so this range cannot validate full `VF28` completeness.
- Status, mask, severity, and clear/control fields are adjacent and similarly named in AER blocks. Consumers must not confuse status bits with mask or severity bits.
- MSI/MSI-X table and PBA fields split BIR and offset into low-bit and upper-bit masks. Incorrect use can point interrupt tables at the wrong BAR or offset.
- PCIe link control/status fields mix writable controls with read-only status-style fields. The header does not encode access type, so misuse is only prevented by higher-level driver knowledge.
- Several fields have reserved or vendor-specific naming, such as `DRS_SUPPORTEDRESERVED`, `RESERVED`, and vendor scratch registers. Call sites should treat these as hardware-contract values rather than self-documenting behavior.

## Unresolved Cross-Chunk References

- The beginning of `VF25` is outside this range. Earlier chunks are needed for `VF25` standard PCI header, original PCIe capability, device capability/control/status, and `DEVICE_CAP2/CNTL2/STATUS2` definitions immediately preceding `LINK_CAP2`.
- The rest of `VF28` is outside this range. The next chunk is needed for `VF28_PCIE_ARI_ENH_CAP_LIST`, `VF28_PCIE_ARI_CAP`, and `VF28_PCIE_ARI_CNTL`.
- Later virtual functions beginning with `VF29` are outside this range and are needed to verify continued repeated block generation.
- Register offsets, base address blocks, access methods, and actual call sites that consume these masks are not present in this shift/mask chunk.
- Hardware reset values, read/write permissions, write-one-to-clear semantics, and SR-IOV policy decisions must be resolved from generated register metadata or driver code outside this source range.


### chunk_db51888f73e0_0021 lines 48801-51472

# Chunk Research: chunk_db51888f73e0_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 48801-51472

## Scope

This chunk is generated AMD NBIO 2.3 register field metadata. It contains C preprocessor `#define` constants for bit shifts and masks, not executable code. The public surface is the macro namespace used by AMDGPU register access helpers to encode and decode NBIO PCI configuration and MSI-X table fields.

The chunk begins at the tail of the `BIF_CFG_DEV0_EPF0_VF28` virtual-function register block, covers complete `VF29` and `VF30` PCI configuration mask blocks, then starts the `nbio_nbif0_pciemsix_0_usb_MSIXTDEC` MSI-X table. It ends inside the `PCIEMSIX_VECT104_MSG_DATA` group.

## APIs and Macro Surface

- Lines 48801-48821 finish the `BIF_CFG_DEV0_EPF0_VF28_PCIE_ARI_*` groups: ARI enhanced capability list, ARI capability, and ARI control fields. These expose `CAP_ID`, `CAP_VER`, `NEXT_PTR`, ARI MFVC/ACS function group capability/enables, next function number, and function group fields.
- Lines 48824-49517 define the full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp` field masks for VF29. The block includes standard PCI config header fields, six BAR registers, subsystem/adapter ID, ROM base, capability pointer, interrupt/min-grant/max-latency fields, PCIe capability fields, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, ATS fields, and ARI fields.
- Lines 49520-50213 define the same complete surface for `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`. The VF30 names and bit layouts mirror VF29 with the `BIF_CFG_DEV0_EPF0_VF30_` prefix.
- Lines 50216-51472 enter `addressBlock: nbio_nbif0_pciemsix_0_usb_MSIXTDEC`. MSI-X vector entries `PCIEMSIX_VECT0` through `PCIEMSIX_VECT103` are complete; each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` groups. `PCIEMSIX_VECT104` is only partially present in this chunk.
- MSI-X vector field shape is uniform: low message address uses `MSG_ADDR_LO` at shift `0x2` with mask `0xFFFFFFFCL`, high address and message data are full 32-bit fields with mask `0xFFFFFFFFL`, and control exposes `MASK_BIT` at bit 0 with mask `0x00000001L`.

## Control Flow and Data Flow

There is no runtime control flow, function dispatch, or local data flow in this chunk. The effective flow is compile-time token expansion:

1. Driver code names a register and field through AMDGPU register helper macros.
2. Token concatenation resolves that request to symbols in this header, such as `BIF_CFG_DEV0_EPF0_VF30_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF30_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
3. The caller combines mask and shift constants with register values read from, or written to, MMIO/config-space registers.

The VF29 and VF30 blocks are generated repetitions. Any behavioral difference between those virtual functions is expected to come from companion address definitions or hardware routing, not from different mask layouts in this chunk.

## State Represented

The macros describe hardware-visible PCIe/NBIO state:

- PCI command/status state: I/O, memory, bus master, SERR, interrupt disable, readiness, capability list, parity, abort, and system-error flags.
- PCI identity and layout state: vendor/device ID, revision/class code, header/BIST, BARs, ROM base, subsystem IDs, capability pointers, and interrupt routing bytes.
- PCIe endpoint capability/control state: max payload/read request sizing, FLR capability/initiation, error-reporting enables/status, relaxed/no-snoop/extended-tag controls, link speed/width, ASPM, clock power management, common clocking, bandwidth notification, and second-generation device/link capability controls.
- MSI and MSI-X capability state: MSI enable/count, 64-bit address capability, per-vector masking capability, message address/data/mask/pending fields, MSI-X table/PBA descriptors, function mask, and MSI-X enable bits.
- Enhanced capability state: vendor-specific headers/data, AER uncorrected/corrected error status/mask/severity, AER control and header/TLP prefix logs, ATS capability/control, and ARI capability/control.
- USB MSI-X table state: per-vector destination address, message data payload, and vector mask bit for vectors visible in this chunk.

## Dependencies

This header section depends on companion NBIO 2.3 register address definitions and the AMDGPU register helper macros that consume `__SHIFT` and `_MASK` pairs. By itself it does not identify register offsets or perform reads/writes.

The bit meanings follow PCI/PCIe architectural capability layouts plus AMD-generated NBIO naming. Consumers must include this file through the correct ASIC-specific include path so the `BIF_CFG_DEV0_EPF0_VF*` and `PCIEMSIX_VECT*` names line up with matching address macros.

## Risks

- Boundary incompleteness: the chunk starts after most VF28 fields and only includes VF28 ARI tail definitions. A per-file summary must merge this with the previous chunk to avoid treating VF28 as ARI-only.
- End boundary incompleteness: line 51472 stops at `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA__SHIFT`; the matching `MSG_DATA_MASK` and vector 104 control fields are in the following lines/chunk.
- Generated repetition risk: VF29 and VF30 are large near-identical generated blocks. A single prefix or field typo would compile only if unused, or could silently target the wrong field if copied into driver logic.
- Register helper assumptions: callers generally require both `__SHIFT` and `_MASK` symbols for a field. Missing one half of a pair breaks token-concatenating helpers at compile time.
- Hardware semantic risk: masks such as `INITIATE_FLR`, AER status bits, MSI/MSI-X enable/function-mask bits, and vector mask bits have side effects when written through real hardware registers. Incorrect use can disrupt PCIe function reset, interrupt delivery, or error handling.
- Integer-width risk: many masks use `L` suffixes and include full-width values such as `0xFFFFFFFFL`. Consumers should keep register values in unsigned 32-bit types to avoid sign or width surprises on nonstandard compilation contexts.

## Unresolved Cross-Chunk References

- Earlier `BIF_CFG_DEV0_EPF0_VF28` config, PCIe, MSI/MSI-X, AER, ATS, and non-ARI fields are outside this chunk.
- Later `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA_MASK`, `PCIEMSIX_VECT104_CONTROL`, and subsequent MSI-X vector entries continue after line 51472.
- Address macros for every field named here are outside this `_sh_mask` slice and must be resolved in the matching NBIO 2.3 register offset/header files.
- Actual read/write call sites and helper macro definitions are outside this chunk, so register access ordering, locking, and runtime validation cannot be determined from these lines alone.


### chunk_7b7e5562cce5_0022 lines 51473-54219

# Chunk Research: chunk_7b7e5562cce5_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 51473-54219

## Scope

This chunk is part of the generated AMD NBIO 2.3 ASIC register shift/mask header. It contains C preprocessor constants only: no functions, types, storage, or executable statements. The exported surface is a large set of `#define` macros whose names encode a hardware register, field name, and whether the value is the field shift or mask.

The line window starts in the middle of an MSI-X vector-table register at `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA_MASK`, then covers the remainder of MSI-X vector entries 104-255, the MSI-X pending-bit-array registers, and a broad `nbio_pcie0_pswusp0_pciedir_p` PCIe port/register block. It ends at the first shift field of `PCIE_LC_BEST_EQ_SETTINGS`, so that final register is incomplete in this chunk.

Within the requested range there are 2,068 `#define` lines: 1,034 `__SHIFT` constants and 1,034 `_MASK` constants across 674 register symbols. The equal counts are incidental because the chunk starts with one orphan mask and ends with one orphan shift.

## APIs And Register Macro Surface

The public API is compile-time availability of register field constants. Consumers combine these constants with companion register-offset macros and AMDGPU register access helpers to build, read, or update 32-bit hardware register values. The dominant macro pattern is:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro families visible in this chunk:

- MSI-X table entries `PCIEMSIX_VECT104` through `PCIEMSIX_VECT255`. Each full vector entry exposes `ADDR_LO.MSG_ADDR_LO`, `ADDR_HI.MSG_ADDR_HI`, `MSG_DATA.MSG_DATA`, and `CONTROL.MASK_BIT` fields. `ADDR_LO` masks preserve DWORD alignment by starting at bit 2, address-high and message-data fields are full 32-bit fields, and control exposes a single mask bit. The chunk begins after the shift for `PCIEMSIX_VECT104_MSG_DATA`.
- MSI-X pending-bit-array registers `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a full-width `PENDING_BITS` field. These represent interrupt pending state for the MSI-X table.
- PCIe port baseline registers `PCIEP_RESERVED`, `PCIEP_SCRATCH`, and `PCIEP_PORT_CNTL`. `PCIEP_PORT_CNTL` includes slave request enable, snoop override, hotplug/PME/power-fault enables, bus-mastering PMI behavior, completion payload sizing, poisoned unsupported-request mode, and max completion payload mode fields.
- PCIe transmit path registers: `PCIE_TX_CNTL`, `PCIE_TX_REQUESTER_ID`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_CNTL_2`, advertised and initial credit registers for posted/non-posted/completion traffic, credit status, and FCU thresholds.
- PCIe flow-control and lane-status registers: `PCIE_P_PORT_LANE_STATUS`, `PCIE_FC_P`, `PCIE_FC_NP`, `PCIE_FC_CPL`, and VC1-specific flow-control credit registers.
- Error, RX, and virtualization controls: `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, RX allocated-credit registers, physical-layer and transaction-layer error injection registers, `PCIEP_SRIOV_PRIV_CTRL`, and `PCIEP_NAK_COUNTER`.
- PCIe link-control and link-training registers: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PSWUSP0_PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LINK_MANAGEMENT_CNTL2`, `PSWUSP0_PCIE_LC_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_CDR_CNTL`, `PCIE_LC_LANE_CNTL`, `PCIE_LC_CNTL3`, `PCIE_LC_CNTL4`, `PCIE_LC_CNTL5`, `PCIE_LC_FORCE_COEFF`, and the start of `PCIE_LC_BEST_EQ_SETTINGS`.

There are no callable C APIs in this chunk. The API contract is that these generated numeric constants match NBIO 2.3 hardware bitfield layout.

## Control Flow

There is no runtime control flow in the chunk. Source order follows hardware register grouping:

1. Continuation of the MSI-X vector table, from the tail of vector 104 through vector 255.
2. MSI-X pending-bit-array registers 0-7.
3. Start of the `nbio_pcie0_pswusp0_pciedir_p` address block.
4. PCIe port, TX sequencing, requester ID, replay, acknowledgement, NOP DLLP, and credit advertisement/initialization/status fields.
5. Flow-control, lane-status, error-control, RX-control, allocated-credit, error-injection, SR-IOV, and NAK-counter fields.
6. Link control, link training, link width, FTS, speed change, LTSSM state, link management, bandwidth-change interrupt/status, CDR, lane corruption, equalization, and forced-coefficient fields.
7. The first `PCIE_LC_BEST_EQ_SETTINGS__LC_BEST_PRESET__SHIFT` define, with the rest of that register outside this chunk.

At runtime, control flow is supplied by code that includes this header and performs register reads/writes. For example, AMDGPU NBIO code uses fields such as `PCIE_LC_CNTL3__LC_DSC_DONT_ENTER_L23_AFTER_PME_ACK_MASK`, while power-management code reads `PSWUSP0_PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK` and shifts it by the corresponding `__SHIFT`. This header only supplies bit positions and masks.

## State Model

The chunk describes hardware register state but owns no software state.

Important hardware state represented here includes:

- MSI-X delivery state: per-vector message address, message data, vector masking, and PBA pending bits.
- PCIe port policy state: slave request enablement, hotplug/PME/power-fault handling, completion payload limits, snoop behavior, and poisoned/unsupported-request handling.
- TX path state: packet packing/flush behavior, request ordering controls, requester ID, vendor-specific DLLP/message fields, outstanding non-posted request limits, transmit and acknowledged sequence numbers, replay count/timer, acknowledgement latency limit, NOP DLLP send/data fields, skid credit limit, and advertised/initial credits for posted, non-posted, and completion traffic.
- Flow-control state: advertised or allocated posted/non-posted/completion data/header credits, VC1 credit variants, current credit-status bits, and FCU thresholds.
- Error and diagnostic state: AER/error-reporting controls, synthetic LCRC/ECRC generation, header-log timers/status, buffer halt status/reset, physical-layer error injection modes, transaction-layer error injection modes, RX/TX NAK counters, and corrupted-lane bitmaps.
- RX path state: ignore masks for IO, byte-enable, message, CRC, config, completion, poisoned, length, payload, traffic-class, unsupported-request, address-translation, PASID/prefix, and timeout conditions; NAK generation; completion timeout behavior; TPH disable; and allocated receive credits.
- SR-IOV state: VF mapping mode and VF preservation behavior when `VFENABLE` is cleared.
- Link and training state: LTSSM training controls, power state, ASPM/L0s/L1/L23 behavior, link reset and recovery triggers, lane width read/target/reconfiguration controls, dynamic lane power behavior, FTS/EIE settings, link speed override/current/target state, speed-change attempts and completion status, bandwidth-change interrupt/status bits, CDR test settings, equalization/de-emphasis settings, local/forced coefficients, and best-equalization reporting started at the chunk boundary.

The constants use `L`-suffixed integer literals. Most fields are subfields of 32-bit hardware registers; some masks are full-width `0xFFFFFFFFL`, and several high-bit fields use masks such as `0x80000000L` or `0xE0000000L`.

## Dependencies And Integration

This header is guarded by `_nbio_2_3_SH_MASK_HEADER` and is generated for NBIO 2.3. It depends on companion generated register-offset headers for actual register addresses and base indices; this file only defines field layout. For this chunk, relevant companion symbols include offsets for `PCIEMSIX_VECT*`, `PCIEMSIX_PBA_*`, `PCIEP_*`, `PCIE_TX_*`, `PCIE_RX_*`, and `PCIE_LC_*` registers.

The macros are integrated through AMDGPU and power-management code that includes NBIO/BIF register headers and uses register helpers to perform masked reads and writes. Visible cross-file consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, which uses `PCIE_LC_CNTL3__LC_DSC_DONT_ENTER_L23_AFTER_PME_ACK_MASK`.
- Other NBIO generation files such as `nbio_v4_3.c`, `nbio_v6_1.c`, `nbio_v6_3_1.c`, and `nbio_v7_4.c`, which use similarly named link-control fields for adjacent ASIC generations.
- PowerPlay hardware managers such as `vega10_hwmgr.c`, `vega12_hwmgr.c`, and `vega20_hwmgr.c`, which read `PSWUSP0_PCIE_LC_SPEED_CNTL__LC_CURRENT_DATA_RATE_MASK` with its shift to determine current PCIe data rate.
- Older BIF headers such as `bif_4_1_sh_mask.h` and `bif_5_0_sh_mask.h`, which carry related `PCIE_LC_CNTL3` field names for older hardware blocks. Similar names do not guarantee identical field semantics across generations.

The MSI-X vector macros also depend on PCI/MSI-X setup code and the corresponding offset macros to map each vector table entry to its register address. This chunk alone cannot identify BAR mapping, access method, reset values, or access permissions.

## Risks

- A wrong shift or mask silently corrupts hardware programming because downstream register helper code trusts these generated constants.
- The MSI-X vector region is highly repetitive. A generator or copy error in one vector number, address-low alignment mask, message-data field, or mask bit could break only a subset of interrupts and be hard to diagnose.
- The chunk starts and ends mid-register. Local validation cannot prove `PCIEMSIX_VECT104_MSG_DATA` or `PCIE_LC_BEST_EQ_SETTINGS` are complete or paired correctly without adjacent chunks.
- Many fields are status, clear, trigger, or side-effect controls, but this shift/mask header does not encode access type. Examples include link reset/recovery, speed-change initiation, bandwidth-change status, error injection, NAK generation, buffer halt reset, and equalization controls.
- Error injection fields are dangerous if accidentally enabled in production paths. The header cannot distinguish diagnostic-only fields from normal control fields.
- Link-control fields influence PCIe training, ASPM, L0s/L1/L23 entry/exit, lane width, speed, and equalization. Incorrect use can cause link retraining failures, bandwidth loss, power-management regressions, or device disappearance.
- Some field names are shared with older BIF/NBIO headers while bit layouts may differ by ASIC generation. Consumers must include the header matching the active hardware generation.
- Full-width masks and high-bit `L` constants rely on compiler treatment of long integer literals and downstream casts. Existing kernel code normally handles these as unsigned register values, but ad hoc arithmetic could sign-extend or compare unexpectedly on unusual paths.

## Unresolved Cross-Chunk References

- The `PCIEMSIX_VECT104_MSG_DATA__MSG_DATA__SHIFT` define is immediately before this line range. This chunk only contains the corresponding mask.
- MSI-X vector entries before 104, including the start of the vector table and its address-block context, are in earlier chunks.
- Register offsets and base indices for all symbols in this range are outside this `*_sh_mask.h` file, in companion generated offset headers.
- `PCIE_LC_BEST_EQ_SETTINGS` continues after line 54219 with the remaining best preset/precursor/cursor/postcursor/FOM/settings-rate fields and masks.
- Later PCIe LC registers after `PCIE_LC_BEST_EQ_SETTINGS`, including any additional forced equalization request or newer training controls, are outside this chunk.
- Access permissions, reset defaults, write-one-to-clear behavior, polling requirements, and required sequencing are not represented in this header and must come from the hardware register source or higher-level AMDGPU code.


### chunk_32e6414a4bc7_0023 lines 54220-56637

# Chunk Research: chunk_32e6414a4bc7_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

Line range: 54220-56637

## Scope

This chunk is a generated AMD NBIO 2.3 ASIC register shift/mask header fragment. It contains C preprocessor constants only. There are no functions, structs, enums, executable statements, includes, conditionals, storage objects, or local helper APIs in this range.

The visible API is the macro namespace used by AMDGPU NBIO/PCIe register access code:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the already-positioned field mask.

The chunk starts inside `PCIE_LC_BEST_EQ_SETTINGS`; the register comment and `LC_BEST_PRESET__SHIFT` are before the requested line range, while this chunk contains the remaining shifts and all visible masks for that register. It ends inside `BIF_CFG_DEV0_SWDS0_LINK_STATUS`; the later masks for negotiated width, training, slot clock, data link active, and bandwidth status continue after the requested range.

## APIs And Register Groups

The chunk first finishes and extends the PCIe link-controller field map from the preceding chunk:

- Equalization and training controls: `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LC_FORCE_COEFF2`, `PCIE_LC_FORCE_EQ_REQ_COEFF2`.
- Link controller policy and status: `PCIE_LC_CNTL6` through `PCIE_LC_CNTL12`, `PCIE_LINK_MANAGEMENT_STATUS`, `PCIE_LINK_MANAGEMENT_MASK`, `PCIE_LINK_MANAGEMENT_CNTL`, `PCIE_LC_STATUS1`, `PCIE_LC_STATUS2`, and `PCIE_LC_STATE6` through `PCIE_LC_STATE11`.
- Strap/configuration surfaces: `PCIEP_STRAP_LC`, `PSWUSP0_PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, and `PCIE_STRAP_I2C_BD`.
- L1 substate and power-management fields: `PCIE_LC_L1_PM_SUBSTATE`, `PCIE_LC_L1_PM_SUBSTATE2`, `PCIE_LC_PM_CNTL`, `CPM_CONTROL`, `CPM_SPLIT_CONTROL`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, `LC_CPM_CONTROL_0`, and `LC_CPM_CONTROL_1`.
- Save/restore and port ordering: `PCIE_LC_PORT_ORDER`, `PCIE_LC_PORT_ORDER_CNTL`, `PCIE_LC_SAVE_RESTORE_1`, and `PCIE_LC_SAVE_RESTORE_2`.
- Debug, margining, and low-level link facilities: `PCIE_LC_DEBUG_CNTL`, `PCIE_RXMARGIN_CONTROL_CAPABILITIES`, `PCIE_RXMARGIN_1_SETTINGS`, `PCIE_RXMARGIN_2_SETTINGS`, `PCIE_PRESENCE_DETECT_SELECT`, and `PCIEP_BCH_ECC_CNTL`.

At line 54722, the chunk enters `addressBlock: nbio_pcie0_pciedir`. Visible register definitions in this block include:

- PCIe core control and configuration: `PCIE_RESERVED`, `PCIE_SCRATCH`, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, `PCIE_DEBUG_CNTL`, `PCIE_CNTL2`, `PCIE_RX_CNTL2`, `PCIE_CFG_CNTL`, `PCIE_BUS_CNTL`, and `PCIE_CI_CNTL`.
- Transaction, tracking, and status registers: `PCIE_RX_NUM_NAK`, `PCIE_RX_NUM_NAK_GENERATED`, `PCIE_TX_TRACKING_ADDR_LO`, `PCIE_TX_TRACKING_ADDR_HI`, `PCIE_TX_TRACKING_CTRL_STATUS`, `PCIE_BW_BY_UNITID`, `PCIE_TX_STATUS`, `PCIE_WPR_CNTL`, and RX/TX last-TLP registers.
- Attribute and SDP controls: `PCIE_TX_F0_ATTR_CNTL`, `PCIE_TX_SWUS_ATTR_CNTL`, `PCIE_RX_AD`, `PCIE_SDP_CTRL`, and `PCIE_SDP_SWUS_SLV_ATTR_CTRL`.
- Performance counters: `PCIE_PERF_COUNT_CNTL`, repeated TXCLK/SCLK counter select and count registers, and LC/CI performance event port-select registers.
- Host interface aperture fields: `PCIE_HIP_REG0` through `PCIE_HIP_REG8`.
- PRBS test surfaces: `PCIE_PRBS_CLR`, `PCIE_PRBS_STATUS1`, `PCIE_PRBS_STATUS2`, `PCIE_PRBS_FREERUN`, `PCIE_PRBS_MISC`, `PCIE_PRBS_USER_PATTERN`, low/high bit counters, and `PCIE_PRBS_ERRCNT_0` through `PCIE_PRBS_ERRCNT_15`.
- Software reset controls: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0`, `SWRST_COMMAND_1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, `SWRST_EP_COMMAND_0`, and `SWRST_EP_CONTROL_0`.
- Aperture, link-count, SMU interrupt, and clock/power controls: `SMN_APERTURE_ID_A`, `SMN_APERTURE_ID_B`, `LNCNT_CONTROL`, `LNCNT_QUAN_THRD`, `LNCNT_WEIGHT`, and `SMU_INT_PIN_SHARING_PORT_INDICATOR`.

At line 56273, the chunk enters `addressBlock: nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`. This second block defines PCI configuration-space field masks for `BIF_CFG_DEV0_SWDS0_*` registers:

- Device identity and class fields: vendor ID, device ID, revision ID, programming interface, subclass, base class, cache-line size, latency, header, and BIST.
- Command/status and bridge aperture fields: command bits, status bits, BARs, bus numbering, I/O base/limit, memory base/limit, prefetchable memory base/limit and upper halves, capability pointer, ROM BAR, interrupt line/pin, and bridge control.
- Power-management and PCIe capability fields: PMI capability list, PMI capability, PMI status/control, PCIe capability list, PCIe capability header, device capability, device control, device status, link capability, link control, and the first part of link status.

## Control Flow

There is no C control flow. The only ordering is generated register-map ordering:

1. Continue link-controller equalization and link-management masks from the preceding range.
2. Define the remainder of the PCIe link-controller, strap, L1 substate, save/restore, and debug/margining fields.
3. Switch to the `nbio_pcie0_pciedir` address block and define PCIe core, performance, PRBS, reset, power-management, and debug field masks.
4. Switch to the `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` address block and define PCI-compatible configuration-space field masks through part of link status.

Runtime sequencing is external. Driver code elsewhere uses these constants with register offset macros and MMIO helper macros to read fields, compose write values, perform read-modify-write operations, poll status, clear events, mask interrupts, or program hardware policy.

## State Model

This chunk does not store software state. It describes hardware register state that can be read or written by consumers:

- PCIe equalization, receiver recovery, SRIS/SRNS behavior, lane reversal, ESM/link-management status, bandwidth hints, equalization requests, and link power state.
- Strap-derived feature and capability state, including PCIe generation support, clock power management, error reporting, atomics, SR-IOV, MSI, BAR exposure, LTR/OBFF, CCIX-related fields, margining, and compliance behavior.
- PCIe packet/accounting state, including NAK counts, tracking addresses/status, last TLP captures, attribute overrides, SDP routing/attributes, and per-clock-domain performance counters.
- PRBS test state, including enable/mode, checker status, lock/error status, bit counters, and per-lane error counters.
- Software reset state for link, port, BIF, AXI, PHY, config, CPM, sticky, and endpoint reset controls.
- Clock and power-management state for dynamic gates, L1/L1.1/L1.2 power gates, idle indicators, port gate enables, power-gate hysteresis, and firmware power-gate exit controls.
- PCI configuration-space state for the downstream-switch device/function, including command/status bits, bridge windows, power-management capability/status, PCIe device capability/control/status, and link capability/control/status.

Several groups pair value fields with enable or mask fields. Examples include link-management interrupt masks, strap enables, reset command/control bits, PRBS clear/status fields, and power-gating enable/latency fields. The header only provides layout; write-one-to-clear behavior, reset defaults, and safe programming sequences are not visible here.

## Dependencies

Visible and inferred dependencies:

- Matching register address macros are expected in companion NBIO 2.3 offset headers or earlier/later sections of the same generated register corpus. This chunk alone defines only field positions and masks, not MMIO addresses.
- AMDGPU/NBIO/PCIe code must include the ASIC-specific header that matches the active hardware generation. The macro names are global after preprocessing and are not type-checked.
- Register access helpers elsewhere are responsible for shifting values, applying masks, preserving reserved bits, polling status, and sequencing side-effecting writes.
- Hardware documentation or the generator database is the source of truth for semantics such as read-only bits, write-one-to-clear status, sticky reset bits, strap sampling time, and power/link training ordering.
- The `BIF_CFG_DEV0_SWDS0_*` fields mirror PCI/PCIe configuration-space concepts, so consumers also depend on PCIe architectural rules for command/status, bridge windows, PM capabilities, and link capability/control/status fields.

## Risks And Invariants

- Boundary risk at the start: line 54220 begins after the first `PCIE_LC_BEST_EQ_SETTINGS` shift field and after the register marker. A merged report needs the previous chunk for the full definition.
- Boundary risk at the end: line 56637 stops before the remaining `BIF_CFG_DEV0_SWDS0_LINK_STATUS` masks. A reader should not treat link status as fully covered by this chunk.
- Shift and mask pairs must remain synchronized. A stale shift or stale mask compiles cleanly but targets the wrong hardware bits.
- Offset and mask headers must match. Applying these NBIO 2.3 masks to a different ASIC generation or different address block can silently corrupt unrelated fields.
- Many registers expose reset, link training, equalization, power-gating, and strap controls. Incorrect writes can affect PCIe link bring-up, negotiated speed/width, low-power entry/exit, reset sequencing, or device enumeration.
- Status, mask, and clear-style fields have similar names. Confusing link-management status with mask fields, or reset command fields with reset-control enables, can lose events or leave hardware stuck in reset or forced modes.
- PRBS and debug fields are suitable for diagnostics but can interfere with normal link operation if enabled on a live path.
- Reserved or unspecified bits are not semantically explained here. Read-modify-write users should preserve bits that are not intentionally controlled.
- The PCI configuration-space fields are narrow 16-bit or packed 32-bit layouts in many places. Width mismatches in consumers can affect adjacent fields such as command/status, bridge windows, PM status/control, or PCIe link control.

## Unresolved Cross-Chunk References

- The beginning of `PCIE_LC_BEST_EQ_SETTINGS`, including its comment marker and `LC_BEST_PRESET__SHIFT`, is immediately before line 54220.
- Earlier `PCIE_LC_CNTL*` and equalization registers before `PCIE_LC_BEST_EQ_SETTINGS` are outside this range and are needed to understand the full link-controller sequence.
- The `nbio_pcie0_pciedir` address block starts in this chunk but surrounding offset definitions, address constants, and previous address blocks are outside the range.
- The `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` block continues after line 56637 with the remainder of `BIF_CFG_DEV0_SWDS0_LINK_STATUS`, then slot capability/control/status and later PCIe capability registers.
- File-level license text, include guards, generator provenance, final `#endif`, and any include dependencies are outside the requested range.
- Actual callers, access sequencing, locking, polling delays, interrupt side effects, and reset/power/link-training protocols must be recovered from consumer driver code and hardware documentation.


### chunk_bae7dfcb262f_0024 lines 56638-59061

# Chunk Research: chunk_bae7dfcb262f_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 56638-59061

## Scope

This chunk is part of a generated AMDGPU NBIO 2.3 ASIC register shift/mask header. It contains 2,142 `#define` constants and comment labels for PCI/PCIe configuration-space bit fields. There are no functions, structs, enums, inline helpers, includes, or executable statements in this line range.

The chunk starts in the middle of `BIF_CFG_DEV0_SWDS0_LINK_STATUS`: line 56638 is the second mask in that register group, while the matching `CURRENT_LINK_SPEED` shift/mask and all preceding shifts are immediately before the chunk. It ends in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`: lines 59060-59061 provide only the first two shift constants, with the remaining shifts and masks after the chunk.

## APIs and Exports

The only exported surface is the C preprocessor namespace. Callers include this header and use constants of the form:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions.
- `<REGISTER>__<FIELD>_MASK` for bit masks.

The visible register groups cover three main address-block areas:

- `BIF_CFG_DEV0_SWDS0_*`: downstream/switch-device PCIe capability, slot, MSI/SSID, vendor-specific, virtual channel, AER, secondary PCIe, ACS, data-link feature, 16 GT PHY, and lane margining fields.
- `BIF_CFG_DEV0_EPF0_VF0_0_*`: virtual function 0 PCI configuration header, BARs, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP/header logs, ATS, and ARI fields.
- `BIF_CFG_DEV0_EPF0_VF1_0_*`: virtual function 1 PCI configuration header through early AER uncorrectable error status/mask fields.

Representative field families in this chunk include PCIe link capability/control/status fields, slot capability/control/status fields, MSI and MSI-X fields, advanced error reporting fields, virtual channel resource fields, data-link feature fields, ACS fields, and per-lane equalization/margining controls.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is compile-time textual substitution: driver code elsewhere selects a register value, applies a mask, and shifts by the paired shift constant to extract or set a bit field. The layout is mechanically ordered by register comment labels and by address block.

The visible ordering is:

1. Continue `BIF_CFG_DEV0_SWDS0_LINK_STATUS` masks from the previous chunk.
2. Complete many `BIF_CFG_DEV0_SWDS0_*` PCIe capability blocks, including extended capability and per-lane blocks.
3. Begin `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, covering `BIF_CFG_DEV0_EPF0_VF0_0_*`.
4. Begin `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, covering `BIF_CFG_DEV0_EPF0_VF1_0_*`.
5. Stop inside the VF1 AER uncorrectable error mask register.

## State and Data Model

State is represented entirely as numeric constants mirroring hardware register bit layout. Most register groups define paired shift and mask constants for every field. Single-bit fields use one-bit masks, while multi-bit fields use contiguous masks such as link width, MSI count, capability `NEXT_PTR`, BAR address fields, lane error vectors, and VSEC length fields.

The data model is hardware-owned PCIe/NBIO configuration state. Examples visible in this chunk:

- Link state and policy: negotiated width, target speed, equalization status, 16 GT equalization control, autonomous speed/width controls.
- Hotplug and slot state: attention/power controls, presence detect, MRL sensor, data-link state change.
- Interrupt capability state: MSI enable/count/address/data/mask/pending and MSI-X table/PBA controls.
- Error state and policy: AER uncorrectable/correctable status, masks, severity, header logs, TLP prefix logs, lane error status.
- Virtualization state: EPF0 VF0/VF1 PCI config-space fields, including vendor/device IDs, BAR windows, command/status, PCIe/MSI/MSI-X/AER/ATS/ARI capabilities.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Register address definitions for the same logical registers are expected in a companion offset header, not in this chunk.
- Consumers must know whether a field belongs to SWDS0, EPF0 VF0, or EPF0 VF1 from the macro prefix.
- Correct use depends on standard AMDGPU register access helpers elsewhere in the driver, typically combining an offset macro from another header with these shift/mask constants.
- The bit positions correspond to PCI/PCIe capability structures and AMD NBIO-specific address blocks; the chunk itself does not validate the specification.

## Risks

- Chunk boundary risk: both the first and last register groups are incomplete within this report's line range. Any merged per-file report must combine neighboring chunks to avoid treating partial registers as complete.
- Macro drift risk: these constants are generated hardware ABI data. Hand edits, stale generator input, or inconsistent regeneration can silently corrupt register programming and diagnostics.
- Prefix similarity risk: SWDS0, VF0, and VF1 blocks repeat many PCIe field names with only prefix changes. Copy/paste mistakes in consumers can compile while targeting the wrong function/address block.
- Mask/shift pairing risk: callers must pair a field's mask with the same field's shift. The header does not provide typed wrappers to prevent mismatches.
- Width risk: constants use `L` suffixes and include 32-bit masks such as `0xFFFFFFFFL`; consumers should use appropriately sized unsigned storage when combining, inverting, or shifting masks.
- Capability-chain risk: fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` are only bit definitions. The actual PCIe extended capability chain ordering and offsets are defined elsewhere.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_SWDS0_LINK_STATUS` begins before line 56638; the earlier chunk contains its `CURRENT_LINK_SPEED` mask and all shift constants.
- `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` continues after line 59061; the next chunk contains the remaining shifts and all mask constants for that register.
- The full `BIF_CFG_DEV0_SWDS0_*` block likely begins before this chunk and may continue contextually into adjacent chunks through related address/offset definitions.
- VF0 and VF1 are one part of a repeated EPF0 virtual-function series; additional VF blocks are visible elsewhere in the file and are needed to understand the complete generated pattern.
- Companion offset/register-name headers are required to map these masks to concrete MMIO/config-space addresses.


### chunk_bf9fc9e7110e_0025 lines 59062-61496

# Chunk Research: chunk_bf9fc9e7110e_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 59062-61496

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains preprocessor constants only: 2,138 `#define` lines, split into 1,068 `__SHIFT` macros and 1,070 `_MASK` macros, plus register/address-block comments. There are no C functions, structs, enums, runtime branches, storage objects, or direct MMIO operations in this range.

The visible API is a compile-time register-field namespace for NBIO/BIF PCI configuration space. Macro names follow the pattern `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`, where `VF<n>` identifies a virtual function in the endpoint function's PCIe configuration decode block.

The slice starts inside `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, covers the tail of VF1 advanced PCIe capability definitions, full VF2, VF3, and VF4 blocks, and begins VF5 through `DEVICE_CAP`. It ends on the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` comment; that register's field definitions begin after this chunk.

## APIs And Register Blocks

### VF1 Tail

Lines 59062-59241 finish the visible VF1 PCIe advanced-error and optional capability area:

- `PCIE_UNCORR_ERR_MASK`: most uncorrectable error mask fields are visible, but the `DLP_ERR_MASK` and `SURPDN_ERR_MASK` shifts are immediately before this chunk.
- `PCIE_UNCORR_ERR_SEVERITY`: severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic-op egress blocking, and TLP-prefix blocked errors.
- `PCIE_CORR_ERR_STATUS` and `PCIE_CORR_ERR_MASK`: correctable error status/mask fields for receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal error, internal correctable error, and header-log overflow.
- `PCIE_ADV_ERR_CAP_CNTL`: first-error pointer, ECRC generation/check capability and enables, multiple-header-record support, TLP prefix log presence, and completion-timeout logging capability.
- Header and prefix logs: `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`, each exposing full-width payload fields.
- ATS and ARI extended capabilities: capability-list headers, ATS queue/alignment/global-invalidate fields, ATS control fields, ARI capability bits, ARI next-function number, and ARI control/function-group fields.

### VF2, VF3, And VF4 Complete Blocks

Lines 59244-61329 define three repeated complete virtual-function blocks:

- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`
- `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`

Each block has the same visible register-field API:

- Basic PCI configuration header: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: MSI capability list/control, MSI message address/data/mask/pending registers for 32-bit and 64-bit forms, MSI-X capability list/control, MSI-X table, and MSI-X pending-bit-array pointers.
- Vendor-specific and AER capability fields: vendor-specific enhanced capability list/header/scratch registers, advanced-error-reporting enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ATS and ARI capability fields: ATS enhanced capability list/capability/control and ARI enhanced capability list/capability/control.

The repeated definitions are structurally identical across VF2, VF3, and VF4 in this chunk. They differ only by the `VF2`, `VF3`, or `VF4` macro namespace.

### VF5 Start

Lines 61332-61496 start `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf5_bifcfgdecp`. The visible VF5 fields include the basic PCI configuration header through `DEVICE_CAP`:

- Device identity and command/status fields: vendor/device IDs, command enables, interrupt disable, PCI status and error bits.
- Class/revision/header fields: revision ID nibbles, programming interface, subclass, base class, cache-line size, latency timer, header type, and BIST fields.
- BAR and pointer fields: base address registers 1-6, CardBus CIS pointer, subsystem vendor/device ID via `ADAPTER_ID`, ROM base address, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- Beginning of PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, and `DEVICE_CAP`, including max payload support, phantom function support, extended tag support, acceptable L0s/L1 latency, role-based error reporting, captured slot power limit/scale, and FLR capability.

`VF5_0_DEVICE_CNTL` is named by the final comment only; all of its fields are outside this chunk.

## Control Flow

There is no executable control flow. Runtime behavior is indirect:

1. AMDGPU/NBIO source includes this header alongside the matching NBIO offset header.
2. Register helper macros token-paste a register name and field name into the generated `__SHIFT` and `_MASK` constants.
3. Runtime code uses the constants to compose or extract bitfields while reading or writing NBIO/BIF PCI configuration registers.

The hardware flows represented by field names include PCI command enablement, PCI status/error reporting, PCIe device/link capability discovery, link control/status, advanced error reporting, MSI/MSI-X interrupt routing, vendor-specific scratch/configuration, ATS translation control, and ARI function grouping. Sequencing, polling, reset behavior, write-one-to-clear behavior, and legal field encodings are not encoded in this header.

## State

The chunk defines immutable compile-time constants. The mutable state represented by the constants lives in hardware registers and falls into these groups:

- PCI configuration state: command bits for IO, memory, bus mastering, SERR, fast back-to-back behavior, and interrupt disable; base address and ROM address fields; subsystem IDs; header and class code fields.
- PCI/PCIe status state: interrupt status, parity and abort status, system error, readiness, link speed/width/training, data link active, link bandwidth management, equalization, crosslink, downstream component presence, and DRS message status.
- PCIe capability/control state: payload size, read request size, relaxed ordering, extended tag, no-snoop, FLR initiation, completion timeout, ARI forwarding, atomic operation controls, ID-based ordering, LTR, emergency power reduction, ten-bit tag enablement, OBFF, TLP prefix blocking, and link compliance/retraining controls.
- Interrupt state: MSI enable/multiple-message/64-bit/vector-mask fields, MSI message address/data/mask/pending registers, MSI-X table size, function mask, enable, table pointer, and PBA pointer.
- Error state: AER uncorrectable/correctable status, masks, severities, first-error pointer, ECRC generation/check enablement, header log words, and TLP prefix log words.
- Translation and function-routing state: ATS invalidate queue depth, page-aligned request, global invalidate support, STU, ATC enable, ARI function-group capability/enable, and next-function number.

All state meaning is dependent on the hardware register specification and on consumers using the correct register width, offset, and instance namespace.

## Dependencies

- The constants depend on the matching NBIO 2.3 offset header, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`, for actual register addresses. This file supplies bit positions and masks only.
- Direct includers visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime use depends on AMDGPU register helper conventions for BIF/NBIO MMIO or config-space access. Those helpers provide typing, masking, shifting, and access sequencing that this generated header does not provide.
- The VF blocks depend on consistent generated naming across offset, mask/shift, and any default-value headers. The visible repetition across VF2/VF3/VF4 indicates this file should be regenerated from AMD's ASIC register database rather than manually edited.
- The chunk depends on adjacent chunks for complete VF1 and VF5 boundary registers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently address the wrong hardware bit while compiling successfully.
- Shift/mask pairing must remain exact by register and field name. This is especially important for fields whose semantic names already include `MASK`, creating macro names such as `...__DLP_ERR_MASK_MASK`.
- The VF2, VF3, and VF4 blocks are highly repetitive. Copy/generation drift in one VF namespace could affect only one virtual function and be hard to notice in generic code.
- Several fields are status, clear, enable, mask, severity, or control bits with likely hardware side effects. This header cannot express write-one-to-clear behavior, read side effects, self-clearing controls, or required update ordering.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` are intentional register layouts. Consumers must use unsigned-width-safe register operations and avoid ad hoc signed arithmetic.
- PCIe AER, ATS, ARI, MSI/MSI-X, FLR, atomic-op, and link-control fields can affect virtualization, interrupt delivery, DMA visibility, and link behavior. Incorrect use can cause intermittent device errors rather than obvious build failures.
- Manual edits are high risk because every VF instance and the matching offset definitions must remain synchronized.

## Unresolved Cross-Chunk References

- The chunk begins after the first two `VF1_0_PCIE_UNCORR_ERR_MASK` shift definitions. `DLP_ERR_MASK__SHIFT` and `SURPDN_ERR_MASK__SHIFT` are at lines 59060-59061, outside this chunk, while their masks are visible inside this chunk.
- The previous chunk contains earlier VF1 registers, including the preceding `PCIE_UNCORR_ERR_STATUS` block and the start of `PCIE_UNCORR_ERR_MASK`.
- The next chunk begins with `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` field definitions. This chunk contains only the comment for that register at line 61496.
- The remainder of VF5, later VF blocks if present, and any closing include-guard context are outside this range.
- This chunk cannot verify that every visible shift/mask macro has a matching register offset in `nbio_2_3_offset.h`; that requires cross-file generated-header validation.
- Runtime semantics for PCIe configuration access, SR-IOV virtual-function enumeration, AER handling, MSI/MSI-X setup, ATS/ARI enablement, and NBIO-specific sequencing must be resolved in AMDGPU/NBIO source files that consume these macros.


### chunk_782bff87d35a_0026 lines 61497-63918

# Chunk Research: chunk_782bff87d35a_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 61497-63918

## Scope

This chunk is a generated AMD NBIO 2.3 shift/mask header slice. It contains only preprocessor constants and register-group comments: 2,146 `#define` entries in the requested range, split into 1,079 `__SHIFT` constants and 1,067 `_MASK` constants, plus 270 `//` comment lines. There are no functions, structs, enums, include directives, conditionals, runtime branches, assignments, or local variables.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` register definition, after all of that register's shift constants are already visible but before its masks are complete. It then covers the rest of the visible `VF5` PCIe capability/AER/ATS/ARI field-layout block, complete generated blocks for `VF6` and `VF7`, and most of the `VF8` block. The final visible group is `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`; the next group, `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK`, begins after the requested range.

## APIs And Exported Surface

The exported API is a C preprocessor namespace for AMDGPU register helpers. Each hardware field is represented by generated constants of the form:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`: the field's low bit position.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`: the field's already-positioned mask.

Consumers are expected to pair these constants with matching register address macros from companion NBIO headers and with common AMD register helpers or token-pasting field macros. This chunk provides field layout metadata only; it does not provide addresses, accessors, reset values, locking, polling, or write sequencing.

Visible register families include:

- For the tail of `VF5`: PCIe device/link capability, control, and status registers; MSI and MSI-X capability fields; vendor-specific extended capability fields; advanced error reporting status/mask/severity/capability/log fields; ATS capability/control; and ARI capability/control.
- For complete `VF6` and `VF7` blocks: standard PCI configuration header fields, BAR fields, capability pointer and interrupt fields, PCIe base/device/link capability groups, capability 2/link 2 groups, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI fields.
- For `VF8`: the same standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific extended capability, AER enhanced capability header, and uncorrectable error status fields through `TLP_PREFIX_BLOCKED_ERR_STATUS`.

The visible address-block comments identify generated SR-IOV virtual-function configuration spaces:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

The `VF5` address block begins before this chunk.

## Control Flow

There is no local runtime control flow. The only ordering is declarative and follows generated PCI configuration-space layout:

1. Finish the `VF5` PCIe device/link and extended capability field definitions that began in the previous chunk.
2. Emit complete, mechanically repeated field definitions for `VF6`.
3. Emit complete, mechanically repeated field definitions for `VF7`.
4. Start and partially emit the same field sequence for `VF8`, ending during the AER uncorrectable error status group.

Runtime behavior comes entirely from external AMDGPU/NBIO code that includes this header. A typical consumer path is: select a VF register address, use the matching `__SHIFT` and `_MASK` constants to compose or extract a register value, then issue a PCI config-space or MMIO read/modify/write through driver helpers. This chunk does not encode which fields are read-only, write-one-to-clear, sticky, self-clearing, firmware-owned, or safe to write.

## State And Data Model

This chunk describes hardware register bit layout, not mutable software state.

The standard PCI header portions for `VF6`, `VF7`, and `VF8` define identity and configuration fields: vendor/device IDs, command/status bits, class-code bytes, cache line and latency fields, header/BIST fields, six base address registers, CardBus CIS pointer, adapter/subsystem ID fields, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.

The PCIe capability portions model virtual-function link and device state:

- `COMMAND` and `STATUS` fields cover I/O, memory, bus master, parity, SERR, interrupt disable, capability-list presence, error status, and transaction state bits.
- `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` cover payload size, extended tags, phantom functions, acceptable latencies, role-based error reporting, FLR capability/initiation, error enables, no-snoop and relaxed ordering controls, max read request size, pending transactions, and detected errors.
- `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` cover advertised speed/width, ASPM/power-management capabilities, link disable/retrain/common clock controls, bandwidth interrupts, negotiated width/speed, link training, slot clock, data-link active state, and bandwidth status.
- `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2` cover completion timeout, ARI, atomic operations, IDO, LTR, ten-bit tags, OBFF, TLP prefix handling, supported link speeds, autonomous speed disable, compliance controls, de-emphasis/equalization, crosslink, DRS, and downstream presence fields.

Interrupt capability state is represented through MSI and MSI-X groups. MSI fields include capability ID/next pointer, enable and multi-message controls, 64-bit and per-vector-mask capability bits, message address/data fields, mask fields, and pending fields. MSI-X fields include capability ID/next pointer, table size, function mask, enable, table BAR indicator/offset, and PBA BAR indicator/offset.

Advanced PCIe error-reporting state is represented through AER enhanced capability headers, uncorrectable error status/mask/severity groups, correctable error status/mask groups, AER capability/control, header logs, and TLP prefix logs. The repeated uncorrectable fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, and TLP prefix blocked status or control bits. Correctable fields include receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory non-fatal, corrected internal error, header log overflow, and reserved bits.

ATS and ARI groups describe extended capability headers and compact controls: ATS invalidate queue depth, page-aligned request support, STU and enable fields, ARI MFVC/function-group capability, ACS function-group capability, next-function number, and ARI MFVC/ACS enable/function-group controls.

## Dependencies

This chunk depends on the rest of `nbio_2_3_sh_mask.h` for the include guard, license/generator context, earlier/later chunks, and complete register group definitions. It also depends on sibling generated NBIO headers:

- `nbio_2_3_offset.h` for the actual `cfgBIF_CFG_DEV0_EPF0_VF*_0_*` register addresses or offsets.
- `nbio_2_3_default.h` for matching reset/default values where consumers compare against generated defaults.

Runtime dependencies are external to this slice: AMDGPU NBIO, PCIe, SR-IOV, AER, ATS, ARI, MSI, and MSI-X code determines when these registers are read or written and what access method is used. PCI/PCIe specification semantics and AMD ASIC register documentation define reserved bits, side effects, and legal values; this header only captures bit positions and masks.

Macro-name regularity is an important dependency. The `VF6`, `VF7`, and `VF8` blocks are generated as near-identical namespaces distinguished primarily by the `VF<n>` token. Any token-pasting consumer or generated table must preserve that VF number exactly.

## Risks And Review Notes

- The chunk boundaries split definitions. The first visible lines continue `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL`, while the requested range ends before `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK` is complete. The shift/mask count imbalance in this slice is expected from these boundaries.
- These constants are hardware contract data. A one-bit shift or mask error can cause driver code to report invalid PCIe capabilities, write the wrong control bit, miss an error status, or corrupt MSI/MSI-X/AER/ATS/ARI programming.
- Repeated VF blocks are easy to audit by pattern but easy to damage by manual editing. A wrong `VF6`/`VF7`/`VF8` token can compile while targeting the wrong virtual-function config space.
- Many fields are operationally sensitive: `INITIATE_FLR`, `RETRAIN_LINK`, error mask/severity bits, MSI/MSI-X enable and mask bits, ATS enable, ARI controls, completion timeout controls, and link speed/compliance fields can alter device behavior if written incorrectly.
- The header does not distinguish access semantics. Status and error bits may be sticky or write-one-to-clear; control bits may be self-clearing; reserved bits may require preserved writes. None of that can be proven from this chunk alone.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks with an `L` suffix should be handled as register bit patterns in suitably wide unsigned types, not as signed arithmetic values.
- Some generated field names include words such as `MASK` as part of the hardware field name, producing identifiers like `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK__SHIFT`. Consumers and reviewers must distinguish that embedded field name from the generated `_MASK` suffix.
- `RESERVED` fields are explicitly represented for some registers. They document layout, but writes to reserved bits should still follow the external hardware specification rather than treating the visible mask as permission to modify them.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the beginning of the `VF5` address block and the earlier `VF5` standard PCI header, PCIe capability-list, PCIe capability, device capability, and leading `DEVICE_CNTL` definitions.
- The previous chunk also provides the missing context that explains why this range starts with `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL` shift/mask definitions rather than an address-block comment.
- The next chunk is needed for the rest of `VF8` AER definitions, starting with `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_MASK` and likely continuing through uncorrectable severity, correctable errors, logs, ATS, and ARI.
- Later chunks are needed for subsequent VF blocks beyond `VF8`; earlier chunks are needed for VF blocks before `VF5`.
- Companion offset/default headers are required to map these field definitions to addresses and reset values. This chunk alone cannot identify register locations or defaults.
- Runtime consumers outside this slice are required to determine which macros are actually used, which fields are read-only or write-sensitive, and what ordering is required for FLR, link retraining, MSI/MSI-X programming, AER clearing/masking, ATS enablement, and ARI control.


### chunk_3b98518dfebe_0027 lines 63919-66351

# Chunk Research: chunk_3b98518dfebe_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 63919-66351

## Scope

This chunk is a generated AMD NBIO 2.3 shift/mask header segment. It contains only C preprocessor constants and register-group comments; there are no functions, structs, enums, includes, assignments, conditionals, or runtime statements.

The range starts inside `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`, carrying only the remaining mask constants for that register. It then finishes the tail of the VF8 PCIe advanced-error/ATS/ARI capability definitions, defines complete PCI configuration and PCIe capability field maps for VF9, VF10, and VF11, and starts VF12 through the first two `DEVICE_CAP` shift definitions. The chunk exposes 2,136 `#define` constants: 1,063 `__SHIFT` values and 1,073 `_MASK` values across 286 register groups.

## APIs And Macro Surface

The API surface is the generated macro namespace used by AMDGPU/NBIO code to pack or extract register fields:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask for that field.

Visible endpoint-function namespaces:

- `BIF_CFG_DEV0_EPF0_VF8_0`: tail-only definitions for PCIe AER uncorrectable/correctable error status, masks, severity, AER capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.
- `BIF_CFG_DEV0_EPF0_VF9_0`, `BIF_CFG_DEV0_EPF0_VF10_0`, and `BIF_CFG_DEV0_EPF0_VF11_0`: full repeated virtual-function PCI config-space maps in this range.
- `BIF_CFG_DEV0_EPF0_VF12_0`: beginning of the next virtual-function map, from standard PCI header fields through `PCIE_CAP_LIST`, `PCIE_CAP`, and the first visible `DEVICE_CAP` shifts.

The complete VF9-VF11 maps cover:

- Standard PCI header fields: vendor/device ID, command, status, revision/class fields, cache/latency/header/BIST, BARs, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list header, capability version/device type/interrupt message number, device capability/control/status, link capability/control/status, and device/link capability 2/control 2/status 2.
- MSI and MSI-X fields: MSI capability list/message control, message address/data, mask and pending fields for 32-bit and 64-bit forms, MSI-X table/PBA fields, table size, mask-all, enable, BIR, offset, and PBA offset.
- Vendor-specific and advanced PCIe capabilities: vendor-specific enhanced capability headers and scratch payloads, AER enhanced capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability headers, ATS invalidate queue depth/page alignment/global invalidate support/STU/ATC enable, ARI function group capability/control fields, and next-function number.

## Control Flow

There is no executable control flow in this chunk. The ordering is declarative and follows generated hardware register layout:

1. Complete the tail of VF8 PCIe AER, ATS, and ARI field masks.
2. Enter `nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp` and emit the VF9 config-space field map.
3. Repeat the same map for VF10 and VF11 address blocks.
4. Enter `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and begin the VF12 map until the chunk boundary cuts through `DEVICE_CAP`.

Runtime behavior is supplied by consumers elsewhere: code reads or writes the matching register addresses from sibling offset headers, then applies these constants in field extraction or read/modify/write operations.

## State

This header stores no software state. It describes bit positions for hardware and PCI configuration-space state associated with SR-IOV virtual functions VF8 through VF12.

State represented in this range includes:

- PCI command/status bits such as I/O, memory, bus-mastering, parity handling, SERR, interrupt disable, capability-list presence, readiness, abort/error flags, and DEVSEL timing.
- BAR and address-like fields represented as full-width `0xFFFFFFFFL` masks for base address, ROM base, CardBus CIS, MSI address, MSI mask/pending, header log, TLP prefix, vendor scratch, table offset, and PBA offset registers.
- PCIe device/link capability and control state: payload size, read-request size, relaxed ordering, no-snoop, extended tags, FLR capability/initiation, link speed/width, ASPM controls, retrain/link-disable/common-clock, bandwidth notification, equalization/status flags, and completion timeout controls.
- Interrupt delivery state for MSI/MSI-X: multiple-message capability/enable, 64-bit and per-vector masking capability, mask bits, pending bits, MSI-X table size, table/PBA BAR indicator, function mask, and MSI-X enable.
- Error reporting state for AER: uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic operation egress blocked, and TLP prefix blocked; correctable status/mask bits for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory nonfatal, internal correctable error, and header log overflow.
- ATS/ARI capability state for address translation service controls and alternative routing interpretation function grouping.

## Dependencies

This chunk depends on the surrounding generated ASIC register set:

- Register addresses are not defined here. Consumers need the companion `nbio_2_3_offset.h` or other generated offset/address headers for the corresponding `BIF_CFG_DEV0_EPF0_VF*_0_*` registers.
- Reset/default values are not defined here. They live in companion default-value headers when available.
- Register access is external to this header, typically AMDGPU/NBIO MMIO or indexed register helpers in driver code.
- Field semantics come from AMD NBIO 2.3 hardware plus PCI/PCIe, MSI/MSI-X, AER, ATS, and ARI specifications. This chunk only encodes bit positions and masks.

## Risks

- These constants are generated hardware contract data. Manual edits to a single shift or mask can silently corrupt PCIe configuration, interrupt delivery, error reporting, link control, or virtual-function capability exposure.
- The VF9, VF10, and VF11 sections are mechanically near-identical. Search/replace or copy/paste work can easily change the wrong VF prefix while preserving a valid-looking macro name.
- Several field names legitimately contain `MASK`, producing macros such as `...__DLP_ERR_MASK_MASK`. These are generated names, not necessarily duplicate-mask typos.
- Wide `0xFFFFFFFFL` masks do not imply safe arbitrary writes. Access width, reserved bits, write-one-to-clear behavior, firmware ownership, and PCIe side effects must be determined from hardware documentation or consuming code.
- AER status/mask/severity fields and FLR/link-control bits are operationally sensitive; misuse can hide hardware errors, report incorrect severity, retrain links, or reset a virtual function.
- The chunk boundary splits complete register groups at both ends, so auditing this range alone can misclassify partial definitions as missing fields.

## Unresolved Cross-Chunk References

- Previous chunk lines before 63919 contain the beginning of `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`, including its shift definitions and earlier masks. This chunk starts with only the remaining masks for that register.
- The `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp` address-block comment and the earlier VF8 standard PCI/PCIe capability fields are outside this range.
- Next chunk line 66352 and later complete `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP` with remaining shifts and masks, then continue the rest of the VF12 PCIe capability map.
- Whole-file analysis should reconcile VF8 and VF12 partial groups with adjacent chunks and compare the repeated VF9-VF11 patterns against VF0-VF15 definitions elsewhere in the same generated header.


### chunk_74175e0542e8_0028 lines 66352-68770

# Chunk Research: chunk_74175e0542e8_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 66352-68770

## Scope

This chunk is a generated NBIO 2.3 register shift/mask header slice for BIF PCI configuration-space fields on SR-IOV-style virtual functions. It contains only C preprocessor constants and register-block comments. There are no functions, structs, enums, includes, conditionals, inline helpers, or executable statements in this range.

The requested range starts in the middle of `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP`, continues through the rest of VF12's visible PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field macros, covers complete generated blocks for VF13 and VF14, and then covers VF15 from base PCI config fields through the `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` block. It ends on the comment for `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`, with that register's field definitions starting in the following chunk.

The visible range has 2,142 `#define` lines: 1,070 `__SHIFT` constants and 1,072 `_MASK` constants. The mismatch is expected because the chunk begins after two VF12 `DEVICE_CAP` shift definitions but still includes their masks.

## APIs And Data Defined

The public API surface is a large macro namespace of the form:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks within PCI configuration registers for device 0, endpoint function 0, virtual functions 12 through 15. They are intended to be paired with address/offset macros from the matching NBIO offset header and consumed by AMDGPU register-access helpers or generated register tables.

Visible VF12 coverage includes:

- Tail of `DEVICE_CAP`, then `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: capability list IDs and next pointers, MSI enable/multiple-message/64-bit/per-vector-mask controls, message address/data/mask/pending registers, MSI-X table size/function-mask/enable, table BAR indicator/offset, and PBA BAR indicator/offset.
- Vendor-specific extended capability fields: capability ID, version, next pointer, VSEC ID/revision/length, and two 32-bit scratch fields.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, TLP prefix logs.
- ATS and ARI extended capability fields and controls, including invalidate queue depth, page-aligned request support, stall control, next function number, and function group fields.

VF13 and VF14 each expose a full repeated PCI config field set in this chunk:

- Standard config header fields: vendor/device ID, command/status, revision/prog interface/subclass/base class, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability, device, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI blocks matching the VF12 pattern.

Visible VF15 coverage includes:

- Standard config header fields through `MAX_LATENCY`.
- PCIe capability and device/link capability/control/status blocks.
- MSI/MSI-X capability fields.
- Vendor-specific capability and AER enhanced capability list fields.
- The chunk ends immediately before the VF15 `PCIE_UNCORR_ERR_STATUS` shift/mask definitions.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants only. Runtime behavior appears when external code includes this header and applies the macros to register values.

The implied consuming flow is:

1. A driver source includes the NBIO 2.3 offset header together with this shift/mask header.
2. The caller chooses a BIF config register for a specific VF, commonly through generated register names or token-pasting helper macros.
3. For writes, the caller shifts a field value by `__SHIFT`, masks it with `_MASK`, combines it into a register word, and writes through an MMIO or indirect config-space accessor.
4. For reads, the caller masks the register value with `_MASK` and shifts down by `__SHIFT` to decode the field.

The macro groups imply hardware control and status flows, but this chunk does not implement them. Examples include enabling PCI command bits, initiating FLR via `INITIATE_FLR`, controlling link retraining or disable bits, enabling MSI/MSI-X, managing AER status/mask/severity registers, and enabling ATS/ARI features.

## State And Data Effects

This header has no mutable software state and performs no I/O by itself. The represented state is hardware PCI configuration-space state for NBIO/BIF virtual functions.

State categories visible in this chunk include:

- PCI command/status state: I/O, memory, bus master, special cycle, memory-write-and-invalidate, VGA palette snoop, parity/error response, SERR, fast back-to-back, interrupt disable, and status/error bits.
- BAR and ROM configuration state: 32-bit BAR masks, ROM base address, ROM enable, and adapter ID.
- PCIe device/link state: payload size, read request size, relaxed ordering, no-snoop, extended tags, FLR capability/control, link speed/width, ASPM/PM support, retrain/link-disable/common-clock controls, negotiated link status, and Gen2+ link-control/status fields.
- Power/error reporting state: PME/status-related fields in the standard status blocks, emergency power reduction indicators, correctable and uncorrectable AER bits, AER masks, severity selection, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X enable, vector count/capability fields, 64-bit MSI address/data/mask/pending fields, MSI-X table/PBA offsets, and function mask.
- Extended capability chain state: PCIe vendor-specific, AER, ATS, and ARI capability headers all include `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields that form the extended config capability list.
- Address translation and routing state: ATS invalidate queue depth, page-aligned request support, global invalidate, STU, enable, ARI next-function pointer, function-group, and multifunction-group controls.

Many fields are single-bit controls or status bits, but several are packed multi-bit values, such as `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `LINK_WIDTH`, `PORT_NUMBER`, `SUPPORTED_LINK_SPEED`, MSI message count, MSI-X table size, VSEC length, AER ECRC controls, ATS queue depth/STU, ARI next function number, and function group. Consumers must treat the mask width as authoritative.

## Dependencies

- The matching NBIO 2.3 offset/address header is required to locate the registers described by these masks and shifts. This chunk only describes bit layout.
- External AMDGPU/NBIO/BIF code is responsible for reading and writing the registers. No register access helpers are defined here.
- The constants are generated from an ASIC register database or hardware description outside this source slice. Manual edits would be risky because repeated VF blocks are expected to stay structurally identical where hardware layout is identical.
- This range depends on adjacent chunks for complete VF12 and VF15 blocks. VF12 starts before this chunk, and VF15 continues after it.
- The macro naming convention is a dependency for token-pasting consumers. Register and field spelling, VF number, and suffix shape must remain stable.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can make a driver program the wrong PCIe config bit for a virtual function.
- Repetition across VF12, VF13, VF14, and VF15 makes copy/generation mistakes plausible. Same-named registers for different VF numbers must not be mixed with the wrong offsets.
- The first visible register is partial: `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP` is missing the visible `MAX_PAYLOAD_SUPPORT` and `PHANTOM_FUNC` shift definitions in this chunk, while their masks are present. Pair-count checks must account for this boundary.
- The last visible line is only the comment for `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`; its shifts and masks are outside this chunk. Parsers must not treat that comment as a complete register block.
- Reserved fields, scratch fields, capability-list pointers, and BAR-like fields are exposed as masks even when normal driver code should preserve or treat them cautiously.
- AER status, mask, and severity registers use similar field names with different semantics. Code generation or manual review must distinguish status bits from mask bits and severity bits.
- MSI/MSI-X fields include enable and mask/function-mask controls. Incorrect use can suppress interrupts or expose vectors incorrectly for a VF.
- Link control fields such as `LINK_DIS`, `RETRAIN_LINK`, autonomous bandwidth interrupt enables, target link speed, compliance controls, and hardware autonomous speed/width disables are hardware-sensitive and require sequencing outside this header.
- Several masks use 32-bit `L` suffixed literals such as `0xFFFFFFFFL`, `0xFFF00000L`, and `0x80000000L`. Consumers should use unsigned-safe register helper paths to avoid signed long promotion surprises on unusual build targets.

## Unresolved Cross-Chunk References

- Lines before 66352 contain the start of `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP`, including at least `MAX_PAYLOAD_SUPPORT__SHIFT` and `PHANTOM_FUNC__SHIFT`, plus earlier VF12 standard config and PCIe capability blocks.
- Lines 68771 and later contain the full `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS` definitions, followed by the rest of VF15 AER, ATS, ARI, and later generated VF blocks.
- Absolute register offsets and any indirect addressing model are not visible in this chunk; they must be resolved from the corresponding NBIO offset header and the surrounding generated register metadata.
- Runtime consumers and hardware sequencing rules are outside this chunk. The real programming flows for FLR, link retraining, MSI/MSI-X setup, ATS/ARI enablement, AER handling, and VF config-space access must be inferred from AMDGPU/NBIO driver code and hardware documentation.
- The surrounding oversized-file chunk set is needed to determine whether all VF blocks from this generated header are complete and structurally consistent across the full file.


### chunk_d8f059aa95db_0029 lines 68771-71199

# Chunk Research: chunk_d8f059aa95db_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 68771-71199

## Scope

This chunk is a generated-style C preprocessor register field map for AMD NBIO 2.3 BIF configuration space, specifically SR-IOV virtual-function configuration blocks under `BIF_CFG_DEV0_EPF0`. It contains only `#define` constants and register-name comments; there are no functions, structs, enums, includes, branches, loops, or executable statements in this range.

The visible API surface is a set of field-level macros named:

- `BIF_CFG_DEV0_EPF0_VF15_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF15_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF16_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF16_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF17_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF17_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF18_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF18_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF19_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF19_0_...__<FIELD>_MASK`

The range contains 2,137 `#define` lines: 1,069 `__SHIFT` definitions and 1,068 `_MASK` definitions across 281 visible register namespaces. The one-definition imbalance is caused by the chunk ending after the `VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT` macro, before its matching mask.

## Register Groups Covered

The chunk starts in the middle of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS` and then finishes the tail of the VF15 PCIe Advanced Error Reporting and enhanced capability groups:

- AER uncorrectable error status/mask/severity fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked errors.
- AER correctable error status/mask fields for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory non-fatal error, internal correctable error, and header-log overflow.
- AER capability/control fields such as first error pointer, ECRC generation/check capability and enable bits, multi-header recording, TLP prefix log presence, and completion-timeout log capability.
- Header-log and TLP-prefix-log dword fields.
- ATS enhanced capability list, ATS capability/control, ARI enhanced capability list, ARI capability, and ARI control.

The chunk then covers complete field-mask/shifter sets for three full virtual-function address blocks:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf16_bifcfgdecp`, introduced at line 68988.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf17_bifcfgdecp`, introduced at line 69684.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`, introduced at line 70380.

For each full VF16/VF17/VF18 block, the field groups follow the same PCI/PCIe configuration-space layout:

- Basic PCI configuration header fields: vendor ID, device ID, command, status, revision ID, programming interface, subclass, base class, cache line size, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem/vendor adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability-list header, PCIe capability flags, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X fields: MSI capability list, MSI message control, message address low/high, message data, masks, pending bits, 64-bit data/mask/pending variants, MSI-X capability list, MSI-X message control, table descriptor, and pending-bit-array descriptor.
- Vendor-specific PCIe enhanced capability fields: enhanced capability list, vendor-specific header, and two vendor-specific payload registers.
- PCIe AER fields: AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI extended capability fields: ATS enhanced capability list/cap/control and ARI enhanced capability list/cap/control.

The final visible address block is `nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp`, beginning at line 71076. This chunk includes only the beginning of VF19: vendor/device ID through interrupt line and the shift half of interrupt pin.

## APIs And Data Model

Each `//BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>` comment introduces a register field namespace. The macros beneath it define how callers pack or extract fields from that register:

- `__SHIFT` macros encode the least-significant bit position of a field.
- `_MASK` macros encode the already-shifted field mask.
- Full-width 32-bit fields, such as BARs, message addresses, masks, pending bits, TLP header logs, and prefix logs, use `0xFFFFFFFFL`.
- Byte-sized PCI configuration fields use masks such as `0xFFL`; word-sized IDs and controls use masks such as `0xFFFFL`, `0x0000FFFFL`, or `0xFFFF0000L`.
- PCI/PCIe bitfields use one-bit or contiguous multi-bit masks, for example command enable bits, status bits, Max Payload/Read Request size fields, link speed/width fields, MSI table offsets/BIRs, and AER capability flags.

The data model is entirely declarative. These constants expose hardware register layouts but not register addresses, reset values, access permissions, write-one-to-clear behavior, or value enumerations. Callers must combine these masks and shifts with register address macros from the matching NBIO offset header or generated register tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration pattern:

1. Optional address-block comment for a VF configuration block.
2. Register namespace comment.
3. All visible `__SHIFT` macros for that register.
4. All visible `_MASK` macros for that register.
5. The next register namespace comment.

This ordering helps humans and generators pair fields with registers, but it has no execution semantics after preprocessing.

## State Represented

The visible state is PCI and PCIe configuration-space state for virtual functions VF15 through VF19:

- PCI command and status state: I/O, memory, bus-master, SERR, interrupt-disable, parity/error, target/master abort, DEVSEL timing, capability-list presence, and related legacy PCI fields.
- Device identity and class-code state: vendor/device ID, revision, programming interface, subclass, base class, subsystem vendor ID, and subsystem ID.
- Resource state: six BARs, ROM BAR, CardBus CIS pointer, capability pointer, and interrupt line/pin values.
- PCIe device/link capability state: payload limits, phantom functions, extended tags, endpoint L0s/L1 latency, attention/power indicators, role-based error reporting, slot power values, link speed/width/aspm/clock/port-number data, and link training/status bits.
- PCIe device/link control state: error reporting enables, relaxed ordering, max payload/read request sizes, no-snoop, aux power, BCR FLR, ASPM and read-completion boundary, common clock, retrain/link disable, hardware autonomous speed disable, target link speed, compliance, equalization, and de-emphasis controls.
- MSI/MSI-X state: capability metadata, enable/multiple-message fields, 64-bit and per-vector masking capability, table and PBA offsets/BIRs, message address/data, masks, and pending bits.
- PCIe AER state: uncorrectable/correctable error status, masks, severity classification, error capability/control, header logs, and TLP prefix logs.
- ATS and ARI state: enhanced capability list IDs/versions/next pointers, ATS invalidate queue depth/page-aligned/global invalidate capability, ATC enable and STU fields, ARI function-group capabilities/enables, and next-function/function-group fields.

The repeated VF16/VF17/VF18 pattern indicates per-VF configuration-space replicas. The values are not independent software variables; they describe bit positions in hardware-backed configuration registers.

## Dependencies

This chunk depends on surrounding generated AMD register-header conventions:

- Register address or index macros are not defined here. These field masks must be paired with another header, likely the corresponding `*_d.h` or generated offset file for `nbio_2_3`.
- Consumers are expected to use AMDGPU register helpers or equivalent read/modify/write logic that applies `_MASK` and `__SHIFT` consistently.
- Access semantics are not represented. Names such as `STATUS`, `MASK`, `SEVERITY`, `HDR_LOG`, `PENDING`, `CAP`, `CNTL`, and `EN` hint at use, but do not prove read-only, write-one-to-clear, self-clearing, or writeability rules.
- The field meanings follow PCI/PCIe, AER, ATS, ARI, MSI, and MSI-X specifications. This file supplies bit layouts but not protocol-level sequencing requirements.

There are no local type, function, or include dependencies visible in the chunk itself.

## Risks

- The chunk starts at line 68771 inside `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`; the register comment and any earlier fields for that register are outside this chunk. A merged report must not treat the VF15 uncorrectable error status register as complete based only on this chunk.
- The chunk ends at line 71199 after `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT`; the matching `_MASK` macro and the remainder of VF19 are outside this chunk.
- Full-width masks such as `0xFFFFFFFFL` expose entire register dwords. Callers still need access semantics before writing them, especially for BARs, MSI message addresses/data, pending bits, AER logs, and status registers.
- AER status, mask, and severity fields share similar names but have different semantics. Code that confuses `*_STATUS`, `*_MASK`, and `*_SEVERITY` can accidentally clear/report, mask, or reclassify PCIe errors.
- PCIe capability/control fields contain multi-bit encoded values, not arbitrary integers. For example payload size, read request size, link speed, link width, ASPM, table BIR, and offsets must be masked and shifted with valid encoded values.
- Several field names are repeated verbatim across VF16, VF17, and VF18, differing only by VF number. Copy/paste or code-generation mistakes can target the wrong VF namespace while still compiling cleanly.
- Reserved or capability-dependent behavior is not visible. Fields indicating capability presence do not imply that enabling the corresponding control bit is legal in every device state.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`: this chunk contains lines 68771-68802, the visible tail of the register's shift/mask definitions. The comment and any earlier fields are in the previous chunk.
- `BIF_CFG_DEV0_EPF0_VF15_0` before the AER tail: the earlier VF15 PCI configuration and PCIe capability fields are outside this chunk.
- `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`: this chunk contains only the shift definition at line 71199. Its mask and all subsequent VF19 capability, MSI/MSI-X, AER, ATS, and ARI fields are in the next chunk.
- Register address definitions for all visible `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are not present in this `*_sh_mask.h` range.
- Reset values, legal enumerations, access types, write-clear behavior, and hardware sequencing constraints are not visible here and must come from other generated headers, AMD hardware documentation, or consuming driver code.


### chunk_7d226f4ab849_0030 lines 71200-73620

# Chunk Research: chunk_7d226f4ab849_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 71200-73620

## Scope

This chunk is a generated AMD NBIO 2.3 register-field mask/shift header slice. It contains only C preprocessor constants and register comment markers for PCI/PCIe configuration-space fields of NBIF/BIF virtual functions. There are no functions, structs, enums, variables, includes, branches, loops, or direct MMIO/config-space accesses in this range.

The visible line range starts at the final mask for `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`, then covers the rest of the `VF19_0` PCIe capability and advanced capability definitions, all visible definitions for `VF20_0` and `VF21_0`, and the beginning of `VF22_0`. It ends before the `NEXT_PTR_MASK` line for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, so both boundaries are partial register blocks.

## APIs And Exports

The public API surface is a large macro namespace used by AMDGPU register/config helpers and generated register tables. Each field is exported as:

- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>_MASK`

The `VF19_0` section visible here starts after basic PCI header fields and includes:

- Legacy PCI capability tail fields: `MIN_GRANT`, `MAX_LATENCY`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe Capability 2 registers: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific and AER enhanced capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, scratch registers, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status/mask/severity, advanced error capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.

The `VF20_0` and `VF21_0` sections are complete repeated virtual-function PCI config layouts within this chunk. They include:

- Basic PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class code bytes, cache line, latency, header, BIST, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, CardBus CIS pointer, subsystem IDs, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability, device/link capability, control, and status fields through PCIe Capability 2.
- MSI/MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI field groups matching the `VF19_0` tail.

The `VF22_0` section begins at line 73164 and is visible through the first two masks of `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`. It covers the same basic PCI, PCIe, MSI/MSI-X, and early vendor-specific capability fields as the prior virtual functions, but the vendor-specific enhanced capability list is incomplete in this chunk.

All exports are compile-time constants. This chunk does not define register offsets, accessors, reset values, access permissions, or valid enumerated meanings beyond field names and bit positions.

## Control Flow

There is no executable control flow. The implied consuming flow is:

1. AMDGPU/NBIO code includes this `*_sh_mask.h` header with the matching register-offset header.
2. Register helper macros or generated tables combine a register offset with the `__SHIFT` and `_MASK` constants from this file.
3. Callers extract fields from config reads or compose masked values for config writes/read-modify-write operations.
4. Runtime code outside this file performs sequencing for PCIe capability setup, SR-IOV virtual-function configuration, MSI/MSI-X programming, AER handling, ATS/ARI enablement, and link/device control.

The macros imply several hardware/software flows but do not implement them:

- Capability-list traversal via `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Device/link negotiation and control via payload size, read request size, ASPM/power-management, link retrain/disable, equalization, target speed, and status fields.
- Interrupt setup through MSI/MSI-X control, message address/data, table/PBA location, mask, and pending fields.
- Error reporting through AER uncorrectable/correctable status, mask, severity, header log, TLP prefix log, and ECRC capability/control fields.
- Address translation and routing features through ATS and ARI capability/control fields.

## State And Data Model

This chunk has no software-owned mutable state. It describes bit layout for hardware or PCI configuration state exposed per virtual function.

Important state groups represented here include:

- PCI command/status state: I/O, memory, bus-master, SERR, interrupt disable, parity/error/status bits, and capability-list presence.
- Identity and resource mapping state: vendor/device IDs, revision/class bytes, BAR masks, ROM base, subsystem IDs, and capability pointers.
- PCIe endpoint capability state: max payload support/size, extended tags, phantom functions, no-snoop, relaxed ordering, FLR support/initiation, LTR, OBFF, atomic operations, completion timeout, FRS, and ten-bit tag support.
- Link state: supported/current link speed, link width, ASPM/power management, clock power management, link training, data-link active, bandwidth-management notifications, equalization status, crosslink/downstream presence, and DRS fields.
- Interrupt state: MSI enable/capability/multiple-message fields, MSI address/data/mask/pending fields, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- Reliability/error state: AER status/mask/severity fields for data-link, surprise-down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocking, and TLP prefix blocking; plus correctable receive/bad TLP/bad DLLP/replay/advisory/header-overflow fields.
- Advanced virtualization/translation state: ATS invalidate queue depth, page-aligned request, global invalidate support, STU, ATC enable, and ARI function-group/next-function controls.

The repeated `VF20_0`, `VF21_0`, and `VF22_0` prefixes show that these definitions are instance-specific for virtual-function configuration windows. Code must keep the virtual-function index in the macro name aligned with the register offset selected by the companion address header.

## Dependencies

The chunk depends only on the C preprocessor syntactically, but it is useful only with surrounding AMDGPU generated-register infrastructure:

- The matching `nbio_2_3_offset.h` or related address header that defines offsets for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` register names.
- AMDGPU/NBIO helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention for masked reads/writes.
- PCI, PCIe, SR-IOV, MSI/MSI-X, AER, ATS, and ARI management code outside this header that supplies access ordering, locking, validation, and policy.
- The rest of this generated file for neighboring virtual functions and for the partial registers cut by this chunk.
- Hardware register database or ASIC documentation for reset values, read/write permissions, write-one-to-clear behavior, reserved-bit handling, and valid field values.

No local include or symbol dependency is declared in this range because the file is a generated macro catalog.

## Risks And Invariants

- Exact bit layout is the main invariant. A wrong mask or shift can compile cleanly while causing config writes to alter adjacent PCIe control, error, or interrupt fields.
- Shift/mask pairs must remain synchronized and retain their generated names. Token-pasting consumers can fail or target the wrong field if the macro spelling changes.
- This range starts in the middle of `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`; the corresponding `__SHIFT` is immediately before the chunk and must be merged from the previous chunk for a complete register view.
- This range ends in the middle of `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; `NEXT_PTR_MASK` and subsequent vendor-specific/AER/ATS/ARI definitions are outside this chunk.
- Repeated virtual-function blocks are highly similar. Copying a `VF20_0` mask into `VF21_0` or `VF22_0` code could compile but access the wrong generated register constant or config window.
- Many fields are control bits with side effects or status bits with special write semantics in PCIe hardware, especially FLR initiation, link retraining, error status, mask/severity registers, MSI/MSI-X enable/mask/pending, ECRC controls, ATS enable, and ARI controls. This header alone does not encode those access semantics.
- `L`-suffixed high-bit masks such as `0x80000000L` should be used through existing AMD register helpers to avoid signedness or width mistakes in new code.
- Reserved or opaque fields such as `DEVICE_STATUS2__RESERVED` should be preserved unless hardware documentation explicitly allows programming them.

## Unresolved Cross-Chunk References

- Lines before 71200 contain the start of `VF19_0` and the `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT` definition, plus the earlier basic PCI header fields for `VF19_0`.
- Lines after 73620 contain `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__NEXT_PTR_MASK`, the rest of the `VF22_0` vendor-specific/AER/ATS/ARI definitions, and later virtual-function blocks.
- The address/offset definitions for these mask names are outside this `*_sh_mask.h` range and must be resolved from the companion NBIO 2.3 offset header.
- Runtime users that program or read these fields are outside the chunk, so sequencing and side-effect behavior must be resolved from AMDGPU NBIO/SR-IOV/PCIe code and hardware documentation during merged-file research.


### chunk_2faaa7b4dff4_0031 lines 73621-76046

# Chunk Research: chunk_2faaa7b4dff4_0031

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 73621-76046

## Scope

This chunk is part of a generated AMD NBIO register mask header. It contains C preprocessor macros only: `#define` constants for register bit shifts and bit masks. There are no functions, structs, executable statements, includes, or local storage declarations in this range.

The range covers 2,137 macro definitions and 281 comment lines. The macro families are all under `BIF_CFG_DEV0_EPF0_*`, describing PCI/PCIe configuration-space fields for SR-IOV virtual functions:

- Tail of `VF22`, starting mid-register at `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__NEXT_PTR_MASK`, then the rest of VF22's vendor-specific, AER, ATS, and ARI capability masks.
- Complete repeated blocks for `VF23`, `VF24`, and `VF25`.
- Beginning of `VF26`, from `VENDOR_ID` through `BASE_ADDR_4`.

## API Surface

The exported API is the macro namespace consumed by AMD GPU/NBIO code that needs to encode, decode, mask, or update PCIe config fields. Each register field generally has two macros:

- `<REGISTER>__<FIELD>__SHIFT`, the starting bit position.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for that field.

For full-width register payloads, the mask is commonly `0xFFFFFFFFL`; for byte/word PCI config fields, masks such as `0xFFL` and `0xFFFFL` are used. Multi-field registers use masks matching PCI/PCIe layout, for example capability-list IDs/version/next-pointer fields use `0x0000FFFFL`, `0x000F0000L`, and `0xFFF00000L`.

Major register groups visible in the complete VF23-VF25 blocks include:

- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers and their 64-bit variants, plus `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Extended PCIe capabilities: vendor-specific capability headers and scratch registers, AER capability list/status/mask/severity/capability-control/header-log/TLP-prefix-log registers, ATS capability/control registers, and ARI capability/control registers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is lexical organization:

1. VF22 capability tail continues from a previous chunk.
2. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` introduces VF23 at line 73860.
3. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` introduces VF24 at line 74556.
4. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp` introduces VF25 at line 75252.
5. `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp` introduces VF26 at line 75948 and continues past this chunk.

Consumer code performs the actual reads/writes and bit manipulation elsewhere, typically by applying these masks and shifts to MMIO/config-space register values.

## State

This header chunk holds compile-time constants only. It does not allocate or mutate driver state. The state modeled by the constants is external hardware/configuration state for NBIO/BIF PCIe virtual-function config space.

Relevant modeled state categories include:

- Enable and status bits in PCI `COMMAND`/`STATUS`.
- BAR and ROM address fields.
- Interrupt routing and MSI/MSI-X enable, mask, table, PBA, and pending state.
- PCIe link/device capability and control fields, including relaxed ordering, no-snoop, max payload/read request, link speed/width, ASPM, common clock, retrain, slot clock, and related status bits.
- AER correctable/uncorrectable error status, masks, severity, header logs, and TLP prefix logs.
- ATS and ARI capability/control state for address translation and alternative routing ID behavior.

## Dependencies

This chunk depends on the broader generated header contract:

- Unique macro names across `nbio_2_3_sh_mask.h`.
- Matching address/register-name definitions in companion NBIO headers, especially register offset headers for the same ASIC/register block.
- Consumer-side helper macros or inline functions that combine `*_MASK` and `*_SHIFT` values to extract or compose fields.
- PCIe architectural definitions implied by the register field names, including PCI config header, PCIe capability, MSI/MSI-X, AER, ATS, ARI, and vendor-specific extended capability layouts.

There are no direct C include dependencies introduced here because this range contains only macro definitions.

## Risks

- The file is generated and highly repetitive. Manual edits risk subtle mismatches between a field's `__SHIFT` and `_MASK`, or between equivalent VF blocks.
- The range starts in the middle of the VF22 vendor-specific enhanced capability register. The corresponding `CAP_ID` and `CAP_VER` macros for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` are outside this chunk.
- The range ends inside the VF26 standard PCI header block at `BASE_ADDR_4`; later VF26 fields are outside this chunk.
- Most masks use `L`-suffixed constants. On typical supported kernel builds this is conventional, but consumers must still avoid signed-width assumptions when combining full-width masks such as `0xFFFFFFFFL`.
- Because VF23, VF24, and VF25 are mechanically identical patterns with only the VF number changed, duplicate-generation errors would be hard to spot by inspection unless compared against the source register database or companion offset header.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of VF22 and the first five macros for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; this chunk starts with only its `NEXT_PTR_MASK`.
- Next chunk: contains the remainder of VF26 after `BIF_CFG_DEV0_EPF0_VF26_0_BASE_ADDR_4`, likely including `BASE_ADDR_5`, `BASE_ADDR_6`, remaining standard PCI fields, PCIe capability groups, MSI/MSI-X groups, AER, ATS, and ARI groups.
- Companion source needed for full semantic mapping: the corresponding `*_offset.h` or register-address header that maps these field masks to numeric register addresses.
- Consumer code not visible here determines whether status bits are read-only, write-one-to-clear, writable controls, or capability constants.


### chunk_342e1dbb2ec1_0032 lines 76047-78469

# Chunk Research: chunk_342e1dbb2ec1_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 76047-78469

## Scope And Role

This chunk is a generated AMDGPU NBIO 2.3 register field shift/mask header section. It defines C preprocessor constants for PCIe configuration-space bitfields for NBIF0 device 0, endpoint function 0 virtual functions. It contains no functions, structs, enums, or executable statements.

The visible API is a macro namespace for `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. Each register field is exposed as a `__SHIFT` macro and a matching `_MASK` macro. The requested range contains 2,142 `#define` lines: 1,071 shift definitions and 1,071 mask definitions.

Coverage by VF instance:

- `VF26_0`: tail of the VF26 configuration block, from `BASE_ADDR_5` through `PCIE_ARI_CNTL`.
- `VF27_0`: complete visible block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF28_0`: complete visible block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF29_0`: beginning/middle of the VF29 block, from `VENDOR_ID` through `MSIX_CAP_LIST`, ending before `MSIX_MSG_CNTL`.

## APIs And Visible Entry Points

The exported names follow the generated AMD register convention:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`: bit position for a field within the named PCI configuration register.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`: mask for extracting or preserving the field.
- Comment markers such as `//BIF_CFG_DEV0_EPF0_VF27_0_DEVICE_CNTL` and `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp` group the generated definitions.

Major visible register families:

- Basic PCI configuration header fields: vendor/device ID, command, status, revision/class/interface, cache-line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability registers: MSI capability list/control, message address low/high, message data, mask, pending bits, 64-bit variants, and MSI-X capability list. Complete MSI-X message-control/table/PBA definitions are present for VF26-VF28 but are outside the visible VF29 tail.
- PCIe vendor-specific extended capability registers: enhanced capability list, vendor-specific header, and two scratch registers for VF26-VF28.
- Advanced Error Reporting registers: AER enhanced capability list; uncorrectable error status/mask/severity; correctable error status/mask; advanced error capability/control; header logs 0-3; and TLP prefix logs 0-3 for VF26-VF28.
- ATS and ARI extended capability registers: ATS capability/control and ARI capability/control for VF26-VF28.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative compile-time metadata.

The structural flow is sequential and repetitive:

1. Finish VF26 after earlier chunk content already defined the first part of that virtual function's PCI config block.
2. Define complete VF27 PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field masks/shifts.
3. Repeat the same shape for VF28.
4. Begin VF29 and define its PCI config header, PCIe capability, and MSI fields through `MSIX_CAP_LIST`, then stop at the line-range boundary.

Downstream code is expected to combine these field macros with companion register address/offset macros and register access helpers. Typical consumers read a register value, clear a field with `_MASK`, shift a new field value by `__SHIFT`, then write the updated register value, or read and decode status bits by masking and shifting.

## State And Data

All state represented here is hardware state encoded in NBIO PCIe configuration-space bitfields for SR-IOV-style virtual functions.

Important state categories:

- PCI command/status state: I/O and memory-space enablement, bus master enablement, special-cycle/memory-write-invalidate/VGA-palette/snoop/parity/SERR/interrupt-disable controls, plus interrupt, capability-list, master-abort, target-abort, system-error, and parity status bits.
- Identity and address state: vendor/device IDs, revision/class/prog-if bytes, BAR base-address fields, subsystem vendor/device IDs, ROM base, CardBus CIS pointer, and capability-list pointers.
- PCIe device/link state: supported payload size, phantom/extended tags, acceptable latencies, role-based error reporting, slot power limits, FLR capability, error-report enable bits, max read request size, FLR initiation, current and supported link speeds/widths, link training, data-link active, bandwidth management, DRS signaling, equalization status, crosslink/presence detection, and de-emphasis state.
- PCIe capability 2 state: completion-timeout capabilities/control, ARI forwarding, atomic operation support/control, ID-based ordering, LTR enablement, emergency power reduction, 10-bit tag support/control, OBFF, TLP prefix support/blocking, and FRS support.
- Interrupt state: MSI enable/multiple-message/64-bit/per-vector mask capability, MSI message address/data, MSI mask and pending bit arrays, and MSI-X capability list/control/table/PBA fields for the complete VF26-VF28 sections.
- Error-reporting state: uncorrectable and correctable PCIe AER status/mask/severity fields, first-error pointer, ECRC generation/check capability and enablement, multiple-header recording, TLP prefix log presence, header log words, and TLP prefix log words.
- ATS/ARI state: ATS invalidate queue depth, page-aligned request support, STU, ATS enablement; ARI MFVC/function-groups/next-function-number capabilities and MFVC/ACS/function-group controls.

## Dependencies

This chunk depends on the broader generated AMDGPU ASIC register include ecosystem:

- Companion NBIO 2.3 offset/address headers provide the register addresses. This `_sh_mask.h` slice only provides field positions and masks.
- Adjacent chunks of `nbio_2_3_sh_mask.h` provide the missing beginning of VF26 and the continuation of VF29.
- Register access helpers elsewhere in AMDGPU combine address macros with these shift/mask macros for MMIO or PCI configuration-space read/modify/write operations.
- Token-pasting callers may depend on exact generated spelling, including `BIF_CFG_DEV0_EPF0`, `VF<n>_0`, register names, field names, `__SHIFT`, and `_MASK` suffixes.
- The repeated VF blocks implicitly depend on the SR-IOV virtual-function numbering and the corresponding hardware address blocks, shown by `addressBlock` comments for VF27, VF28, and VF29.

## Risks And Edge Cases

- The range starts at `VF26_0_BASE_ADDR_5`; the earlier VF26 definitions for vendor/device ID, command/status, revision/class, BARs 1-4, and BIST are outside this chunk. A chunk-local parser would see VF26 as incomplete by design.
- The range ends at `VF29_0_MSIX_CAP_LIST`; the VF29 `MSIX_MSG_CNTL`, MSI-X table/PBA, vendor-specific, AER, ATS, and ARI definitions continue after this chunk.
- The repeated VF27/VF28 blocks have highly similar names and identical-looking fields. Copying a macro from the wrong VF instance can compile while targeting the wrong virtual function.
- Some registers are capability/status words where writes may have side effects in hardware, especially status bits, AER status, FLR initiation, link control, MSI/MSI-X controls, and ATS/ARI controls. These macros do not encode write semantics.
- Reserved fields such as `DEVICE_STATUS2__RESERVED` are exposed with masks. Consumers should preserve reserved bits unless the hardware programming guide requires a specific write value.
- Multi-bit fields require masking and shifting as a pair. Using a `_MASK` without applying the matching `__SHIFT`, or assuming masks are already shifted field values, will decode or program wrong values.
- All constants use generated long integer literals such as `0xFFFFFFFFL`, `0x80000000L`, and 16-bit-looking masks with an `L` suffix. Code should avoid narrowing signed intermediates when combining full-width masks.
- AER field groups repeat across status, mask, and severity registers with the same bit positions but different meanings. Cross-using status/mask/severity macros can produce plausible but wrong code.

## Unresolved Cross-Chunk References

- The beginning of the VF26 address block is immediately before line 76047 and is needed for a complete VF26 register list.
- The remainder of the VF29 address block starts after line 78469, beginning with `BIF_CFG_DEV0_EPF0_VF29_0_MSIX_MSG_CNTL` and continuing through vendor-specific, AER, ATS, and ARI groups.
- Earlier chunks likely define VF0-VF25 blocks with the same generated shape; they are needed to confirm whether every VF instance has identical PCIe capability layout.
- Later chunks likely continue VF29 and subsequent VF instances, if present; those are needed to understand the full virtual-function count covered by this header.
- Register address definitions, base indices, and actual AMDGPU programming sequences are outside this shift/mask header and must be resolved from companion NBIO generated headers and driver source.


### chunk_b020f360c885_0033 lines 78470-81022

# Chunk Research: chunk_b020f360c885_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 78470-81022

## Scope

This chunk is a generated AMD NBIO 2.3 register field mask/shift header segment. It contains only C preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no functions, types, inline helpers, runtime branches, includes, or direct register access calls in this range. The useful API surface is the set of exported macro names consumed by driver code that packs, unpacks, clears, or tests hardware register fields.

## API Surface

The chunk exposes bitfield definitions for these visible register families:

- Tail of `BIF_CFG_DEV0_EPF0_VF29_0_*` PCI configuration masks, starting at `MSIX_MSG_CNTL` and continuing through PCIe vendor-specific, AER, ATS, and ARI capability fields at lines 78470-78729.
- Complete visible `BIF_CFG_DEV0_EPF0_VF30_0_*` PCI configuration mask set at lines 78732-79424. This includes vendor/device IDs, command/status, BARs, PCIe capability, device/link capability/control/status, MSI/MSI-X, vendor-specific capability, AER status/mask/severity, header/TLP prefix logs, ATS, and ARI fields.
- Repeated SR-IOV virtual-function register blocks for `VF0` through `VF5`, plus the beginning of `VF6`, under `BIF_BX_DEV0_EPF0_VF*_...` and `RCC_DEV0_EPF0_VF*_...` prefixes at lines 79428-81022.

The address block markers visible in the chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp` at line 78732.
- For each `VF0` through `VF5`: `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2` blocks at lines 79428-80943.
- `VF6` starts with `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, and `BIF_BX ... BIFPFVFDEC1` at lines 80946-81022, but this chunk ends before the full `VF6` block is visible.

## Register Field Groups

### VF29 PCIe capability tail

Lines 78470-78729 finish the `VF29_0` config-space definitions started in a prior chunk. Visible fields include:

- MSI-X message control, table, and pending-bit-array pointers.
- PCIe vendor-specific enhanced capability header and scratch payload fields.
- Advanced Error Reporting enhanced capability, uncorrectable error status/mask/severity, correctable error status/mask, AER control, header logs, and TLP prefix logs.
- ATS enhanced capability/capability/control fields.
- ARI enhanced capability/capability/control fields.

This section is structurally identical to the `VF30_0` PCIe capability tail that follows, suggesting generated per-VF repetition.

### VF30 PCI configuration block

Lines 78732-79424 define a full visible PCI config-space map for `BIF_CFG_DEV0_EPF0_VF30_0_*`. The macros cover:

- Standard PCI header fields: IDs, command/status, revision/class, cache/latency/header/BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability list and core PCIe fields: capability flags, device capability/control/status, link capability/control/status, and PCIe 2.0-style device/link capability/control/status 2 registers.
- MSI and MSI-X capability fields: message control, address/data, mask/pending state, MSI-X table and PBA location.
- PCIe extended capability blocks: vendor-specific capability, AER, ATS, and ARI.

Most field masks align with standard PCIe bit positions, such as `COMMAND__BUS_MASTER_EN_MASK`, AER uncorrectable error bits, and MSI/MSI-X enable/mask bits. Consumers are expected to combine the `SHIFT` and `MASK` macros with register read/write helpers defined elsewhere.

### SR-IOV VF0-VF5 repeated runtime-control blocks

Lines 79428-80943 repeat the same layout for `VF0` through `VF5`:

- `SYSPFVFDEC`: indirect MMIO index/data registers using `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- `RCC ... BIFPFVFDEC1`: error and configuration registers including `RCC_ERR_LOG`, doorbell aperture enable, config memory size/reserved payload, and `RCC_IOV_FUNC_IDENTIFIER`.
- `BIF_BX ... BIFPFVFDEC1`: BME status, atomic unsupported-request logs with clear bits, self-ring doorbell GPA aperture base/control, HDP register/memory coherency flush controls, GPU HDP flush request/done bitmaps, transaction pending status, LUT bypass, mailbox transfer/receive buffers, mailbox handshake/control/interrupt bits, and VM/HV mailbox packed message/interrupt/ack bits.
- `RCC ... BIFDEC2`: four GFX MSI-X vector entries, each with address low/high, message data, and control mask bit, plus a four-bit GFX MSI-X PBA.

The `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` registers expose per-client bit positions such as SDMA, CP, VCN/UVD, VCE, IH, and MP client bits. Driver code must preserve the generated bit positions because these constants drive hardware-visible flush handshakes.

### VF6 partial runtime-control block

Lines 80946-81022 start the same SR-IOV layout for `VF6`. Visible definitions cover:

- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- RCC error log, doorbell enable, config memory size/reserved, and IOV function identifier.
- BME status, atomic error log and clear bits, doorbell self-ring GPA aperture base/control, and HDP register/memory coherency flush controls.

The chunk ends after `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL__HDP_MEM_FLUSH_ADDR__SHIFT`; the matching mask and the rest of the `VF6` block are expected in the next chunk.

## Control Flow

There is no executable control flow in this chunk. Compile-time control is also absent: no `#if`, `#ifdef`, `#include`, or conditional macro definitions appear in the requested range. The only flow implied by the source is structural ordering:

1. Finish the previous `VF29_0` PCI config capability block.
2. Define the `VF30_0` PCI config block.
3. Define repeated per-VF runtime/SR-IOV blocks for `VF0` through `VF5`.
4. Start the `VF6` runtime/SR-IOV block.

Runtime behavior is external to this header. Consumers will read or write hardware registers, apply these masks, shift values into field positions, and interpret status/clear/enable bits.

## State Model

The macros describe hardware state rather than software-owned state:

- PCI config state: command bits, BAR values, capability pointers, device/link capabilities, MSI/MSI-X state, AER status/mask/severity, ATS and ARI control.
- Per-VF SR-IOV state: BME low detection and clear bits, atomic request error status and clear bits, doorbell aperture base/control, HDP coherency flush request/done state, mailbox data and handshake bits, VM/HV mailbox packed message fields, transaction pending state, and MSI-X vector/PBA state.
- Error state: AER uncorrectable/correctable status, RCC invalid SR-IOV register access, doorbell read access status, atomic unsupported-request categories, and header/TLP logs.

The clear bits embedded in some registers, especially `CLEAR_DMA_ON_BME_LOW` and `CLEAR_UR_ATOMIC_*`, imply write-one-to-clear behavior in the hardware contract, but the header itself does not enforce access semantics.

## Dependencies

Direct dependencies are minimal because this header segment only declares macros. It depends on:

- The surrounding generated register-header naming convention in `nbio_2_3_sh_mask.h`.
- Companion address/offset headers for NBIO 2.3 registers, likely used with these mask/shift definitions to locate the actual MMIO/config registers.
- AMDGPU/NBIO/SR-IOV driver code that expects these exact macro names and bit positions.
- The C preprocessor and integer literal widths. Masks use `L`-suffixed constants, so downstream code must handle them as long integer constants and cast as needed for 32-bit register operations.

## Risks

- Generated-name fragility: consumers refer to long exact macro names. Any generator drift, prefix typo, or VF index mismatch can silently break build-time symbol resolution or cause wrong-field access if a similarly named macro is used.
- Boundary truncation: this chunk begins in the middle of the `VF29_0` PCIe capability definitions and ends in the middle of the `VF6` BIF block. Whole-file analysis must merge adjacent chunks to verify no macro groups are missing or duplicated.
- Hardware semantic risk: some masks represent status, mask, severity, enable, ack, valid, pending, and clear fields with similar bit positions. Driver code must choose read/modify/write behavior according to the register semantics, not just the mask name.
- Repetition risk: `VF0` through `VF5` blocks are highly repetitive, which makes copy-generation errors difficult to spot manually. The visible pattern suggests consistency, but final validation should compare all VF blocks mechanically.
- Width risk: fields such as BARs, config memory size, message address/data, mailbox payloads, and header logs use full `0xFFFFFFFFL` masks. Consumers need to avoid shifting full-width fields incorrectly and preserve 32-bit register access boundaries.

## Unresolved Cross-Chunk References

- The `VF29_0` section visible at line 78470 is a continuation from the previous chunk. Earlier VF29 standard PCI header and initial PCIe capability fields are not visible here.
- The source likely contains address/offset definitions in a companion header or earlier/later generated files; this chunk only provides field masks and shifts.
- The `VF6` block is incomplete at line 81022. The matching `HDP_MEM_COHERENCY_FLUSH_CNTL` mask, `GPU_HDP_FLUSH_REQ/DONE`, mailbox, VM/HV mailbox, and `RCC ... BIFDEC2` MSI-X vector/PBA definitions are expected after this chunk.
- Final per-file research should reconcile this chunk with neighboring chunks to confirm the full set of virtual functions represented by the generated NBIO 2.3 register map and to determine whether `VF30_0` is the last PCI config VF while `VF6` continues a different address-block family.


### chunk_2ec30f793fb9_0034 lines 81023-83647

# Chunk Research: chunk_2ec30f793fb9_0034

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 81023-83647

## Scope And Role

This chunk is a generated AMDGPU NBIO 2.3 register shift/mask header section. It exports C preprocessor constants only; there are no functions, structs, enums, inline helpers, branches, loops, or runtime side effects in the chunk.

The visible macro API describes SR-IOV virtual-function register fields for `DEV0_EPF0` VFs. The range starts at the final mask for `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL`, covers the rest of VF6 visible in this slice, covers complete repeated VF7 through VF15 groups, and ends after the two shift definitions for `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`. It contains 2021 `#define` lines.

## APIs And Visible Entry Points

The exported names follow the generated AMD register convention:

- `*_REGNAME__FIELD__SHIFT`: field bit position inside the hardware register.
- `*_REGNAME__FIELD_MASK`: field bit mask for read/modify/write or decode operations.
- Comment markers such as `//BIF_BX_DEV0_EPF0_VF9_GPU_HDP_FLUSH_REQ` identify the register whose fields follow.
- `// addressBlock:` comments identify generated address-space groupings. This chunk includes `SYSPFVFDEC`, `RCC ... BIFPFVFDEC1`, `BIF_BX ... BIFPFVFDEC1`, and `RCC ... BIFDEC2` blocks.

Major visible register families:

- `BIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for indirect MMIO offset/data windows. The index has `MM_OFFSET` bits and an `MM_APER` high bit; data and high-offset registers expose full-width fields.
- `RCC_DEV0_EPF0_VF*_RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER` for RCC-side VF error/status, doorbell aperture enable, memory sizing/configuration, and IOV identity fields.
- `BIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG` for bus-master-enable and unsupported-request atomic error status plus clear bits.
- `BIF_BX_DEV0_EPF0_VF*_DOORBELL_SELFRING_GPA_APER_BASE_HIGH/LOW/CNTL` for self-ring GPA doorbell aperture base, enable, mode, and size fields.
- `BIF_BX_DEV0_EPF0_VF*_HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE` for HDP register/memory coherency flush address bits and per-engine flush request/done bits.
- `BIF_BX_DEV0_EPF0_VF*_BIF_TRANS_PENDING` and `NBIF_GFX_ADDR_LUT_BYPASS` for master/slave transaction-pending status and address LUT bypass control.
- `BIF_BX_DEV0_EPF0_VF*_MAILBOX_MSGBUF_TRN_DW0..DW3`, `MAILBOX_MSGBUF_RCV_DW0..DW3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX` for transmit/receive mailbox payloads, valid/ack handshakes, interrupt enables, and compact VM/HV mailbox data/status bits.
- `RCC_DEV0_EPF0_VF*_GFXMSIX_VECT0..VECT3_ADDR_LO/HI/MSG_DATA/CONTROL` and `GFXMSIX_PBA` for four MSI-X vectors per VF, including message address/data, per-vector mask bit, and pending bits.

## Control Flow

There is no executable control flow in this chunk. The file is declarative hardware metadata.

The structural flow is generated and repetitive:

1. Complete the VF6 `BIFPFVFDEC1` tail, beginning with an already-started HDP memory coherency flush control register and continuing through HDP flush request/done, transaction pending, LUT bypass, mailbox buffers/control, mailbox interrupts, and VM/HV mailbox fields.
2. Define VF6 `RCC ... BIFDEC2` MSI-X vector and pending-bit fields.
3. For each complete VF7 through VF15 block, define `SYSPFVFDEC` indirect MMIO fields, RCC `BIFPFVFDEC1` error/config/IOV fields, BIF `BIFPFVFDEC1` BME/atomic/doorbell/HDP/mailbox fields, and RCC `BIFDEC2` MSI-X fields.
4. Start VF16 with `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and BIF `BIFPFVFDEC1` fields through the first two `MAILBOX_INT_CNTL` shifts. The matching `MAILBOX_INT_CNTL` masks and subsequent VF16 VM/HV mailbox and MSI-X fields are outside this chunk.

Downstream driver control flow is expected to come from AMDGPU register access code that includes this header with companion offset headers, shifts values by `__SHIFT`, masks them with `_MASK`, and uses register read/modify/write helpers.

## State And Data

All state described here is hardware register state encoded as bitfields. The constants do not store runtime state in memory.

Important state categories:

- Indirect MMIO window state: `MM_INDEX` selects low offset bits and aperture, `MM_INDEX_HI` carries high offset bits, and `MM_DATA` carries the 32-bit data payload. These appear for VF7 through VF16; VF6's corresponding start is outside this range.
- RCC VF status/configuration: invalid SR-IOV register access status, doorbell read-access status, doorbell aperture enable, memory-size/config-reserved words, function identifier, and `IOV_ENABLE`.
- BIF error and clear state: `BIF_BME_STATUS` reports `DMA_ON_BME_LOW` and provides `CLEAR_DMA_ON_BME_LOW`; `BIF_ATOMIC_ERR_LOG` reports unsupported atomic opcode, request-enable-low, length, and non-relaxed issues with separate clear bits at the upper halfword.
- Doorbell aperture state: self-ring GPA base is split into high and low full-width registers, while control provides enable at bit 0, mode at bit 1, and size in bits covered by `0x000FFF00L`.
- HDP coherency state: register and memory coherency flush controls each expose a flush-address bit, while GPU HDP flush request/done registers expose CP0 through CP9 plus SDMA0 and SDMA1 bits.
- Transaction and address translation state: `BIF_TRANS_PENDING` has separate master and slave pending bits; `NBIF_GFX_ADDR_LUT_BYPASS` has a single bypass bit.
- Mailbox state: transmit and receive message buffers are four 32-bit data words each; `MAILBOX_CONTROL` uses transmit valid/ack bits at 0/1 and receive valid/ack bits at 8/9; `MAILBOX_INT_CNTL` enables valid and ack interrupts; `BIF_VMHV_MAILBOX` packs interrupt enables, 4-bit transmit/receive data fields, valid bits, and ack bits.
- MSI-X state: each VF has four GFX MSI-X vectors with 32-bit high address, aligned low address (`MSG_ADDR_LO` starts at bit 2 and masks `0xFFFFFFFCL`), 32-bit message data, and a single mask bit. `GFXMSIX_PBA` exposes four pending bits.

Most masks use 32-bit-looking `L`-suffixed literals. Full-register data fields use `0xFFFFFFFFL`; single-bit fields use one-hot masks; multi-bit fields such as mailbox data and doorbell aperture size use narrower contiguous masks.

## Dependencies

This chunk depends on the generated AMDGPU NBIO ASIC register include ecosystem:

- Companion NBIO 2.3 offset/address headers provide the register addresses. This `_sh_mask.h` file only provides field positions and masks.
- Earlier and later parts of `nbio_2_3_sh_mask.h` provide adjacent generated field definitions for the same VF families and for VFs not complete in this range.
- Downstream code depends on exact macro spelling, including `BIF_BX_DEV0_EPF0_VF*` versus `RCC_DEV0_EPF0_VF*` prefixes and `TRN`, `RCV`, `VMHV`, `GFXMSIX`, and `SELFRING_GPA` names.
- Register access helpers elsewhere in the AMDGPU driver combine these macros with address macros and hardware read/write operations.
- The repeated VF layout is a generated contract: VF7 through VF15 have parallel field names and bit layouts in this chunk, while VF6 and VF16 are only partial because of chunk boundaries.

## Risks And Edge Cases

- The chunk starts mid-register. Line 81023 contains only the `HDP_MEM_FLUSH_ADDR_MASK` for VF6; the matching comment and `__SHIFT` are immediately before this range.
- The chunk ends mid-register. Line 83647 contains `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL__ACK_INT_EN__SHIFT`; the corresponding `VALID_INT_EN_MASK`, `ACK_INT_EN_MASK`, VF16 `BIF_VMHV_MAILBOX`, and subsequent VF16 MSI-X definitions continue after this range.
- VF6 is incomplete in this chunk: its `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, early BIF `BIFPFVFDEC1`, and part of HDP coherency fields are defined before line 81023.
- VF16 is incomplete in this chunk: only `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, and BIF `BIFPFVFDEC1` through the first two mailbox interrupt shifts are visible.
- The repeated VF7-VF15 blocks are easy to copy incorrectly. A macro for the wrong VF number or wrong `RCC`/`BIF_BX` prefix can compile while addressing or decoding a different VF register field.
- Status/clear registers mix low status bits with high clear bits, especially `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Write paths must avoid treating the clear masks as ordinary status values.
- Mailbox valid/ack handshakes are split between transmit and receive directions. Confusing `TRN_MSG_ACK` with `RCV_MSG_ACK`, or enabling interrupts without clearing stale state, can produce incorrect mailbox behavior at the driver level.
- MSI-X low-address masks require alignment because `MSG_ADDR_LO` starts at bit 2. Code that writes unaligned message addresses would lose low bits under the mask.
- The header exposes raw hardware contracts without semantic validation. Invalid doorbell aperture sizes, LUT bypass settings, or HDP flush sequencing errors would not be caught by the preprocessor.

## Unresolved Cross-Chunk References

- Lines before 81023 are needed to complete VF6, including the start of `BIF_BX_DEV0_EPF0_VF6_HDP_MEM_COHERENCY_FLUSH_CNTL` and the preceding VF6 MMIO/RCC/BIF definitions.
- Lines after 83647 are needed to complete `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL` masks and the rest of VF16 mailbox/MSI-X definitions.
- Companion generated address headers are required to map these field masks to actual register offsets.
- Driver call sites that use these macros are outside this chunk, so the actual programming sequences for HDP flushes, mailbox handshakes, doorbell aperture setup, and MSI-X programming remain unresolved here.
- Neighboring chunks are needed to confirm whether the same pattern continues for later VFs and to compare any non-repeated fields outside VF7-VF15.


### chunk_4ccf26f7f9f1_0035 lines 83648-86286

# Chunk Research: chunk_4ccf26f7f9f1_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 83648-86286

## Scope

This chunk is a data-only section of the generated NBIO 2.3 shift/mask header. It contains C preprocessor constants for SR-IOV virtual-function NBIF/RCC register fields. There are no functions, structs, enums, include directives, conditionals, or executable statements in this range.

The requested range contains 2,015 visible `#define` lines: 1,007 `__SHIFT` macros and 1,008 `_MASK` macros. The one-extra mask is a chunk-boundary artifact: line 83648 starts with masks for `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`, whose shift definitions are on lines 83646-83647 outside the requested range. The range also ends mid-register at `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED__CONFIG_RESERVED__SHIFT`; its matching mask and later VF27 fields continue after line 86286.

## APIs And Data Defined

The exposed API is the generated register-field macro contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the field bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted bit mask value, generally with an `L` suffix.
- Exact macro spelling is part of the compile-time interface because AMD register helper code commonly uses generated names or token-pasting conventions with the matching offset header.

The visible virtual-function coverage is:

- Partial VF16 tail: `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL`, `BIF_BX_DEV0_EPF0_VF16_BIF_VMHV_MAILBOX`, and the complete VF16 RCC GFX MSI-X vector/PBA block.
- Complete VF17 through VF26 repeated blocks: `SYSPFVFDEC`, RCC `BIFPFVFDEC1`, BIF `BIFPFVFDEC1`, and RCC `BIFDEC2`.
- Partial VF27 head: `SYSPFVFDEC` and the opening RCC `BIFPFVFDEC1` fields through the shift for `RCC_CONFIG_RESERVED`.

For each complete VF17-VF26 instance, the chunk defines the same register-field families:

- System PF/VF MMIO indexing: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` fields for indirect MMIO offset/data access.
- RCC status/configuration: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`.
- BIF status and error logging: BME-low status/clear bits and unsupported atomic request error bits plus clear bits.
- Doorbell self-ring GPA aperture fields: base high/low, enable, mode, and size.
- HDP coherency and flush state: register/memory flush controls plus `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` bits for `CP0`-`CP9` and `SDMA0`-`SDMA1`.
- Transaction and address-routing status: master/slave transaction pending bits and `NBIF_GFX_ADDR_LUT_BYPASS`.
- VF mailbox registers: four transmit dwords, four receive dwords, mailbox valid/ack control bits, mailbox interrupt enable bits, and compact VM/HV mailbox data/valid/ack/interrupt fields.
- MSI-X table/PBA fields: four GFX MSI-X vectors, each with address low/high, message data, and mask bit, plus pending bits 0-3 in `GFXMSIX_PBA`.

## Control Flow

There is no direct runtime control flow in this chunk. These macros become operands for runtime register access paths elsewhere in the AMDGPU driver.

A typical consuming flow is:

1. NBIO, power-management, or virtualization code includes `nbio_2_3_sh_mask.h` together with `nbio_2_3_offset.h`.
2. Code selects a VF-specific register offset such as `BIF_BX_DEV0_EPF0_VF<n>_GPU_HDP_FLUSH_REQ` or `RCC_DEV0_EPF0_VF<n>_GFXMSIX_VECT0_CONTROL` from the offset header.
3. The corresponding `__SHIFT` and `_MASK` macros from this file are used to compose writes, update selected fields, poll status bits, or decode readback values.
4. Hardware state changes or is observed for VF MMIO access, doorbells, HDP flush completion, mailbox exchange, transaction drain status, MSI-X routing, and SR-IOV error/status reporting.

Bad constants here can therefore create behavioral faults even though the header itself contains no branches or calls. A wrong field location can make software clear the wrong error bit, poll the wrong flush-done bit, enable the wrong mailbox interrupt, mask the wrong MSI-X vector, or corrupt a VF doorbell/GPA aperture field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes on its own.
- Consumer writes can affect per-VF indirect MMIO indexing, doorbell aperture enablement and sizing, BME-low and atomic-error clear bits, HDP flush requests, mailbox transmit/receive acknowledgment bits, VM/HV mailbox interrupt enables, and MSI-X mask bits.
- Consumer reads can observe invalid SR-IOV access status, doorbell read access status, DMA-on-BME-low status, atomic unsupported-request causes, HDP flush completion, pending BIF transactions, mailbox valid/ack state, VM/HV mailbox data, and MSI-X pending bits.
- Masks are already shifted into register position; consumers should not treat `_MASK` values as unshifted widths.
- Several registers have paired status and clear fields in the same 32-bit word, such as `BIF_BME_STATUS` and `BIF_ATOMIC_ERR_LOG`. Writing clear masks without preserving other bits can alter hardware state.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` use the same bit layout for CP/SDMA engines, so request/done matching depends on preserving identical field names and bit positions across the pair.
- `MAILBOX_CONTROL` and `BIF_VMHV_MAILBOX` encode transmit and receive sides in one register. Directional naming (`TRN` versus `RCV`) is significant for software mailbox handshakes.

## Dependencies

- The matching register offsets and base-index macros live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`.
- Default/reset values for related registers are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct include sites visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime semantics depend on AMDGPU NBIO, SR-IOV/MxGPU, and SMU code that decides when these VF-specific registers are readable, writable, polled, or only meaningful for physical-function management.
- Hardware behavior not encoded in this header includes access permissions, write-one-to-clear behavior, reset values, ordering requirements for HDP flushes and mailbox handshakes, legal doorbell aperture sizes, and MSI-X programming rules.

## Risks And Invariants

- Generated-name fidelity is the main invariant. Renaming or normalizing repeated `VF<n>` definitions can break compile-time users or silently point code at the wrong virtual function.
- Repetition across VF17-VF26 is intentional. Hand deduplication would remove concrete generated symbols that code may reference directly.
- VF-local scope is encoded in the prefix. Mixing `BIF_BX_DEV0_EPF0_VF<n>` and `RCC_DEV0_EPF0_VF<n>` fields, or copying fields between neighboring VFs, can compile while accessing the wrong register block.
- Shift/mask pairs must stay aligned. Single-bit flags such as `BIF_DOORBELL_APER_EN`, multi-bit fields such as `DOORBELL_SELFRING_GPA_APER_SIZE`, and full-width fields such as `CONFIG_MEMSIZE` and mailbox dwords each depend on exact mask width.
- Clear bits are adjacent to status bits in error/status registers. Consumers need the wider runtime convention for whether fields are sticky, write-one-to-clear, or read-only.
- MSI-X address low masks start at bit 2 (`0xFFFFFFFC`), reflecting alignment of MSI-X message addresses. Treating this as a full 32-bit address field would lose the low-bit invariant.
- Boundary incompleteness matters for validators: the first visible two macros complete a VF16 register whose shifts are outside the range, and the final visible macro starts a VF27 field whose mask is outside the range.

## Unresolved Cross-Chunk References

- Lines before 83648 contain the beginning of the VF16 mailbox section, including the missing `BIF_BX_DEV0_EPF0_VF16_MAILBOX_INT_CNTL__VALID_INT_EN__SHIFT` and `ACK_INT_EN__SHIFT` macros and earlier VF16 mailbox message-buffer/control definitions.
- Lines after 86286 contain the rest of `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED`, `RCC_DEV0_EPF0_VF27_RCC_IOV_FUNC_IDENTIFIER`, and the later VF27 BIF, mailbox, HDP, and MSI-X field definitions.
- Earlier and later chunks are needed to determine whether the VF0-VF31 family is fully regular across all VFs or whether any VF-specific exceptions exist outside VF16-VF27.
- The offset/default headers are required to connect these field masks to numeric register addresses and reset/default values.
- Runtime users outside this generated header are needed to resolve sequencing and side-effect questions for HDP flush request/done polling, mailbox valid/ack ownership, SR-IOV error clears, doorbell aperture programming, and MSI-X table updates.


### chunk_94cfd7628cdb_0036 lines 86287-88769

# Chunk Research: chunk_94cfd7628cdb_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 86287-88769

## Scope

This chunk is a generated-style NBIO 2.3 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries are visible in this range.

The exported macro convention is the standard AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the field's low bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these with matching register address macros from `nbio_2_3_offset.h` and common register access helpers.

The range starts in the tail of the VF27 RCC virtual-function block, covers complete VF28 and VF29 register-field blocks, most of VF30, and then enters the `PSWUSCFG0_1` PCIe config-space block. It ends partway through `PSWUSCFG0_1_PCIE_ESM_CAP_5`.

## APIs And Data Defined

The chunk defines compile-time field metadata for several register families:

- Tail of `RCC_DEV0_EPF0_VF27`: `RCC_CONFIG_RESERVED` mask completion and `RCC_IOV_FUNC_IDENTIFIER` fields for function identifier and IOV enable.
- `BIF_BX_DEV0_EPF0_VF27` BIF PF/VF decoder fields: BME status, atomic error logging and clear bits, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, transaction-pending flags, GFX address LUT bypass, VM/HV mailbox buffers/control/interrupts, and compact VMHV mailbox signaling fields.
- `RCC_DEV0_EPF0_VF27` MSI-X table fields: four GFX MSI-X vectors with address low/high, message data, per-vector mask bit, and PBA data.
- Repeated VF28, VF29, and VF30 blocks with the same visible structure: system PF/VF MM index/data registers, RCC error/doorbell/memsize/reserved/IOV fields, BIF BME/atomic/doorbell/HDP/mailbox fields, and four-vector GFX MSI-X metadata.
- `PSWUSCFG0_1` PCIe config-space fields: vendor/device identifiers, command/status, revision/class/header/BIST, bridge bus and base/limit windows, interrupt/bridge controls, capability-list headers, power-management fields, PCIe capability/device/link control and status fields, MSI/SSID/MSI-map fields, vendor-specific and VC enhanced capability fields, device serial number, AER status/mask/severity/capability/header/TLP prefix logging, secondary PCIe link-control and per-lane equalization fields, ACS, multicast, LTR, ARI, L1 PM substate, and ESM capability/header/status/control fields.
- PCIe ESM capability bitmaps: `PSWUSCFG0_1_PCIE_ESM_CAP_1` through the visible part of `CAP_5`, mapping per-speed or per-profile bits named `ESM_5P0G` through `ESM_21P7G` in this chunk.

Many register families are repeated by virtual-function number and vector/lane/capability index. That repetition is part of the public macro API because token-pasting field helpers and generated register tables depend on exact spelling and suffixes.

## Control Flow

There is no runtime control flow in this header chunk. The constants indirectly participate in driver control flow when C code selects a register, builds a value with a mask/shift pair, writes it through MMIO/config accessors, or reads hardware state and decodes fields.

Typical consuming flow:

1. NBIO 2.3 code includes `nbio_2_3_offset.h` for register addresses and `nbio_2_3_sh_mask.h` for field layouts.
2. Driver code uses `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions against these macros.
3. The resulting values configure SR-IOV VF behavior, doorbell aperture routing, HDP flush handshakes, mailbox signaling, MSI/MSI-X delivery, PCIe bridge/capability state, AER reporting, link control/status, and power-management capabilities.

The visible macros do not enforce sequencing. Sequencing requirements, such as polling HDP flush done after setting flush request, acknowledging mailbox valid bits, clearing sticky error logs, or programming MSI-X address/data before unmasking a vector, live in consuming code and hardware documentation outside this chunk.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware-visible state:

- SR-IOV virtual-function configuration state for VF27-VF30, including function identity, IOV enablement, per-VF memory size/reserved configuration, BME status, unsupported atomic request logging, and BIF transaction-pending flags.
- Doorbell and address-routing state through per-VF doorbell aperture enable/base/mode/size fields and GFX address LUT bypass bits.
- Cache/coherency handshake state through HDP register/memory coherency flush controls and GPU HDP flush request/done fields for command processor and SDMA clients.
- VM/HV communication state through mailbox transmit/receive data buffers, valid/ack handshake bits, and interrupt enables.
- Interrupt delivery state through MSI-X vector address/data/mask fields and PBA bits in each visible VF block, plus MSI capability fields in the `PSWUSCFG0_1` PCIe config-space region.
- PCIe configuration and capability state for command/status, link/device controls, AER, VC, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability bitmaps.

Because this is macro data, local memory-safety risk is not present in the file itself. The practical risk is hardware misprogramming if a shift, mask, or macro name is wrong or if a consumer applies a field macro to the wrong VF instance or register address.

## Dependencies

- Direct includes of `nbio/nbio_2_3_sh_mask.h` in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The matching address and base-index constants are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. This chunk supplies only field shifts and masks, not absolute addresses.
- Register operations depend on AMDGPU helper conventions that token-paste register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- PCIe field semantics depend on the PCI/PCIe config-space layout and AMD NBIO-specific generated register database. The `PSWUSCFG0_1` block includes standard-looking PCIe capability fields but should still be treated as ASIC-specific generated data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit mask or shift error can silently program a neighboring hardware field, clear the wrong sticky status bit, or decode link/error/capability state incorrectly.
- Macro spelling is an API. Renaming or reformatting register/field tokens can break token-pasting consumers even when the numeric value is unchanged.
- VF blocks must remain aligned by instance. VF28, VF29, and VF30 have nearly identical layouts; copy/paste or generation drift can compile successfully while targeting the wrong virtual function.
- Handshake fields are easy to misuse in consumers. Mailbox valid/ack, HDP flush request/done, BME-low clear, and atomic error clear bits describe stateful protocols even though this chunk only exposes bit positions.
- Full-width masks such as data buffers, message data, reserved config words, and address high/low payloads are legitimate fields. Consumers should not assume every mask is a small control bit.
- Some visible registers contain reserved or capability-list metadata. Preserving reserved bits and respecting read-only/write-one-to-clear semantics must be handled by callers.
- The chunk starts and ends mid-register-family, so local completeness checks must account for definitions immediately outside this line range.

## Unresolved Cross-Chunk References

- Lines before 86287 contain the beginning of the VF27 RCC PF/VF block, including the heading and shift definition for `RCC_DEV0_EPF0_VF27_RCC_CONFIG_RESERVED`; this chunk starts at its remaining mask entry.
- Lines after 88769 complete `PSWUSCFG0_1_PCIE_ESM_CAP_5`, then continue with later ESM capability registers such as `PSWUSCFG0_1_PCIE_ESM_CAP_6` and beyond.
- The full header's include guard, earlier NBIO register families, later register families, and final `#endif` are outside this chunk.
- Absolute MMIO/config addresses, base-index values, and `cfg...` aliases are in `nbio_2_3_offset.h`, not in this chunk.
- Runtime uses of these exact VF and `PSWUSCFG0_1` fields are not visible in this header slice. The include search identifies likely consumers, but the operational policy for SR-IOV VF setup, MSI-X programming, PCIe link handling, AER handling, and ESM interpretation is implemented outside this chunk.


### chunk_3d6434972345_0037 lines 88770-91207

# Chunk Research: chunk_3d6434972345_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 88770-91207

## Scope and Role

This chunk is a generated AMD NBIO 2.3 register bitfield header segment. It contains only C preprocessor constants for register fields, using the standard `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. There are no functions, structs, or runtime statements in this range.

The range begins at the tail of `PSWUSCFG0_1_PCIE_ESM_CAP_5` masks, covers complete PSWUSCFG0_1 PCIe/CCIX capability and lane-control groups, then crosses into `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` and `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`. It ends inside `BIF_CFG_DEV0_EPF0_1_STATUS`, after only the first three status masks.

## Visible API Surface

- `PSWUSCFG0_1_PCIE_ESM_CAP_5` tail exposes `ESM_21P8G` and `ESM_21P9G` masks; the matching shifts and earlier masks are outside this chunk.
- `PSWUSCFG0_1_PCIE_ESM_CAP_6` and `PSWUSCFG0_1_PCIE_ESM_CAP_7` define Equalization State Machine capability bits for rates from `22P0G` through `28P0G`.
- `PSWUSCFG0_1_PCIE_DLF_ENH_CAP_LIST`, `DATA_LINK_FEATURE_CAP`, and `DATA_LINK_FEATURE_STATUS` define PCIe Data Link Feature capability-list, local support, exchange-enable, remote support, and valid bits.
- `PSWUSCFG0_1_PCIE_PHY_16GT_ENH_CAP_LIST`, `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, and parity mismatch registers describe 16 GT/s PCIe extended capability metadata, equalization status, equalization request, and local/retimer parity status fields.
- `PSWUSCFG0_1_LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT` define per-lane downstream/upstream 16 GT/s transmit preset fields.
- `PSWUSCFG0_1_PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, and lane 0-15 margining control/status groups define PCIe lane-margining receiver number, margin type, usage model, and payload fields.
- `PSWUSCFG0_1_PCIE_CCIX_*` groups define CCIX enhanced capability list headers, CCIX capability fields, ESM required/optional support, ESM status/control, 20 GT/s and 25 GT/s lane equalization presets, and CCIX transport capability/control bits.
- `BIF_BX_PF0_MM_INDEX`, `BIF_BX_PF0_MM_DATA`, and `BIF_BX_PF0_MM_INDEX_HI` define indexed MMIO access fields for the `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` address block.
- `BIF_CFG_DEV0_SWDS1_*` covers a large PCI/PCIe downstream-switch configuration-space surface: vendor/device ID, command/status, class/revision/header/BIST, BARs, bridge bus ranges, I/O and memory windows, IRQ bridge control, PMI, PCIe capability, device/link/slot capability and status, MSI, SSID, vendor-specific capability, VC resources, device serial number, AER, secondary PCIe capability, ACS, DLF, 16 GT/s PHY/equalization, and lane-margining fields.
- `BIF_CFG_DEV0_EPF0_1_VENDOR_ID`, `DEVICE_ID`, and `COMMAND` begin the next endpoint-function configuration-space block. The visible part of `STATUS` includes shift definitions for PCI status bits and masks only through `CAP_LIST`.

## Control Flow

There is no runtime control flow in this chunk. The implied consumer flow is compile-time:

1. Include this `*_sh_mask.h` header together with companion `nbio_2_3_offset.h` address macros.
2. Select a hardware register using the offset macro from the companion header.
3. Compose, update, or decode fields using these shift and mask macros through AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32*`, and `WREG32*`.

The only ordering visible in this chunk is hardware-layout ordering: PCIe enhanced capabilities, then indexed MMIO access, then PCI/PCIe configuration-space register groups.

## State Model

- All state described here is NBIO hardware register state. The header owns no mutable C storage.
- Most groups provide paired `__SHIFT` and `_MASK` constants for the same field. Multi-bit fields use contiguous masks aligned to the shift value; full-register fields use `0xFFFFFFFFL`.
- Repeated lane state is modeled by replicated per-lane groups for lanes 0-15:
  - 16 GT/s equalization preset controls.
  - PCIe lane-margining control and status fields.
  - CCIX ESM 20 GT/s and 25 GT/s equalization presets.
- PCIe capability state is represented in standard capability-list form: capability ID, version, next pointer, capability/control/status registers, and repeated resource/control/status groups.
- Error state in the SWDS1 block includes uncorrectable error status, mask, severity, correctable error status/mask, AER header logs, TLP prefix logs, and lane error status.

## Dependencies and Integration Points

- The actual register addresses are not defined in this chunk. They are provided by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`, while reset/default values live in `nbio_2_3_default.h`.
- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, and SMU 11 power-management files such as `navi10_ppt.c` and `sienna_cichlid_ppt.c`.
- These macros integrate with AMDGPU NBIO, SR-IOV, PCIe configuration, link management, power management, and error-reporting paths through register access helpers.
- Register family names mirror PCIe/PCI concepts: command/status, bridge windows, MSI, power management, PCIe link/device/slot capabilities, AER, ACS, Data Link Feature, 16 GT/s PHY, lane equalization, and lane margining. Consumers must combine the correct register offset family with the matching shift/mask family.
- Similar field sets exist in other ASIC-generation headers such as `nbio_6_1_sh_mask.h`, `nbio_4_3_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, and `nbio_7_7_0_sh_mask.h`; cross-generation code should not assume identical address spaces just because field names match.

## Risks and Invariants

- This is generated hardware ABI data. A wrong mask or shift can silently read, clear, or program the wrong hardware bit, especially in status, interrupt, error, reset, or enable registers.
- The chunk starts mid-register at `PSWUSCFG0_1_PCIE_ESM_CAP_5`; whole-register validation must include the previous chunk for the missing shift definitions and earlier masks.
- The chunk ends mid-register at `BIF_CFG_DEV0_EPF0_1_STATUS`; consumers or documentation that treat this chunk as complete would miss most EPF0 status masks.
- Repeated lane groups are copy-sensitive. Lane number, data rate suffix (`16GT`, `20GT`, `25GT`), and direction prefix (`DSP`, `USP`, downstream, upstream) must stay aligned.
- Several field names intentionally contain repeated words after macro expansion, such as `*_MASK__...` fields producing `*_MASK_MASK`. Tooling must preserve these names.
- Error/status registers may include write-one-to-clear or sticky hardware semantics in consumers, though this header does not encode access type. Read-modify-write code must consult hardware/register documentation outside this chunk.
- Constants use an `L` suffix. Consumers should treat register values as unsigned 32-bit quantities to avoid signed-extension or comparison issues around high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- `PSWUSCFG0_1_PCIE_ESM_CAP_5` is incomplete in this chunk; its register comment, shift definitions, and earlier masks are before line 88770.
- The full `PSWUSCFG0_1` capability sequence begins before this chunk, so a complete account of ESM capability numbering requires earlier chunks.
- `BIF_CFG_DEV0_EPF0_1_STATUS` continues after line 91207 with the remaining masks and then additional EPF0 configuration registers.
- The companion offset/default definitions for every visible register are outside this file range.
- Runtime use sites that decide when to read/write these fields are outside this chunk; this report can identify likely integration points but not prove every active consumer for every macro.


### chunk_ba81ad2cad73_0038 lines 91208-93650

# Chunk Research: chunk_ba81ad2cad73_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 91208-93650

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_1_*`, then starts the next address block, `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, at line 93634.

The range is data-only preprocessor content. It contains no functions, structs, enums, inline helpers, conditionals, loops, or executable statements. It starts in the middle of `BIF_CFG_DEV0_EPF0_1_STATUS`, after the earlier status shift definitions and first status masks, and it ends in the middle of `BIF_CFG_DEV0_EPF1_1_COMMAND`, after the `SERR_EN` shift and before the remaining command shifts and masks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants give bit positions within a register field, usually as small hexadecimal integers such as `0x0`, `0x10`, or `0x1f`.
- `_MASK` constants give the already-positioned bit mask for the same field, usually with an `L` suffix such as `0x000000FFL`, `0xFFFF0000L`, or `0xFFFFFFFFL`.
- Most visible definitions are for `BIF_CFG_DEV0_EPF0_1_*`, representing endpoint/function 0 PCI config and PCIe extended capability fields. The final visible block switches to `BIF_CFG_DEV0_EPF1_1_*`, representing endpoint/function 1.
- Simple whole-register fields appear as shift `0x0` plus mask `0xFFFFFFFFL`, for example BARs, header logs, TLP prefix logs, scheduler dwords, and several opaque GPUIOV dword registers.
- Some generated field names naturally produce doubled suffixes such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; here the first `MASK` is part of the hardware register or field name, while the final `_MASK` is the generated macro kind.

Major visible register families include:

- Standard PCI config header and capability registers: revision/class/prog-interface, cache line, latency, header/BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, max latency, vendor capability, PMI capability/status, PCIe capability, device/link capability/control/status, MSI, and MSI-X.
- PCIe virtual-channel and device serial number capabilities: VC enhanced capability headers, port VC capability/control/status, VC0/VC1 resource capability/control/status, and serial-number dwords.
- Advanced Error Reporting: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- BAR-related extended capabilities: physical BAR enhanced capability registers, power budget, Dynamic Power Allocation, secondary PCIe capability, lane equalization for lanes 0-15, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, Data Link Feature, 16 GT/s PHY, margining, and VF resizable BAR capability/control fields.
- GPU I/O virtualization vendor-specific capability: GPUIOV enhanced capability/header, SR-IOV shadow, interrupt enable/status for GFX/UVD/UVD1/VCE and HVVM mailbox events, reset control, HVVM mailbox dwords, context/FB accounting, scheduler offsets, region and P2P-over-XGMI enable fields, VF0-VF30 framebuffer size/offset pairs, and UVD/VCE/GFX/UVD1 scheduler dwords.
- The next address block begins with EPF1 vendor ID, device ID, and the first part of command-register shifts.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is compile-time macro expansion by C code that includes this generated header.

Typical consuming code includes `nbio_2_3_offset.h` for register addresses and this file for field masks/shifts. Register-access helpers then combine an offset macro with a mask and shift macro to read, update, or test a specific hardware field. This chunk therefore affects runtime behavior indirectly: wrong constants can make otherwise valid MMIO access code read or write the wrong bits in PCIe, SR-IOV, interrupt, error-reporting, or GPUIOV configuration registers.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe bit layout for hardware state owned by NBIO/PCIe configuration space.
- Consumer-visible state includes PCI command/status bits, power-management capability state, PCIe device/link settings, MSI/MSI-X setup, AER status and masks, virtual-channel allocation, ATS/PASID/PRI state, SR-IOV VF counts and BARs, DLF/16GT/margining state, and GPUIOV mailbox, interrupt, framebuffer-allocation, and scheduler fields.
- The shift/mask pairs are part of a generated ABI between the register database and driver code. Consumers may use token-pasting or macro naming conventions rather than direct handwritten references.
- Some registers are status-like and may be write-one-to-clear or hardware-updated in runtime code, but this chunk only exposes bit positions; access semantics must be verified in consumers or hardware documentation.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk gives fields, not register addresses.
- The paired default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; reset/default values are outside this chunk.
- Direct users of `nbio_2_3_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Display resource code such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` includes the NBIO 2.3 offset header; field-level use from this specific chunk depends on whether those paths also include or indirectly reach the mask header.
- Runtime register access depends on AMDGPU MMIO/config helpers and common bitfield helpers that apply `FIELD_MASK`, shift, and mask constants.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently enable, disable, clear, or misinterpret the wrong PCIe or virtualization field.
- Shift and mask macros must stay paired by exact generated name. Renaming a field can break token-pasting consumers even when the numeric value is unchanged.
- The chunk begins and ends mid-register. Local validators must not treat the missing `BIF_CFG_DEV0_EPF0_1_STATUS` context or missing `BIF_CFG_DEV0_EPF1_1_COMMAND` masks as corruption.
- Duplicated shapes are intentional. Many capability-list headers share `CAP_ID`, `CAP_VER`, and `NEXT_PTR`; VF framebuffer registers repeat the same size/offset layout for VF0 through VF30; scheduler dword registers are full-width opaque dwords.
- Generated names with `MASK_MASK` are expected for hardware fields whose names already include `MASK`. Simplifying them would break consumers.
- Full-width masks such as `0xFFFFFFFFL` rely on compiler treatment of the `L` suffix and surrounding register helper types. Consumers should avoid narrowing these values in signed contexts.
- GPUIOV mailbox and interrupt bitmaps encode per-engine and per-VF state. Off-by-one edits in repeated VF fields or shifts can compile cleanly while routing acknowledgements/status to the wrong VF.

## Unresolved Cross-Chunk References

- Lines before 91208 contain the start of `BIF_CFG_DEV0_EPF0_1_STATUS`, including the register comment and earlier status shift/mask definitions.
- Lines after 93650 contain the rest of `BIF_CFG_DEV0_EPF1_1_COMMAND`, including `FAST_B2B_EN`, `INT_DIS`, and the command-register masks.
- The offset values for every visible register are in `nbio_2_3_offset.h`, outside this chunk.
- Reset/default values for these fields are in `nbio_2_3_default.h`, outside this chunk.
- Runtime behavior and access semantics are implemented in NBIO, MXGPU, SMU, PCIe, and virtualization consumers outside this generated header.
- The upstream register generator or hardware database that explains field ordering, reserved holes, and capability layout is not visible in this chunk.


### chunk_e6d583d79cbc_0039 lines 93651-96087

# Chunk Research: chunk_e6d583d79cbc_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 93651-96087

## Scope

This chunk is a middle slice of the generated NBIO 2.3 shift/mask header. It contains only C preprocessor `#define` constants for bit shifts and masks under the `BIF_CFG_DEV0_EPF1_1_*` PCI configuration-space register family. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `BIF_CFG_DEV0_EPF1_1_COMMAND` register definition, after earlier command-field shift macros have already appeared. It then covers the EPF1 function's conventional PCI header fields, PCI/PCIe capability structures, many PCIe extended capabilities, SR-IOV fields, and a GPU IOV vendor-specific capability area. The chunk ends inside `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`: the visible final line defines only the `DW3` shift, while the matching mask is on the next line outside the requested range.

## APIs And Data Defined

- The exported API surface is generated macro data. Each field usually has a pair of macros named `BIF_CFG_DEV0_EPF1_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF1_1_<REGISTER>__<FIELD>_MASK`.
- This chunk contains 2,096 visible `#define` lines. The values are integer bit positions such as `0x0`, `0x10`, or `0x1f`, and mask literals such as `0x000000FFL`, `0xFFFF0000L`, and `0xFFFFFFFFL`.
- Early fields describe standard PCI configuration header semantics: command/status bits, revision/class/prog-if bytes, cache-line and latency bytes, header/BIST fields, six base address registers, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- PCI capability macros cover vendor capabilities, PMI power-management capability/status-control, PCIe capability, device/link capabilities and controls, MSI/MSI-X message control/address/data/mask/pending fields, and standard PCIe link/device status fields.
- Extended capability macros cover vendor-specific capability headers, virtual channel resources, device serial number, advanced error reporting status/mask/severity/header-log/TLP-prefix fields, resizable BAR controls, power budgeting, dynamic power allocation, secondary PCIe link control, lane error status, equalization controls for lanes 0-15, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/equalization/parity status, PCIe margining for lanes 0-15, and VF resizable BAR controls.
- The GPU IOV vendor-specific area defines fields for GPUIOV capability headers, SR-IOV shadow state, interrupt enable/status for GFX/UVD/UVD1/VCE/HVVM events, reset control, HVVM mailbox dwords for VF/PF transmit-ack and receive-valid bits, context and frame-buffer accounting, scheduler offsets, LFB region limits, P2P over XGMI enable bits, VF0-VF30 frame-buffer size/offset entries, and the beginning of UVDSCH/VCESCH/GFXSCH/UVD1SCH scheduler dword fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence control flow only when included by C sources that perform register reads, writes, or read-modify-write updates.

The typical consuming flow is:

1. A source file includes `nbio_2_3_offset.h`, `nbio_2_3_default.h`, and `nbio_2_3_sh_mask.h`.
2. Code selects a register address from the matching offset header, commonly via `mm...`, `cfg...`, `smn...`, `SOC15_REG_OFFSET(...)`, `RREG32*`, or `WREG32*` helpers.
3. Field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD15` paste a register and field name into the `__SHIFT` and `_MASK` macros defined here.
4. The resulting bit operations produce a register value for hardware read-modify-write, capability parsing, interrupt setup, power management setup, PCIe link/device configuration, SR-IOV setup, or virtualization mailbox handling.

Because this is generated macro data, an incorrect bit position or mask can redirect only part of a write while leaving the register address correct, which is harder to detect than a compile-time missing macro.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Its constants describe packed hardware state in NBIO/PCI configuration registers.
- Consumer state affected by these definitions includes PCI command/status flags, power-management state, PCIe device/link capability and status interpretation, MSI/MSI-X configuration, AER reporting, lane equalization and margining state, ATS/PASID/page-request capability state, SR-IOV VF counts and BAR layout, VF resize BAR controls, GPUIOV interrupt state, HVVM mailbox handshakes, VF frame-buffer allocation, scheduler table offsets, and P2P over XGMI enablement.
- Several fields are full-register payloads with `0xFFFFFFFFL` masks, such as message addresses, AER header logs, TLP prefix logs, serial-number dwords, multicast address/receive/block fields, VF BAR address fields, and scheduler dwords.
- Repeated per-lane and per-VF definitions encode a positional contract. For example, lane 0-15 equalization/margining fields reuse a common bit layout, while VF0-VF30 frame-buffer entries all use low 16 bits for size and high 16 bits for offset.

## Dependencies

- The companion address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; matching defaults are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Field access depends on AMDGPU/SOC15 helper macros that concatenate register and field tokens with `__SHIFT` and `_MASK` suffixes. Exact spelling of every macro is therefore part of the compile-time API.
- The chunk is inside the file-level include guard `_nbio_2_3_SH_MASK_HEADER`, which opens near the top of the file and closes far outside this requested range.
- Hardware semantics come from the generated ASIC register database, not from local comments; this chunk exposes field names and bit layouts but not access permissions, side effects, or reset behavior beyond what can be inferred from names and companion default macros.

## Risks And Invariants

- Bit exactness is the main invariant. A one-bit error in a `__SHIFT` or `_MASK` macro can corrupt adjacent PCIe capability fields or make a status bit appear permanently clear/set to callers.
- Shift/mask pairs must remain aligned. Automated validation must account for range boundaries because this chunk begins after the start of `COMMAND` and ends before the `UVD1SCH_DW3` mask.
- Token-pasting consumers require stable register and field names. Renaming, reordering suffixes, or changing `BIF_CFG_DEV0_EPF1_1` to a neighboring function prefix can break compilation or silently target the wrong generated field family.
- Repeated lane, BAR, VF, and scheduler blocks are easy to corrupt by copy/paste. The numeric masks often repeat intentionally, but the embedded lane/VF/register names must still advance correctly.
- Some fields represent write-sensitive control or status paths, including FLR initiation, link disable/retrain, AER status, MSI/MSI-X masks, SR-IOV enable/VF count, reset control, interrupt status, and mailbox acknowledge/valid bits. Consumers need the access rules from surrounding driver logic or hardware documentation before modifying them.
- Several capability-list fields use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` layouts. Bad masks could break PCIe capability traversal even if ordinary register access still compiles.
- GPUIOV mailbox dword fields pack two bits per VF and include PF bits at the top of dword 2. Off-by-one VF numbering would create host/guest synchronization failures that may only reproduce under SR-IOV virtualization.

## Unresolved Cross-Chunk References

- Lines before 93651 contain the `BIF_CFG_DEV0_EPF1_1_COMMAND` comment anchor and the first command-field shifts for `IO_ACCESS_EN` through `SERR_EN`.
- Line 96088 contains the missing `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3__DW3_MASK`, and following lines contain the rest of the UVD1 scheduler dwords and any later register families.
- Absolute register addresses are outside this chunk and must be resolved through `nbio_2_3_offset.h`; reset/default values require `nbio_2_3_default.h`.
- The C code that actually programs these fields is outside this header, especially NBIO setup, SMU power management, PCIe link management, and `mxgpu_nv` SR-IOV mailbox paths.
- Access permissions, write-one-to-clear status behavior, ordering requirements, and virtualization ownership rules are not represented in the shift/mask macros and must be resolved from hardware docs or consuming driver code.


### chunk_b5f4f645fd2f_0040 lines 96088-98566

# Chunk Research: chunk_b5f4f645fd2f_0040

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 96088-98566

## Scope

This chunk is a generated-style AMD NBIO 2.3 register shift/mask header segment. It contains only C preprocessor constants for bit shifts and bit masks; it defines no functions, structs, enums, storage, or executable logic.

The range begins mid-register with the mask for `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`, completes the visible EPF1 UVD schedule doublewords `DW4` through `DW8`, then covers a full `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block. It then starts `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and proceeds through `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`, ending before that table register's upper-entry mask.

Major visible areas:

- EPF1 GPU IOV vendor-specific UVD scheduler payload doubleword masks.
- Complete EPF2 PCI/PCIe configuration-space field masks, from vendor/device ID through TPH steering tag table entries `0` through `63`.
- EPF3 PCI/PCIe configuration-space field masks matching the same layout through TPH steering tag table entry `27`, but ending mid-register.

## APIs And Macro Surface

The public surface is macro-only. Each register field is exposed through the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching NBIO 2.3 register offsets or addresses, likely from sibling generated headers such as `nbio_2_3_offset.h`, and with AMDGPU bitfield helpers or direct shift/mask operations.

Visible macro families include:

- `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW[3-8]`: full 32-bit vendor-specific payload words for a GPU IOV UVD scheduler capability/header area.
- `BIF_CFG_DEV0_EPF[2-3]_1_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class-code, revision, cache-line, latency, header, BIST, BAR, ROM, subsystem ID, capability pointer, and interrupt-line/pin fields: conventional PCI configuration header fields.
- `BIF_CFG_DEV0_EPF[2-3]_1_PMI_*`: PCI power management capability list, PM capability bits, current power state, PME enable/status, data select/scale, bus power enable, and PMI data fields.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_*`: PCIe capability list, device/link capability, control, and status fields, including payload size, read request size, FLR, link speed/width, ASPM/power management, link retrain, link bandwidth notifications, link status, completion timeout, LTR, OBFF, 10-bit tag, emergency power reduction, and equalization status.
- `BIF_CFG_DEV0_EPF[2-3]_1_MSI*` and `MSIX*`: MSI/MSI-X capability, enable, table size, table/PBA BAR indicator and offsets, MSI message address/data, per-vector masks, and pending bits.
- `BIF_CFG_DEV0_EPF[2-3]_1_SATA_*`: SATA capability and index/data-pair fields, including BAR location/offset and IDP index/data.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_VENDOR_SPECIFIC*`: vendor-specific enhanced capability list/header and scratch words.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_ADV_ERR_*`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, and `PCIE_TLP_PREFIX_LOG*`: PCIe Advanced Error Reporting capability, uncorrectable/correctable error status, masks, severity controls, first error pointer, ECRC controls, and header/TLP-prefix logging.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_BAR*`: Resizable BAR-style enhanced capability fields, including supported BAR sizes, selected BAR index, total BAR count, and active BAR size.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_PWR_BUDGET_*` and `PCIE_DPA_*`: power budget data selection/reporting plus dynamic power allocation capability, status, control, latency indicators, and substate power-allocation bytes.
- `BIF_CFG_DEV0_EPF[2-3]_1_PCIE_ACS_*`, `PASID_*`, `ARI_*`, and `TPH_*`: Access Control Services, PASID, Alternative Routing-ID Interpretation, and TPH requester capability/control fields, including TPH steering tag table entries.

## Control Flow

There is no runtime control flow in this chunk. The implied control flow belongs to external code that reads or writes PCI configuration-space registers using these constants.

Implied programming flows include:

- PCI enumeration and enablement: external code can decode vendor/device identity, class codes, BARs, command bits such as memory space and bus mastering, interrupt wiring, and capability-list pointers.
- PCIe link and device setup: device/link capability registers describe supported payload size, link speed/width, latency, ASPM, FLR, LTR, OBFF, 10-bit tags, DRS, equalization, and related features; control registers expose knobs for enabling or requesting some of those features.
- Power management: PMI, power budget, and DPA fields allow consumers to inspect or program power states, PME behavior, power budgeting records, dynamic power substates, latency indicators, and substate allocation values.
- Interrupt setup: MSI and MSI-X fields support discovery and programming of MSI/MSI-X enablement, message address/data, table/PBA locations, masks, and pending state.
- Error handling: AER status/mask/severity fields allow consumers to classify uncorrectable and correctable PCIe errors, enable or mask reporting, inspect first-error/ECRC capability/control state, and read captured packet header or TLP-prefix logs.
- Virtualization/isolation features: ACS, PASID, ARI, TPH, and vendor-specific GPU IOV fields imply external flows for function routing, address space identifiers, peer-to-peer isolation, traffic hints, and AMD-specific virtualization scheduling data.

## State Represented

The chunk models bit-level state for PCIe endpoint functions under NBIF device 0:

- EPF identity and configuration header state: IDs, command/status bits, revision/class information, header type, BIST, BARs, ROM base, subsystem IDs, capability pointers, and interrupt-line metadata.
- Capability-list state: standard and extended capability IDs, versions, and next-pointer fields for PMI, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budget, DPA, ACS, PASID, ARI, and TPH capabilities.
- Link/device operational state: payload and request sizes, relaxed ordering, no-snoop, extended tags, FLR request, link disable/retrain, common clock, link bandwidth notification, current speed/width, link training, data-link active, and Gen3-style equalization flags.
- Error-reporting state: AER uncorrectable/correctable status bits, matching masks, uncorrectable severity bits, ECRC generate/check controls, multi-header recording, first error pointer, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X enable/control bits, message payloads, vector masks, pending bits, MSI-X table/PBA offsets, and function mask state.
- Power and performance state: PM power state and PME fields, power budget data entries, DPA substate capabilities/control/status, per-substate power allocation, PASID enablement, ARI controls, ACS isolation controls, and TPH requester controls plus steering tag table contents.
- Vendor-specific state: AMD-specific EPF1 UVD scheduler doublewords and EPF2/EPF3 vendor scratch/header fields whose detailed semantics are not described by the macro names alone.

## Dependencies

This header segment depends on the broader generated AMD register-header set:

- Matching NBIO 2.3 offset/address definitions are required to map these shift/mask constants to real MMIO or configuration-space addresses.
- AMDGPU register-access helpers or PCI config access paths must supply the actual read/modify/write mechanics and correct access widths.
- Field semantics are derived from PCI/PCIe specifications and AMD NBIO generator inputs; this file only encodes bit positions.
- Adjacent chunks are required to complete the EPF1 register that starts before this range and the EPF3 TPH table register that continues after this range.

No local include, function, type, or global-data dependency is introduced by this chunk itself.

## Risks

- The chunk starts at line 96088 with only the mask for `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`; its comment and shift define are in the previous chunk. Treating this range in isolation makes that register look incomplete.
- The chunk ends at line 98566 with `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27__TPH_ST_LOWER_ENTRY_MASK`; the corresponding upper-entry mask is on the next line outside the requested range. The EPF3 TPH table set also continues past table `27`.
- EPF2 and EPF3 blocks are mechanically duplicated. A generator or copy/paste mismatch between function numbers would compile cleanly but could misdescribe one endpoint function's PCIe configuration layout.
- Several macro names contain fields ending in `MASK`, so generated mask macros include doubled suffixes such as `...__DLP_ERR_MASK_MASK`. Consumers must use the full generated name rather than assuming a normalized semantic name.
- The header cannot indicate read-only, write-one-to-clear, self-clearing, side-effect, or reserved-bit write behavior. Names like `*_STATUS`, `*_PENDING`, `*_INITIATE_FLR`, and AER status fields require confirmation from the PCIe/AMD register semantics before writes.
- Many fields represent multi-bit enumerations or encoded values, including link speeds, link widths, ASPM states, payload/request sizes, PME support, DPA substates, TPH modes, PASID width, ARI next function number, and BAR sizes. This chunk provides placement, not legal values or policy.
- Full-width `0xFFFFFFFFL` masks are used for BARs, logs, scratch, MSI mask/pending, TLP prefix logs, and vendor-specific payloads. External code must avoid blind writes to fields whose hardware behavior may include reserved or side-effect bits.
- The `L` suffix and mixed 8/16/32-bit mask shapes require consumers to use types and access widths that match the target register; sign or truncation mistakes are possible if these are passed through narrower intermediates.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `BIF_CFG_DEV0_EPF1_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3` and to identify the preceding EPF1 vendor-specific GPUIOV UVD scheduler header context.
- Previous chunk: needed to determine the full EPF1 function layout before the UVD scheduler doublewords visible here.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27` with its upper-entry mask and to continue EPF3 TPH table entries after `27`.
- Next chunk: needed to verify whether EPF3 continues to table `63` and then to subsequent EPF3/EPF4 blocks using the same generated pattern.
- External consumers: needed to determine which fields are actually used by AMDGPU NBIO, SR-IOV/GPU IOV, PCIe power-management, MSI/MSI-X, AER, ACS/PASID/ARI, and TPH setup paths, and which are purely generated but unused.


### chunk_1918dd239f56_0041 lines 98567-101016

# Chunk Research: chunk_1918dd239f56_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 98567-101016

## Scope

This chunk is a generated NBIO 2.3 shift/mask header slice. It contains C preprocessor constants for bitfield positions and masks in PCIe/NBIO configuration registers. There are no functions, structs, enums, inline helpers, or executable statements in the requested range.

The range starts at the final mask line for `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`, continues through complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_28` through `_63` definitions, then enters the `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` address block. Within that block family it covers complete PCI configuration field definitions for `BIF_CFG_DEV0_EPF0_VF0_1`, `VF1_1`, and `VF2_1`, and the beginning of `VF3_1` through the first two visible `DEVICE_CNTL` mask lines. The chunk ends in the middle of the `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL` field list.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,135 visible `#define` directives: 1,072 shift constants and 1,063 mask constants. The mismatch is expected because the requested range starts and ends in the middle of generated register field groups.
- TPH steering table fields use the repeated shape `TPH_ST_LOWER_ENTRY` at shift `0x0` with mask `0x00FFL` and `TPH_ST_UPPER_ENTRY` at shift `0x8` with mask `0xFF00L`.
- Each complete virtual-function block (`VF0`, `VF1`, `VF2`) exposes 79 register comments worth of field definitions. The visible partial `VF3` block exposes the first 30 register groups and is incomplete at the end boundary.
- The virtual-function blocks describe PCI conventional header fields: vendor/device ID, command, status, revision/class code fields, cache line, latency, header, BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, and min/max latency.
- PCI Express capability definitions cover `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability definitions cover MSI and MSI-X: message control, addresses/data, mask and pending bits, MSI-X table and PBA BIR/offset fields.
- Vendor-specific and AER definitions cover enhanced capability list headers, vendor-specific header/data registers, uncorrectable error status/mask/severity fields, correctable error status/mask fields, advanced error capability/control, header logs, and TLP prefix logs.
- ATS and ARI definitions cover enhanced capability headers, ATS invalidate queue and enable fields, and ARI function-group capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in control flow only when included by C files that read, write, or update NBIO/PCIe registers.

The typical consumer pattern is:

1. Include `nbio_2_3_offset.h` to get a register address such as `cfgBIF_CFG_DEV0_EPF0_VF0_1_DEVICE_CNTL`.
2. Include this `nbio_2_3_sh_mask.h` header to get field masks and shifts such as `BIF_CFG_DEV0_EPF0_VF0_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK` and `...__SHIFT`.
3. Read a register value, extract a field with `(value & FIELD_MASK) >> FIELD__SHIFT`, or prepare an update by clearing `FIELD_MASK` and ORing a shifted value.
4. Execute the actual MMIO/config-space access through NBIO, SMN, PCIe, or AMDGPU register helpers outside this header.

Incorrect field metadata can therefore alter driver control decisions indirectly, for example by reporting the wrong PCIe link width/speed, enabling or disabling the wrong PCIe control bit, masking the wrong AER error, or programming an ATS/ARI control field incorrectly.

## State And Data Effects

- This chunk has no mutable state and performs no reads or writes by itself.
- Its constants describe bit layout for hardware state in NBIO PCIe configuration-space registers.
- Hardware state reachable through consumers includes TPH steering entries, PCI command/status bits, BAR and ROM decode fields, MSI/MSI-X interrupt configuration, PCIe device/link capability and control state, AER status/mask/severity logging, ATS translation/cache controls, and ARI function-group controls.
- The `VF0`, `VF1`, and `VF2` groups are structurally repeated. In the matching offset header their vendor-ID addresses are spaced by `0x1000` (`0xfffe10300000`, `0xfffe10301000`, `0xfffe10302000`), with the partial `VF3` group beginning at `0xfffe10303000`.
- Many status and error fields correspond to PCI/PCIe-defined semantics, but this chunk does not encode access rules such as read-only, write-one-to-clear, reset values, or side effects. Those rules must be inferred from hardware documentation, default headers, or consuming code.

## Dependencies

- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; it provides the register addresses that pair with these field masks and shifts.
- The matching reset/default dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; it provides generated default values for many of the same register names.
- Direct includes of this header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- Runtime register access depends on AMDGPU/NBIO helper macros and functions outside this chunk, such as generated register address macros, `RREG32`/`WREG32`-style MMIO helpers, SMN accessors, and PCIe configuration access paths.
- Field names mirror standard PCI/PCIe capability structures, so semantic interpretation also depends on the PCI Express specification and AMD NBIO register database, neither of which is present in this source slice.

## Risks And Invariants

- The central invariant is exact bitfield fidelity. A wrong mask or shift compiles cleanly but makes every consumer read or write the wrong bits.
- The requested range begins mid-register at line 98567. The surrounding lines 98563-98566 contain the comment and first three definitions for `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27`; this chunk only contains that register's `TPH_ST_UPPER_ENTRY_MASK`.
- The requested range ends mid-register at line 101016. The remaining `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL` masks, beginning with `FATAL_ERR_EN_MASK`, are outside this chunk.
- Generated naming is part of the API. Token-pasting or direct macro consumers require exact register prefixes (`BIF_CFG_DEV0_EPF0_VF<n>_1`) and exact field suffixes (`__SHIFT`, `_MASK`).
- Repeated VF blocks must remain structurally aligned. Copying a field from one VF instance to another with the wrong instance prefix can compile while targeting the wrong virtual function.
- Mask widths must match the target register width. This chunk mixes 8-bit, 16-bit, and 32-bit fields, including full-width `0xFFFFFFFFL` masks for BARs, log registers, and address/data fields.
- Some reserved fields are intentionally represented, such as `DEVICE_STATUS2__RESERVED`. Validators should not treat all reserved names as dead or removable.
- Manual edits are high risk because this is a generated ASIC contract. Regeneration from the authoritative register database is safer than local hand changes unless a hardware erratum explicitly requires a patch.

## Unresolved Cross-Chunk References

- Lines before 98567 are needed to complete `BIF_CFG_DEV0_EPF3_1_PCIE_TPH_ST_TABLE_27` and to see the earlier `EPF3_1` TPH tables `0` through `26`.
- Lines after 101016 are needed to complete `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, the rest of the `VF3` PCIe capability block, and any following VF/register groups.
- Address constants for every visible register are outside this file slice in `nbio_2_3_offset.h`; this chunk only supplies field layout.
- Reset/default values are outside this file slice in `nbio_2_3_default.h`; access permissions and side effects are not encoded here.
- The actual runtime paths that consume these fields are outside the chunk in NBIO, MxGPU/SR-IOV, and SMU power-management code. This report cannot prove which of the visible VF/TPH/AER/ATS/ARI fields are exercised on a given ASIC path.


### chunk_ab5bbf434aa9_0042 lines 101017-103437

# Chunk Research: chunk_ab5bbf434aa9_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 101017-103437

## Scope

This chunk is a generated AMD NBIO 2.3 register shift/mask header slice. It contains C preprocessor constants and register grouping comments only; there are no functions, structs, enums, branches, loops, include directives, or local preprocessor conditionals in the requested range.

The visible API is the set of `BIF_CFG_DEV0_EPF0_VF*_1_*__SHIFT` and `BIF_CFG_DEV0_EPF0_VF*_1_*_MASK` macros for PCI configuration-space fields exposed through NBIO/BIF virtual-function config blocks. The range contains 2,144 visible `#define` lines, with 1,067 shift macros and 1,077 mask macros, plus 268 register comments and 3 visible address-block comments.

The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, containing only the tail mask definitions for that register. It then covers the rest of VF3's PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field definitions. It fully covers the generated blocks for VF4 and VF5. It covers VF6 from `VENDOR_ID` through `PCIE_UNCORR_ERR_STATUS`, then ends on the comment for `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK` before that register's field macros.

## APIs And Data Defined

Each macro is a compile-time bitfield definition:

- `REGISTER__FIELD__SHIFT` gives the low-bit position of `FIELD` inside `REGISTER`.
- `REGISTER__FIELD_MASK` gives the already-positioned bit mask for that field.

The visible virtual-function prefixes are:

- `BIF_CFG_DEV0_EPF0_VF3_1`: tail of `DEVICE_CNTL`, then `DEVICE_STATUS` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF4_1`: complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF5_1`: complete block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `BIF_CFG_DEV0_EPF0_VF6_1`: block from `VENDOR_ID` through `PCIE_UNCORR_ERR_STATUS`, with only the next register comment visible at the end.

Major register families represented in the chunk include:

- Standard PCI config header fields: vendor/device IDs, command/status, revision/class/prog-interface, cache line, latency, header type, BIST, BARs, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list, PCIe capability register, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X capability fields: MSI capability list, message control, address/data, mask/pending registers, 64-bit variants, MSI-X capability list, message control, table, and PBA fields.
- Vendor-specific capability fields: enhanced capability list, vendor-specific header, and scratch registers.
- Advanced Error Reporting fields: AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, advanced error capability/control, header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability list, capability, and control registers for address translation services and alternative routing-ID interpretation.

Most VF4 and VF5 register layouts repeat the same field names and bit positions as the corresponding VF3 and VF6 portions. This repetition is part of the public macro namespace; consumers refer to the exact VF number in the token name.

## Control Flow

There is no runtime control flow in this chunk. Runtime behavior arises only when other AMDGPU code includes this header and uses these macros through register access helpers.

The typical external flow is:

1. Driver code includes `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. Register helper macros or hand-written bit operations select a `BIF_CFG_DEV0_EPF0_VF*_1_*` register field.
3. The helper applies the visible mask and shift when composing or decoding an NBIO/BIF PCI config register value.
4. Hardware-visible state changes in the selected virtual-function PCI/PCIe configuration register.

Because the constants are preprocessor symbols, wrong masks or shifts usually compile successfully and fail as incorrect hardware programming or incorrect status decoding.

## State And Data Effects

The chunk itself stores no mutable software state and performs no reads or writes. It describes mutable hardware register state for NBIO/BIF PCI config views of SR-IOV-style virtual functions.

The represented hardware state includes:

- PCI command/status controls such as I/O, memory, bus master, parity/error response, interrupt disable, and status/error reporting bits.
- PCIe device and link controls such as max payload size, max read request size, relaxed ordering, no-snoop, FLR initiation, ASPM/power management, retrain/link disable, common clock, link bandwidth interrupts, target link speed, compliance, and deemphasis fields.
- PCIe device/link status such as correctable/non-fatal/fatal errors, transactions pending, current link speed, negotiated width, link training, data-link active, and bandwidth-management status.
- MSI/MSI-X programming state: enable bits, multiple-message capability/enablement, 64-bit support, per-vector masking capability, message address/data, mask/pending bits, table size, function mask, table BIR/offset, and PBA BIR/offset.
- AER state: uncorrectable/correctable error status, mask, severity, ECRC capability/enables, first error pointer, multiple header recording, header/TLP-prefix logs, and capability-list next pointers.
- ATS and ARI capability/control state: invalidate queue depth, page-aligned/global invalidate support, ATC enable, STU, ARI function group support, next function number, and function group controls.

Names containing `STATUS`, `CAP`, `SUPPORTED`, `DEFAULT`, `PENDING`, or log fields are likely readback/capability/status surfaces by convention. Names containing `CNTL`, `EN`, `MASK`, `REQUEST`, `INITIATE`, `DIS`, or `CLR` are likely writable controls or masks. This header does not encode read/write permissions, reset values, write-one-to-clear behavior, required delays, or sequencing constraints.

## Dependencies

- The file-level include guard is `_nbio_2_3_SH_MASK_HEADER`, outside this chunk.
- Direct include users found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The masks and shifts depend on matching generated register address/default headers for the same ASIC namespace, notably `nbio_2_3_offset.h` and `nbio_2_3_default.h`.
- Register access depends on AMDGPU/SOC15/NBIO helpers outside this chunk, such as MMIO/SMN read-modify-write helpers and token-pasting field helpers.
- Similar VF config-field names appear in other generated NBIO headers. Consumers must use the NBIO 2.3 offset/default/sh-mask set consistently rather than mixing generations.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask drift can silently read or write the wrong PCI config bit.
- The chunk is generated and highly repetitive. Manual edits to one VF block may accidentally diverge VF3/VF4/VF5/VF6 layouts that are expected to stay structurally identical.
- Many fields are PCIe capability or AER fields with architectural side effects. Confusing status, mask, severity, and control registers can hide errors, misclassify errors, or leave error reporting stuck.
- `DEVICE_CNTL` fields include `INITIATE_FLR`; writing this bit has reset implications and cannot be treated as an ordinary sticky software flag.
- Link control fields such as retrain, disable, target speed, compliance, ASPM, and autonomous width/speed controls likely require hardware sequencing not represented by these constants.
- MSI/MSI-X address, data, mask, pending, table, and PBA fields are security- and interrupt-routing-sensitive. Wrong field packing can misroute interrupts or expose stale pending state.
- Capability-list `NEXT_PTR` fields and enhanced-capability `NEXT_PTR` fields are part of PCI config-space traversal. Incorrect masks can corrupt capability walking in consumers or diagnostics.
- The exact generated token spelling is part of the API. Odd-looking names such as `DRS_SUPPORTEDRESERVED`, doubled `*_MASK_MASK` fields, and VF-specific prefixes should not be normalized casually.
- Boundary-local completeness checks will report false positives because the line range starts and ends inside register definitions.

## Unresolved Cross-Chunk References

- Lines before 101017 contain the comment and all shift macros for `BIF_CFG_DEV0_EPF0_VF3_1_DEVICE_CNTL`, plus the first two mask macros. This chunk starts at `FATAL_ERR_EN_MASK`, so the complete VF3 device-control definition requires the previous chunk.
- The earlier VF3 standard PCI header and `DEVICE_CAP` definitions are outside this range; this chunk cannot by itself describe the full VF3 config block.
- Lines after 103437 contain the actual `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK` shift and mask macros, then VF6 AER severity/correctable/log/ATS/ARI definitions. The current range includes only the register comment for that next group.
- Absolute register addresses, base indices, reset defaults, and access attributes are not present in this sh/mask chunk. They require the paired NBIO 2.3 offset/default headers or hardware register database.
- Runtime consumers and sequencing for FLR, link retraining, MSI/MSI-X programming, AER handling, ATS, and ARI are outside this chunk and cannot be proven from these macros alone.


### chunk_220d5829b298_0043 lines 103438-105872

# Chunk Research: chunk_220d5829b298_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 103438-105872

## Scope

This chunk is a generated NBIO 2.3 shift/mask header segment for PCI/PCIe configuration-space bitfields. It contains only C preprocessor `#define` constants and register-block comments; there are no functions, structs, enums, inline helpers, executable statements, or local storage.

The requested range starts in the middle of `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK`, at the first visible uncorrectable-error mask shift for `DLP_ERR_MASK`. It then finishes the remaining VF6 PCIe AER, ATS, and ARI field definitions. The main body covers complete repeated address blocks for `VF7`, `VF8`, and `VF9` under `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`. The final part begins the `VF10` address block and stops inside `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, after `CAPTURED_SLOT_POWER_SCALE_MASK` and before the later `FLR_CAPABLE_MASK` and following VF10 registers.

Within this range there are 2,139 visible `#define` lines. Prefix counts are: 182 definitions for the tail of `VF6`, 693 each for complete `VF7`, `VF8`, and `VF9` blocks, and 162 for the beginning of `VF10`.

## APIs And Data Defined

The API surface is the generated macro naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bitmask for that same field, mostly as `L`-suffixed hexadecimal constants.
- Register grouping comments such as `//BIF_CFG_DEV0_EPF0_VF7_1_DEVICE_CNTL` identify each logical PCI config register, but do not define symbols themselves.
- Address-block comments identify repeated virtual-function configuration blocks, for example `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` through `vf10_bifcfgdecp`.

Major register families visible in this chunk:

- Tail of `VF6` PCIe AER: uncorrectable error mask/severity, correctable error status/mask, advanced error capability/control, four TLP header-log registers, four TLP-prefix log registers, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.
- Full `VF7`, `VF8`, and `VF9` PCI conventional header fields: vendor/device IDs, command/status, revision/class/interface bytes, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Full `VF7`, `VF8`, and `VF9` PCIe capability fields: PCIe capability list/header, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- Full `VF7`, `VF8`, and `VF9` MSI/MSI-X fields: MSI capability list, message control, message address/data, mask and pending registers including 64-bit variants, MSI-X capability list, message control, table, and PBA fields.
- Full `VF7`, `VF8`, and `VF9` vendor-specific and AER fields: vendor-specific enhanced capability list/header/data registers; AER enhanced capability list; uncorrectable status/mask/severity; correctable status/mask; AER capability/control; TLP header and prefix logs.
- Full `VF7`, `VF8`, and `VF9` ATS/ARI fields: ATS enhanced capability list, ATS capability/control, ARI enhanced capability list, ARI capability, and ARI control.
- Beginning of `VF10`: conventional PCI header fields through PCIe capability header and the visible part of device capability fields.

The macros describe standard PCI/PCIe concepts including command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `INT_DIS`), status bits (`CAP_LIST`, target/master abort, SERR, parity), payload/read-request sizing, relaxed ordering, extended tags, FLR, link speeds/widths, ASPM/clock/slot/link training fields, MSI vector count and maskability, MSI-X table/PBA BIR and offset fields, AER error status/masking/severity, ECRC controls, ATS translation enable/STU, and ARI function-group controls.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data consumed by register access code elsewhere.

The typical consumer flow is indirect:

1. NBIO 2.3 code includes `nbio_2_3_offset.h` for register addresses and this `nbio_2_3_sh_mask.h` header for fields.
2. AMDGPU/NBIO helper macros token-paste register and field names into the generated `__SHIFT` and `_MASK` macro names.
3. Write paths clear a masked field, shift the caller value by the corresponding shift constant, and write the resulting value through MMIO/SMN/config-space helpers.
4. Read paths mask and shift register values to decode PCIe status, capability, interrupt, error-reporting, ATS, or ARI state.

The control-flow effect is therefore hardware-facing but indirect: these definitions decide which bits the executable driver code reads, writes, masks, or preserves.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. State effects occur only in consumers that use these macros with register read/write helpers.

Consumer writes can affect VF PCI command enablement, bus mastering, interrupt disable state, PCIe error reporting enable bits, relaxed ordering/no-snoop behavior, max payload/read request size, function-level reset initiation, link-control flags, MSI/MSI-X configuration, AER masks/severity, ECRC controls, ATS ATC enablement/STU, and ARI group-control bits.

Consumer reads can observe VF identity/class/header values, status/error flags, BAR contents, capability-list pointers, PCIe device/link capability and status, MSI/MSI-X table and pending state, AER uncorrectable/correctable status, logged TLP headers/prefixes, ATS capability, and ARI capability state.

For `VF7`, `VF8`, and `VF9`, the block layout is highly regular and appears complete within this chunk. For `VF6` and `VF10`, the range is partial: VF6 state begins before this chunk, and VF10 device capability continues after it.

## Dependencies

- The paired address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk provides bit positions and masks, not register addresses.
- The paired reset/default data for this ASIC register set is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`.
- Direct in-tree includers of both `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c` include the matching NBIO 2.3 offset header but not this shift/mask header directly in the visible include list.
- Similar NBIO generated headers, especially `nbio_6_1_sh_mask.h`, contain analogous VF field families and can help compare generated layout patterns, but they are separate ASIC contracts and should not be substituted for this file.

## Risks And Invariants

- Exact macro names, shifts, and masks are the contract. Consumers commonly rely on token-pasting conventions, so spelling, double underscores, and suffixes are ABI-like inside the driver source.
- Shift/mask pairs must stay synchronized. A single incorrect mask or shift can cause a read-modify-write path to alter adjacent PCIe capability, MSI, AER, ATS, or ARI bits.
- The repeated `VF7`/`VF8`/`VF9` blocks are structurally similar but not interchangeable at the symbol level. Copying a macro from one VF prefix into another context would target the wrong generated register name.
- AER fields use very similar status, mask, and severity names. Mixing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros can compile in some token-paste contexts while changing error reporting behavior.
- MSI/MSI-X fields have nearby 32-bit and 64-bit variants (`MSI_MSG_DATA`, `MSI_MSG_DATA_64`, `MSI_MASK`, `MSI_MASK_64`, pending variants). Selecting the wrong variant can decode or program the wrong config register.
- ATS and ARI capability/control fields are virtualization-sensitive. Incorrect `ATC_ENABLE`, `STU`, or ARI function group bits can affect translation caching and alternative routing interpretation for virtual functions.
- The chunk starts and ends mid-register-family. Treating it as standalone complete coverage would miss the preceding part of VF6 AER and the following part of VF10 PCIe capability/control/status definitions.
- These generated headers should normally be regenerated from the ASIC register database rather than edited by hand.

## Unresolved Cross-Chunk References

- Lines before 103438 contain the start of `BIF_CFG_DEV0_EPF0_VF6_1_PCIE_UNCORR_ERR_MASK`, including its comment and any fields before `DLP_ERR_MASK`; they also contain the earlier VF6 conventional, PCIe capability, MSI/MSI-X, vendor-specific, and AER status definitions.
- Lines after 105872 contain the remainder of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, beginning with `FLR_CAPABLE_MASK`, then VF10 device control/status, link fields, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- Absolute register addresses and address-space details are unresolved in this chunk and must be taken from `nbio_2_3_offset.h` and any generated register-list macros that include it.
- Runtime semantics are inferred from PCI/PCIe field names and generated grouping; actual programming sequences are in NBIO, SR-IOV/MxGPU, SMU power-management, and possibly display resource code outside this range.
- Hardware reset values and whether fields are read-only, write-one-to-clear, sticky, or reserved are not fully encoded in this shift/mask slice; defaults and hardware documentation/source database are outside this chunk.



### chunk_228d81adf670_0044 lines 105873-108292

# Chunk Research: chunk_228d81adf670_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 105873-108292

## Scope and Role

This chunk is a generated AMD NBIO 2.3 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for PCI/PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_VF*_1` virtual-function register blocks.

The visible range starts at the final mask of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, continues through the rest of the VF10 PCIe capability and enhanced capability definitions, then covers complete VF11 and VF12 config blocks, and finally covers the beginning and middle of VF13 through the shift definitions for `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`. It ends before that VF13 uncorrectable-error status register's mask definitions.

This file does not implement executable driver logic. Its role is to provide stable symbolic bit positions and masks used by AMDGPU/NBIO code when composing, updating, or decoding MMIO or configuration-space register values for SR-IOV-style virtual functions.

## Visible API Surface

- The chunk begins with `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP__FLR_CAPABLE_MASK`, completing a register group whose shift definitions and earlier masks are outside this chunk.
- For `VF10_1`, the visible complete groups cover:
  - PCIe Device Control and Status: correctable/non-fatal/fatal/unsupported-request reporting enables, relaxed ordering, payload size, extended tag, no-snoop, read request size, function-level reset initiation, pending transactions, and error-status bits.
  - Link Capability, Link Control, and Link Status: link speed/width, ASPM/power-management fields, L0s/L1 latency, clock power management, surprise-down and data-link active reporting, retraining, common clock, autonomous bandwidth interrupts, DRS signaling, current negotiated link state, and link training/activity status.
  - Device Capability 2, Device Control 2, Status 2, Link Capability 2, Link Control 2, and Link Status 2: completion timeout, ARI, AtomicOps, IDO, LTR, OBFF, ten-bit tags, TLP prefix handling, emergency power reduction, FRS, supported link speed vectors, crosslink/RTM/DRS support, compliance mode, de-emphasis, equalization status, and downstream component presence.
  - MSI and MSI-X capability registers: capability list headers, MSI enable/multiple-message/64-bit/per-vector-mask fields, message address/data/mask/pending registers, MSI-X table size/function-mask/enable fields, and table/PBA BIR plus offset fields.
  - Vendor-specific and AER enhanced capability headers: capability ID, version, next pointer, VSEC ID/revision/length, and two scratch registers.
  - AER status/control logs: uncorrectable error status, mask, severity, correctable error status/mask, advanced error capability control, four TLP header logs, and four TLP prefix logs.
  - ATS and ARI enhanced capability groups: ATS capability/control fields for invalidate queue depth, page-aligned request, global invalidate, STU, ATC enable; ARI capability/control fields for MFVC/ACS function groups, next function number, and function group selection.
- The `VF11_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp` and is complete within this chunk. It includes the standard PCI header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency) followed by the same PCIe, MSI/MSI-X, VSEC, AER, ATS, and ARI groups described for VF10.
- The `VF12_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and is also complete within this chunk. It repeats the same standard PCI header, PCIe capability, interrupt capability, vendor-specific, AER, ATS, and ARI surface with `VF12_1` prefixes.
- The `VF13_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`. The visible portion covers the standard PCI header, PCIe capability, Device/Link capability and control groups, MSI/MSI-X groups, vendor-specific enhanced capability groups, and the shift definitions for `PCIE_UNCORR_ERR_STATUS`. The matching uncorrectable-error status masks and later VF13 AER/ATS/ARI groups continue after the requested range.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants.

The implied use pattern is:

1. Select the target register address from the companion NBIO offset header.
2. Use `REGISTER__FIELD__SHIFT` to position a field value or to normalize an extracted value.
3. Use `REGISTER__FIELD_MASK` to isolate, clear, or preserve the target bits during a register read-modify-write operation.
4. Apply the resulting value through AMDGPU/NBIO register or PCI config access helpers outside this header.

The repeated VF10-VF13 blocks encode structural control relationships rather than C branches. For example, a VF reset path may test `FLR_CAPABLE` and write `INITIATE_FLR`; an interrupt setup path may program MSI/MSI-X fields; an AER path may read status bits, apply masks/severity, and inspect header or TLP-prefix logs.

## State Model

- All represented state is hardware-visible register state. The header itself stores no C data and performs no side effects.
- Macro names follow the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. This convention is part of the API consumed by register helper macros and by code that avoids hard-coded bit constants.
- The major state namespace is partitioned by virtual-function instance: trailing prefixes `VF10_1`, `VF11_1`, `VF12_1`, and `VF13_1` describe parallel PCIe configuration layouts for separate virtual functions.
- Standard PCI config state includes command/status enables, class/revision identity, BARs, subsystem IDs, ROM base, capability list pointer, and legacy interrupt fields.
- PCIe operational state includes device/link capabilities, controls, status, reset trigger bits, link training/negotiation status, completion-timeout and LTR controls, ARI/ATS capability state, and TLP prefix or AtomicOp policy bits.
- Interrupt state includes MSI/MSI-X enablement, message address/data registers, per-vector mask/pending state, MSI-X table metadata, and PBA metadata.
- Error-reporting state includes AER uncorrectable/correctable status, masks, severities, ECRC capability/control, first-error pointer, multi-header log controls, and header/prefix log storage.
- Several fields are full-register payloads, such as BARs, MSI masks/pending registers, message address high registers, vendor-specific scratch registers, TLP header logs, and TLP prefix logs.

## Dependencies and Integration Points

- This chunk depends on companion NBIO register-offset/address headers for the actual register addresses. This file supplies bit positions only.
- The macros are intended to be used with AMDGPU/NBIO register access helpers and PCIe configuration logic outside the chunk.
- The definitions mirror PCI, PCI Express Capability, MSI, MSI-X, PCIe Advanced Error Reporting, ATS, ARI, and vendor-specific enhanced capability layouts. Driver code must preserve the semantic differences between status, mask, severity, enable, capability, and log registers even though they are all just constants here.
- The virtual-function naming suggests integration with SR-IOV or virtualized GPU paths where the driver or firmware exposes multiple VF configuration spaces.
- AER definitions integrate with error detection, interrupt handling, recovery, and diagnostic logging code.
- ATS/ARI definitions integrate with IOMMU/address-translation and extended function-numbering behavior, but the policy and sequencing are outside this generated header.

## Risks and Invariants

- A wrong shift or mask silently targets the wrong hardware bit. The risk is amplified by the mechanically repeated VF10-VF13 blocks, where a generator or copy error can affect only one VF instance while leaving adjacent instances apparently correct.
- The chunk has two incomplete boundary registers: it starts with the final `VF10_1_DEVICE_CAP` mask and ends before the `VF13_1_PCIE_UNCORR_ERR_STATUS` masks. Any per-register consumer or documentation merger must combine adjacent chunks to avoid treating those groups as complete.
- Fields ending in names such as `_MASK_MASK` are intentional because the field name itself is `*_MASK` and the generated suffix adds another `_MASK`. Tooling must not collapse these identifiers.
- Status, mask, severity, acknowledge, enable, and control fields with similar names have different hardware semantics. A consumer that writes a status bit as though it were an enable bit, or uses a mask register constant against a status register, can lose error information or leave error reporting disabled.
- Reset and link-control fields such as `INITIATE_FLR`, `RETRAIN_LINK`, compliance mode, autonomous speed/width disable, and de-emphasis controls can disrupt a VF or link if used outside the required hardware sequencing.
- MSI/MSI-X fields mix capability metadata, enables, function mask, table location, PBA location, message address/data, pending state, and vector masks. Incorrect read-modify-write handling can misroute interrupts or leave vectors masked.
- Full-width `0xFFFFFFFFL` masks should be treated as unsigned 32-bit register masks by consumers; signed interpretation can produce confusing comparisons or casts on some paths.
- Capability list `NEXT_PTR` and enhanced capability `NEXT_PTR` fields are structural links through PCI/PCIe config space. Incorrect values would break capability discovery, but this chunk only names the fields and does not validate list topology.

## Unresolved Cross-Chunk References

- Lines before 105873 contain the start of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, including its comment, shift definitions, and earlier masks.
- Lines after 108292 contain the `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS` mask definitions and likely continue with VF13 AER mask/severity, correctable-error, AER capability, header logs, TLP prefix logs, ATS, and ARI groups.
- The companion offset/address definitions for these VF10-VF13 registers are outside this chunk, likely in the matching NBIO 2.3 offset header.
- The actual call sites that perform VF configuration, FLR, link control, interrupt programming, AER handling, ATS, ARI, and vendor-specific scratch access are outside this generated mask header.
- Whole-file analysis is needed to confirm whether VF0-VF9 and VF14+ share the same field layout and whether any VF-specific deviations exist outside this line range.


### chunk_9ff93b534da1_0045 lines 108293-110724

# Chunk Research: chunk_9ff93b534da1_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 108293-110724

## Scope

This chunk is a data-only slice of the generated AMD NBIO 2.3 shift/mask register header. It contains C preprocessor constants for PCI configuration-space bitfields under `BIF_CFG_DEV0_EPF0_*`, focused on SR-IOV-style virtual functions `VF13` through `VF17` for endpoint function `DEV0_EPF0`.

The range starts inside `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`: the `__SHIFT` definitions for that register are immediately before the chunk, while this chunk begins with its `_MASK` definitions. It then completes the remaining visible PCIe advanced-error, ATS, and ARI definitions for `VF13`, contains complete repeated PCI/PCIe capability blocks for `VF14`, `VF15`, and `VF16`, and begins the `VF17` block through only the first two masks of `VF17_1_PCIE_CAP`.

There are no functions, structs, enums, inline helpers, includes, or executable statements in this range. The visible API is entirely generated `#define` symbols.

## APIs And Data Defined

- The exported API consists of 2,136 visible `#define` constants across 285 visible register names.
- Symbol names follow the generated pattern `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` for bit positions and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK` for bit masks.
- All constants are compile-time numeric literals, usually hex values with an `L` suffix. Width varies by register: 8-bit PCI header fields use masks such as `0xFFL`, 16-bit capability/control/status fields use masks such as `0xFFFFL` or subfields within that width, and 32-bit BAR/log/table fields use masks such as `0xFFFFFFFFL`.

The visible register families are:

- `VF13` tail: completes advanced error reporting for one virtual function, including uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log dwords, four TLP prefix log dwords, ATS enhanced capability/cap/control, and ARI enhanced capability/cap/control.
- `VF14`, `VF15`, and `VF16`: full repeated PCI configuration-space and PCIe capability field layouts from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF17` head: PCI identity/header fields from `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, six BARs, subsystem adapter ID, ROM base, capability pointer, interrupt/min/max latency fields, `PCIE_CAP_LIST`, and the first visible portion of `PCIE_CAP`.

Major capability groups repeated in each full VF block include:

- Standard PCI header fields: vendor/device IDs, command/status, class code bytes, cache line, latency, header type, BIST, BAR1-BAR6, CardBus CIS pointer, subsystem IDs, ROM base, capability pointer, interrupt line/pin, and min/max latency.
- PCIe capability: capability list header, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, second-generation device/link capability/control/status registers.
- MSI and MSI-X capability layouts: MSI capability list and message control, low/high address, data, mask, 64-bit data/mask, pending bits, MSI-X message control, table, and PBA.
- Vendor-specific PCIe extended capability: enhanced capability list, VSEC header, and two scratch registers.
- Advanced Error Reporting: AER enhanced capability list; uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked errors; correctable status/mask bits for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory non-fatal, internal correctable error, and header-log overflow.
- ATS and ARI extended capabilities: enhanced capability-list headers, ATS invalidate queue and ATC enable controls, and ARI multifunction/ACS function group controls.

## Control Flow

This chunk has no runtime control flow. The constants are consumed by other C code at compile time to construct or decode register fields.

The typical consuming flow is:

1. A user of NBIO 2.3 PCI configuration registers includes `nbio_2_3_offset.h` for `cfgBIF_CFG_DEV0_EPF0_VF<N>_1_*` addresses and this file for matching field masks and shifts.
2. Register helper macros or handwritten code select an address such as `cfgBIF_CFG_DEV0_EPF0_VF14_1_DEVICE_CNTL` and compose, test, or extract fields with symbols such as `BIF_CFG_DEV0_EPF0_VF14_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `..._MASK`.
3. The resulting value is used for config-space or indirect NBIO register reads/writes.

Bad constants here can indirectly alter later control flow in consumers. For example, a wrong status mask can make a polling loop believe a PCIe error, link state, MSI state, or transaction-pending state is clear or set when it is not; a wrong control mask can make writes affect the wrong PCIe control bits.

## State And Data Effects

- The header itself has no mutable software state and performs no reads or writes.
- Its constants define the software contract for NBIO PCI configuration-space field layout for virtual functions. Runtime state affected by consumers includes PCI command enables, error-reporting enables, payload/read-request sizing, link power/control fields, MSI/MSI-X configuration, AER masks/severity/status, ATS ATC enable state, and ARI function-group state.
- Full-width fields expose raw register payloads for BARs, CardBus CIS pointer, ROM base, MSI masks/pending bits, MSI-X table/PBA, AER header logs, TLP prefix logs, and vendor-specific scratch dwords.
- Some fields represent control bits that can initiate side effects when written, notably `INITIATE_FLR`, MSI/MSI-X enables and masks, AER masks/severity bits, ATS `ATC_ENABLE`, and ARI enable/function-group fields.
- Status/error fields such as AER status, PCI/PCIe status, device status, link status, MSI pending, and header-log overflow are hardware-observed state. Their exact clear semantics are not encoded by this header and must come from the hardware spec or consuming code.

## Dependencies

- The matching address/offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. It defines `cfgBIF_CFG_DEV0_EPF0_VF14_1_*`, `cfgBIF_CFG_DEV0_EPF0_VF15_1_*`, `cfgBIF_CFG_DEV0_EPF0_VF16_1_*`, and neighboring VF address constants corresponding to the mask/shift symbols here.
- Consumer code depends on exact generated spelling. The `VF<N>_1` token, register token, field token, and `__SHIFT`/`_MASK` suffixes are part of the macro API and are likely used by token-pasting register helpers.
- PCI/PCIe semantic dependencies are external to this generated header: PCI config command/status layout, PCI Express capability structure, MSI/MSI-X, AER, ATS, and ARI register definitions determine what each bit means.
- The chunk belongs to a much larger generated ASIC register family. Neighboring chunks contain the prior `VF13` definitions and the later remainder of `VF17`; this range alone is not a complete per-file map.

## Risks And Invariants

- Numeric fidelity is the main invariant. A shifted or mistyped mask can compile cleanly but cause hardware programming, error handling, or status decoding to target the wrong bit.
- Every field's `_MASK` must match its `__SHIFT` and intended field width. Multi-bit fields such as `DEVSEL_TIMING`, payload size, read request size, link speed/width, MSI multi-message count, VSEC length, AER first error pointer, ATS queue depth/STU, and ARI next function number are especially sensitive to width mistakes.
- The three complete blocks for `VF14`, `VF15`, and `VF16` are structurally duplicated. A divergence between corresponding registers should be treated as suspicious unless documented by hardware generation data.
- The range starts mid-register and ends mid-block. Validation tools must not flag missing `VF13_1_PCIE_UNCORR_ERR_STATUS__*__SHIFT` symbols or missing later `VF17` fields as absent from the file without checking adjacent chunks.
- MSI address/data/mask fields have overlapping/adjacent config offsets in the matching offset file; field name selection matters because `_64` and non-`_64` variants are distinct API symbols even when they map near the same capability layout.
- AER status/mask/severity registers share nearly identical field names but different semantics. Selecting `*_STATUS`, `*_MASK`, or `*_SEVERITY` incorrectly can turn a status test into a configuration write target or alter reporting behavior.
- Many status-like fields may be write-one-to-clear or otherwise side-effectful in hardware, but that is not visible in the generated mask header. Consumers should avoid generic read-modify-write assumptions without register-specific semantics.
- Manual edits are high risk because this file is generated register metadata. Corrections should normally be made in the authoritative register database or generator input, then regenerated consistently with `nbio_2_3_offset.h`.

## Unresolved Cross-Chunk References

- Lines before 108293 contain the opening portion of `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`, including all visible `__SHIFT` definitions for that register and earlier `VF13` PCI/PCIe capability fields.
- Lines after 110724 complete `VF17_1_PCIE_CAP`, define `VF17_1_DEVICE_CAP`, `VF17_1_DEVICE_CNTL`, and continue through the rest of the `VF17` capability and AER/ATS/ARI block.
- Runtime users of these specific `BIF_CFG_DEV0_EPF0_VF<N>_1_*` macros are outside this chunk. This report identifies the compile-time register-field API, not the actual access paths, locking, sequencing, or reset handling used by the driver.
- The generator source and source register database are not visible here, so reset values, access permissions, reserved-bit rules, write-one-to-clear behavior, and ASIC errata remain external.
- Complete validation requires correlating this file with the matching `nbio_2_3_offset.h` addresses and any local register-access helper macros that paste `_MASK` and `__SHIFT` names.


### chunk_69bcac118fcb_0046 lines 110725-113144

# Chunk Research: chunk_69bcac118fcb_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 110725-113144

## Scope

This chunk is part of a generated AMD NBIO register shift/mask header. It contains only C preprocessor constants: `#define` names for register bitfield shifts and bit masks. There are no functions, structs, executable statements, or runtime control-flow constructs in this slice.

The covered namespace is PCI/PCIe configuration space for SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0_*_1`:

- Tail of `VF17_1`, starting in the middle of `BIF_CFG_DEV0_EPF0_VF17_1_PCIE_CAP`.
- Complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`.
- Complete `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp`.
- Partial `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf20_bifcfgdecp`, ending in the middle of `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`.

## APIs and Data Surface

The public surface is macro-only. Each register field generally has two exported constants:

- `...__FIELD__SHIFT`: bit offset of the field.
- `...__FIELD_MASK`: bit mask for extracting or updating the field.

Consumers elsewhere in the AMDGPU driver can include this header and combine these constants with register read/write helpers, usually by masking raw register values and shifting fields into position. This chunk does not define the register addresses themselves; it only supplies per-field bit layout metadata.

The major PCI/PCIe groups visible here are:

- PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- Address Translation Services and Alternative Routing-ID Interpretation: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

## Control Flow

There is no runtime control flow. The effective "flow" is declaration order:

1. The chunk begins with the last `VF17_1_PCIE_CAP` masks and continues through remaining VF17 PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI macros.
2. It then starts the `VF18_1` address block and declares a full repeated PCI/PCIe layout.
3. It repeats the same full layout for `VF19_1`.
4. It starts `VF20_1` and proceeds from base PCI config fields through MSI/MSI-X and vendor-specific extended capability fields.
5. The chunk stops after the three `VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` shift macros; the corresponding masks and following AER fields are outside this chunk.

## State and Semantics

The header does not store mutable state. It encodes static hardware register layout state: bit offsets and masks for PCI/PCIe configuration registers exposed per virtual function.

The repeated VF blocks are structurally nearly identical. Important semantic field families include:

- Function enable/control bits in `COMMAND`, such as I/O access, memory access, bus master, parity response, SERR, and interrupt disable.
- PCI status bits for interrupt, capability list presence, target/master abort, system error, and parity error.
- PCIe device capability/control/status bits for payload size, relaxed ordering, extended tags, no-snoop, FLR, completion timeout, atomic operations, LTR, OBFF, emergency power reduction, 10-bit tags, and TLP prefix controls.
- Link capability/control/status bits for supported/current link speed, width, ASPM/PM, link disable/retrain, common clock, bandwidth interrupts, equalization, DRS, and crosslink-related fields.
- MSI/MSI-X fields for message enablement, message address/data, vector masks, pending bits, MSI-X table/PBA BAR indicator, offsets, table size, function mask, and enable.
- AER fields for uncorrectable/correctable error status, masks, severity, ECRC controls, header logging, and TLP prefix logs.
- ATS/ARI fields for invalidate queue depth, ATC enable, function group capability/control, and next function number.

## Dependencies

This chunk depends on conventional PCI/PCIe register semantics and on adjacent generated header sections for completeness. The macros are useful only together with:

- Register address definitions for the same `BIF_CFG_DEV0_EPF0_VF*_1_*` registers, likely in companion `*_d.h`, `*_offset.h`, or neighboring generated ASIC headers.
- AMDGPU register access helpers that read/write NBIO/BIF config space and apply these masks/shifts.
- Neighboring chunks of this same file, because this slice starts and ends inside logical register blocks.

There are no include directives or direct references to C symbols in this range.

## Risks

- Boundary incompleteness: `VF17_1_PCIE_CAP` is only partially present at the start, and `VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is only partially present at the end. Any consumer report or generated index must merge adjacent chunks before treating those registers as complete.
- Generated-name collisions are unlikely inside one header because each macro is VF-qualified, but the naming pattern is extremely repetitive. Manual edits would be high-risk because a wrong VF number, field suffix, mask, or shift could silently target the wrong virtual function field.
- Several mask names contain duplicated semantic suffixes by construction, for example `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. This is expected from a register named `*_MASK` containing fields named `*_MASK`, but downstream string parsers may misinterpret it.
- Some field names preserve odd generated spelling such as `DRS_SUPPORTEDRESERVED`. Treat these as generated ABI names; normalizing them would break existing includes.
- Literal suffixes vary by field width, for example `0xFFFFL`, `0xFFFFFFFFL`, and smaller 16-bit masks. Consumers should not infer register width solely from suffix style; use the register definition context.

## Unresolved Cross-Chunk References

- Lines before 110725 contain the beginning of `BIF_CFG_DEV0_EPF0_VF17_1_PCIE_CAP`, including its comment and shift definitions. This chunk contains only `SLOT_IMPLEMENTED_MASK` and `INT_MESSAGE_NUM_MASK` from that register.
- The full beginning of the `VF17_1` address block, including base PCI config fields up through most of `PCIE_CAP`, is outside this chunk.
- Lines after 113144 contain the rest of `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, starting with its masks, and likely the following `VF20_1` AER/ATS/ARI registers.
- Any final per-file report should reconcile the repeated VF17/VF18/VF19/VF20 structure with adjacent VF blocks to confirm whether all virtual functions share identical field layouts.


### chunk_6f7b68ce64fe_0047 lines 113145-115572

# Chunk Research: chunk_6f7b68ce64fe_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 113145-115572

## Scope

This chunk is a generated-style AMD NBIO 2.3 register field mask header slice. It contains preprocessor constants only: no functions, structs, enums, executable code, include directives, or include-guard boundaries are visible in this range.

The range exports `#define` names for PCI configuration-space bit shifts and masks for SR-IOV virtual-function configuration blocks under `BIF_CFG_DEV0_EPF0_VF*_1_*`. The naming convention follows the usual AMD register header contract: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed bit mask. Consumers combine these field constants with matching `cfg...` register address constants from `nbio_2_3_offset.h`.

## APIs And Data Defined

The visible macro API covers the tail of virtual function 20, all of virtual functions 21 through 23, and the beginning of virtual function 24:

- `VF20`: starts mid-register at the mask entries for `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, then continues through Advanced Error Reporting status/mask/severity, correctable error status/mask, AER capability control, AER header and TLP prefix logs, ATS capability/control, and ARI capability/control.
- `VF21`, `VF22`, and `VF23`: complete repeated address blocks labeled `nbio_nbif0_bif_cfg_dev0_epf0_vf21_bifcfgdecp`, `...vf22...`, and `...vf23...`.
- `VF24`: begins a new address block at `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` and includes the base PCI header fields through `CAP_PTR`; later VF24 capability and error-reporting fields are outside this chunk.

For the complete VF21-VF23 blocks, each virtual function receives the same field layout:

- Standard PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit aliases, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific PCIe extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3`, and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3`.
- ATS and ARI extended capability fields: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.

The individual fields map directly to PCI/PCIe configuration bits: command enables such as I/O, memory, bus master, SERR, and interrupt disable; status bits such as capability list, interrupt status, parity/system/abort errors; PCIe device and link capabilities/control/status; interrupt-vector configuration; AER uncorrectable and correctable error bits; ECRC and header-log controls; ATS invalidate queue and ATC enable; and ARI function grouping controls.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants that are consumed by driver code or generated tables.

The effective consuming flow is:

1. NBIO 2.3 driver code includes `nbio_2_3_offset.h` for register addresses and `nbio_2_3_sh_mask.h` for field layout.
2. Code uses AMDGPU bitfield helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or equivalent mask/shift expressions, to assemble or decode register values.
3. The resulting values are read from or written to PCI configuration/register space for the relevant NBIO virtual function.

The repeated VF21-VF23 blocks imply data-driven or token-pasted access patterns are possible: the macro names are themselves part of the API, even though no access logic appears in this file.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware/configuration state:

- PCI command/status fields gate access enablement, bus mastering, interrupt disablement, and error reporting visibility for each virtual function.
- BAR, ROM, subsystem adapter, class-code, revision, header, and BIST fields describe PCI function identity and resource layout.
- PCIe capability fields describe and control device/link properties, including payload/read-request sizes, error enables, relaxed ordering/no-snoop behavior, link speed/width, retraining, ASPM-related fields, and second-generation PCIe capability/control/status fields.
- MSI and MSI-X fields describe interrupt capability, vector enablement, table/PBA location, and message address/data/mask/pending state.
- AER fields describe uncorrectable/correctable error status, masks, severity, ECRC controls, first-error pointer, header logs, and TLP prefix logs.
- ATS and ARI fields describe address translation support/control and alternative routing-ID interpretation controls.

Because this is macro data, local memory safety is not the issue. Incorrect constants would instead misprogram or misdecode hardware configuration fields in consumers.

## Dependencies

- The matching address definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; this chunk only provides shifts and masks.
- Direct NBIO 2.3 include users found in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`, each including both the offset and mask headers. Display resource files include the NBIO 2.3 offset header as well.
- Common AMDGPU field helpers defined outside this file depend on exact macro spellings of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Hardware semantics come from the NBIO/PCIe register specification. This generated header is a hardware contract for NBIO 2.3 and should stay synchronized with the corresponding offset header and any generated register database.

## Risks And Invariants

- Numeric fidelity is the key invariant. A single wrong shift or mask can silently target the wrong bit in PCIe configuration space.
- Macro names are API surface. Renaming a register or field macro can break token-pasting helper use even if the numeric value remains correct.
- VF21, VF22, and VF23 are repeated layouts and should remain structurally identical except for the virtual-function number embedded in the macro prefix.
- The chunk begins mid-definition group for VF20 and ends mid-address-block for VF24. Completeness checks limited to this range will falsely report missing fields unless adjacent chunks are considered.
- Some register fields are full-width `0xFFFFFFFFL` payloads, such as BARs, message addresses, AER header logs, TLP prefix logs, and vendor scratch registers. Consumers must not assume all macros describe narrow bitfields.
- Some MSI 32-bit and 64-bit register names intentionally share adjacent/overlapping address-space concepts in the matching offset header; field constants should be interpreted with the selected MSI capability mode.
- Manual edits to this generated-style header risk diverging from authoritative ASIC register data and from parallel VF blocks elsewhere in the same file.

## Unresolved Cross-Chunk References

- Lines before 113145 contain the start of the `BIF_CFG_DEV0_EPF0_VF20_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` block, including its comment and shift macros. This chunk starts at the remaining mask entries for that register.
- Earlier lines also contain the VF20 base PCI, PCIe, MSI/MSI-X, and vendor-specific capability blocks; only the VF20 AER/ATS/ARI tail is visible here.
- Lines after 115572 continue the VF24 block beginning with `INTERRUPT_LINE`, `INTERRUPT_PIN`, `MIN_GRANT`, `MAX_LATENCY`, PCIe capabilities, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI fields.
- The file-level include guard, earlier VF blocks, later VF blocks, and closing `#endif` are outside this chunk.
- Absolute register addresses, base-index metadata, and any register-access functions are outside this header. They must be resolved through `nbio_2_3_offset.h` and NBIO/AMDGPU implementation files.


### chunk_98670d76f188_0048 lines 115573-117994

# Chunk Research: chunk_98670d76f188_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 115573-117994

## Scope

This chunk is a generated AMD NBIO 2.3 register field-mask header slice. It exports C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers under the `BIF_CFG_DEV0_EPF0_VF*_1_*` namespaces. There are no functions, structs, executable statements, loops, branches, locks, direct register reads, or direct register writes in this range.

The range starts at the VF24 interrupt-line register and continues through the rest of the visible VF24 PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field definitions. It then contains complete generated blocks for VF25 and VF26. The range begins the VF27 block at its address-block marker and continues through the first field of `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, ending before that register's remaining fields.

## Exported APIs and Macro Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and companion register headers. Each field normally appears as a pair:

- `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`

This chunk contains 2,143 visible `#define` entries. The VF coverage is asymmetric because of chunk boundaries:

- VF24: tail of the block, from `INTERRUPT_LINE` through `PCIE_ARI_CNTL`.
- VF25: complete block under `nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp`.
- VF26: complete block under `nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp`.
- VF27: beginning of the block under `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp`, from `VENDOR_ID` through only `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__CAP_ID__SHIFT`.

For complete VF25 and VF26 blocks, the standard PCI configuration fields include vendor/device IDs, command/status, revision and class-code bytes, cache-line and latency bytes, header and BIST fields, BAR1-BAR6 base-address fields, CardBus CIS pointer, subsystem adapter IDs, ROM base address, capability pointer, interrupt line/pin, and min-grant/max-latency bytes.

The PCIe capability fields include capability-list headers, `PCIE_CAP`, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2. These expose payload size, read-request size, FLR, error-reporting enables, relaxed ordering, no-snoop, completion timeout, ARI forwarding, atomic operation controls, ID-based ordering, LTR, OBFF, 10-bit tag controls, TLP prefix controls, supported link speeds, link width, ASPM/power-management controls, retraining, equalization, deemphasis, DRS, RTM presence, and data-link status bits.

Interrupt capability fields cover MSI and MSI-X: capability-list IDs and next pointers, MSI enable and multi-message fields, 64-bit MSI support, per-vector masking support, MSI message address/data, mask and pending registers, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.

Extended capability fields cover vendor-specific capability headers and scratch registers, PCIe Advanced Error Reporting capability headers, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control fields, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.

## Control Flow and Programming Model

There is no runtime control flow in this chunk. The programming model is implicit: driver code includes this header with companion offset/base-index headers, reads or composes register values elsewhere, applies the masks and shifts from this file, and writes or decodes the appropriate BIF config-space fields.

Visible operational flows represented by the masks include PCI enumeration/resource setup, command/status management, PCIe device and link setup, interrupt programming through MSI/MSI-X capabilities, AER error classification and logging, ATS enablement, and ARI function-group control. The header itself does not enforce sequencing, access permissions, legal encodings, or read-modify-write preservation; those rules must be implemented by consumers.

## State Represented

The macros describe hardware-visible configuration state for NBIO/BIF virtual functions:

- Identity and enumeration state: vendor ID, device ID, revision, class code, header type, BIST, subsystem IDs, and capability pointers.
- Resource mapping state: BARs, ROM base address, CardBus CIS pointer, interrupt line/pin, cache-line size, latency timer, min grant, and max latency.
- PCI command/status state: I/O and memory access enables, bus mastering, parity/SERR behavior, interrupt disable/status, capability-list presence, abort/error indicators, DEVSEL timing, and readiness bits.
- PCIe device/link state: payload/read-request sizing, FLR support/initiation, transaction pending status, link speed/width, ASPM and clock power-management controls, link retraining, data-link active status, bandwidth notifications, equalization, deemphasis, and DRS-related bits.
- Extended PCIe feature state: completion timeout, ARI, atomic operations, ID-based ordering, LTR, OBFF, 10-bit tags, end-to-end TLP prefixes, emergency power reduction, FRS, supported link speeds, SKP ordered-set support, RTM presence, and crosslink fields.
- Interrupt state: MSI/MSI-X enablement, vector count fields, message addresses/data, mask and pending bitmaps, MSI-X table and PBA locations.
- Error and diagnostic state: AER uncorrectable/correctable status, masks and severity selectors, ECRC capability/control, first-error pointer, header logs, TLP prefix logs, and vendor-specific scratch fields.
- ATS/ARI state: invalidate queue depth, page-aligned/global invalidate support, STU, ATC enablement, ARI next-function fields, ARI ACS function group capability, and ARI control selectors.

## Dependencies and Consumers

This slice depends only on the C preprocessor and the generated AMD register-header naming convention. It is useful only when paired with companion NBIO 2.3 address definitions, such as the matching offset/base-index header, because this file provides field layouts but not register addresses or access helpers.

Expected consumers are AMDGPU NBIO, BIF, PCIe, and SR-IOV paths that select a virtual-function register address and use these masks/shifts to preserve, set, clear, or decode fields. The macros have no type safety; the `VF24`, `VF25`, `VF26`, and `VF27` namespaces must be matched manually with the corresponding register address namespace by the caller or generated code.

The repeated layouts imply this file was generated from a register database. Field names, widths, and masks are therefore data contracts with the hardware description rather than local handwritten logic.

## Risks and Edge Cases

- The range starts in the middle of VF24. Earlier VF24 identity, command/status, BAR, subsystem, ROM, and capability-pointer definitions are outside this chunk, so VF24 is not complete here.
- The range ends in the middle of `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`. Only `CAP_ID__SHIFT` is visible; `CAP_VER`, `NEXT_PTR`, masks, and all later VF27 vendor-specific, AER, ATS, and ARI fields continue after this chunk.
- Register names that already include `MASK` produce generated names with a doubled suffix, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers must distinguish the hardware register name from the field-mask suffix.
- Many fields are write-sensitive controls or status bits: bus mastering, memory access, interrupt disable, FLR initiation, link retraining, completion timeout, MSI/MSI-X enables, AER masks/severity, ATS enable, and ARI controls. Incorrect read-modify-write handling can alter unrelated PCIe configuration state.
- Multi-bit fields expose bit width and position, not valid values or units. Payload size, read request size, link speed, link width, ASPM, completion timeout, OBFF, function groups, capability pointers, and offsets need PCIe and AMD hardware context.
- Status and log fields may have access semantics not visible in this header, including read-only, write-one-to-clear, sticky, virtualized, or hypervisor-controlled behavior.
- Repeated VF blocks increase copy/paste risk. A valid macro from VF25 or VF26 can compile while being paired with the wrong VF register address.

## Unresolved Cross-Chunk References

- Lines before 115573 contain the beginning of the VF24 block, including the VF24 address-block marker and standard PCI configuration fields needed to describe VF24 fully.
- Lines after 117994 complete `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and continue the remaining VF27 vendor-specific, AER, ATS, and ARI definitions.
- Companion NBIO 2.3 offset/default headers are required to bind these field masks to concrete register offsets and reset/default values.
- Driver source outside this generated header is required to resolve legal encodings, ownership rules for SR-IOV virtual functions, write-clear behavior, polling and timeout expectations, locking, and sequencing around FLR, link retraining, AER handling, MSI/MSI-X programming, ATS, and ARI.


### chunk_be4f0e35d48f_0049 lines 117995-120339

# Chunk Research: chunk_be4f0e35d48f_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 117995-120339

## Scope

This chunk is the final segment of a generated AMD NBIO 2.3 shift/mask header. It contains 2,067 visible `#define` entries and 268 comment anchors. The content is data-only: it exports C preprocessor constants for bitfield shifts and masks, with no functions, structs, enums, inline helpers, executable statements, or runtime algorithms.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` register definition: the `CAP_ID__SHIFT` line is just before the requested range, while `CAP_VER`, `NEXT_PTR`, and all masks are in this chunk. It then finishes the tail of `VF27`, contains complete-looking generated blocks for `VF28`, `VF29`, and `VF30`, and ends with a small `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` block for `BIF_BX_PF1_MM_INDEX`, `BIF_BX_PF1_MM_DATA`, and `BIF_BX_PF1_MM_INDEX_HI`. The final line is the header's closing `#endif`.

Visible address block boundaries:

- `VF27` tail: no local addressBlock header in this range; starts at the partial `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` definition and continues through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`: full repeated `VF28_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp`: full repeated `VF29_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`: full repeated `VF30_1` PCI config-space field layout from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF1 indexed MMIO aperture definitions at the end of the file.

## APIs And Data Defined

The public interface is a flat macro namespace consumed by C code that includes `nbio_2_3_sh_mask.h`. Each field is represented as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

No register addresses are defined in this source chunk. The matching addresses live in the companion offset header, where the same register names appear with prefixes such as `cfgBIF_CFG_DEV0_EPF0_VF28_1_VENDOR_ID`.

The `VF28`, `VF29`, and `VF30` blocks repeat the same PCI/PCIe virtual-function register layout:

- Standard PCI header fields: vendor/device IDs, command/status, revision and class codes, cache-line and latency fields, header type, BIST, BARs, CardBus CIS pointer, subsystem IDs, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list header, PCIe capability metadata, device capability/control/status, link capability/control/status, and PCIe 2.0 device/link capability/control/status registers.
- MSI fields: capability list, enable, multiple-message capability/enable, 64-bit support, per-vector masking support, message address/data, masks, pending bits, and 64-bit variants.
- MSI-X fields: capability list, table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Vendor-specific enhanced capability fields: enhanced capability list header, VSEC header, and two 32-bit scratch registers.
- Advanced Error Reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability headers, ATS invalidate queue/page/global support, STU and ATC enable, ARI capability bits, next function number, ARI function group enables, and function group selection.

The `VF27` tail covers the same late capability groups only: vendor-specific enhanced capability, AER, TLP header/prefix logs, ATS, and ARI. Its earlier PCI header, PCIe, MSI, and MSI-X definitions are outside this requested range.

The final `BIF_BX_PF1_MM_*` definitions expose an indexed register aperture:

- `BIF_BX_PF1_MM_INDEX` defines `MM_OFFSET` in bits 0-30 and `MM_APER` in bit 31.
- `BIF_BX_PF1_MM_DATA` defines a full 32-bit `MM_DATA` field.
- `BIF_BX_PF1_MM_INDEX_HI` defines a full 32-bit high-offset field.

## Control Flow

There is no runtime control flow in this chunk. The only sequence is generated declaration order:

1. A comment names a register or address block.
2. One or more `__SHIFT` macros assign bit positions.
3. Matching `_MASK` macros assign bit masks.
4. The next register comment begins the next field group.

The implied external usage flow is that AMDGPU/NBIO code includes this header with `nbio_2_3_offset.h`, selects a register offset, reads or builds a register value, applies masks and shifts to isolate or encode fields, and writes the result through PCI config or MMIO access helpers. The indexed PF1 block has the usual index/data shape: software would program an offset/aperture through `MM_INDEX` and `MM_INDEX_HI`, then use `MM_DATA` for the selected access. This file does not implement that sequence.

## State Semantics

The macros describe hardware-visible state, not software-owned storage.

- PCI command/status fields control or report VF behavior such as I/O access, memory access, bus mastering, special cycles, memory write invalidate, parity/SERR handling, interrupt disable, capability list presence, target aborts, master aborts, system errors, parity errors, and interrupt status.
- PCI identity and class fields expose vendor/device IDs, revision IDs, class codes, subsystem IDs, and header metadata.
- BAR, ROM, CardBus CIS, MSI address/data, MSI mask/pending, VSEC scratch, AER log, and TLP prefix log fields use full-width or mostly full-width masks and represent 32-bit payload registers rather than small enumerations.
- PCIe device/link capability and control fields describe payload sizing, phantom functions, extended tags, endpoint L0s/L1 latencies, role-based error reporting, link speed/width, ASPM, replay timer, link training, common clock configuration, extended sync, autonomous width/speed disable, target speed, compliance mode, de-emphasis, and equalization-related status.
- AER groups separate status, mask, and severity policy. Status bits report correctable and uncorrectable PCIe errors; mask bits suppress reporting; severity bits classify uncorrectable errors. Header logs and prefix logs capture TLP context.
- ATS fields describe invalidate queue depth, page-aligned request support, global invalidate support, STU, and ATC enable.
- ARI fields describe multifunction/ACS function group capability, next function number, function group enables, and function group selection.
- PF1 indexed MMIO fields expose an address selection state (`MM_OFFSET`, `MM_APER`, `MM_OFFSET_HI`) and a 32-bit data path (`MM_DATA`) for indirect register access.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the corresponding register addresses and base indices. This chunk only supplies field layout.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h` may supply reset/default values for the same generated register names, but defaults are not visible here.
- Runtime consumers are expected to be AMDGPU NBIO/SOC15 register helper code, typically including this shift/mask header alongside the matching offset header and using generated register access macros.
- The field names depend on PCI and PCIe capability specifications for base config space, PCIe capability, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI.
- Correct interpretation depends on generated ASIC register metadata and hardware documentation for access permissions, reset values, side effects, and write-one-to-clear behavior. Those properties are not encoded in these macro names.

## Risks And Invariants

- Numeric fidelity is the critical invariant. Any wrong shift or mask compiles successfully but can read or write the wrong hardware bit.
- Shift and mask pairs must remain synchronized. For example, a field shifted by `0x10` should have a mask covering the corresponding bit range, such as `0x000F0000L` or `0xFFFF0000L` depending on width.
- Repeated VF blocks are expected to remain structurally identical across `VF28`, `VF29`, and `VF30`. Generator drift in a single VF would be hard to catch by normal compilation because each macro name is distinct.
- The range starts mid-register for `VF27_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; a merged report must recover the missing `CAP_ID__SHIFT` from the previous chunk.
- PCIe AER names are similar across status, mask, and severity registers. Consumers must not confuse error observation fields with masking or severity policy fields.
- MSI and MSI-X table/PBA fields split BAR indicator low bits from offset high bits. Misusing the split can point interrupt structures at the wrong BAR or offset.
- The header does not encode read-only, write-only, sticky, or write-one-to-clear behavior. Higher-level code or hardware documentation must determine whether a field can be safely written.
- Full-width masks such as `0xFFFFFFFFL` invite whole-register writes. For hardware registers with reserved or side-effect bits, callers still need read/modify/write discipline if the register contract requires preserving unknown state.
- The final indexed MMIO aperture is powerful: incorrect `MM_OFFSET`, high offset, or aperture selection can redirect subsequent data access to the wrong underlying register.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__CAP_ID__SHIFT` and earlier `VF27` PCI header, PCIe, MSI, and MSI-X fields are outside this chunk.
- Earlier chunks are needed to determine whether `VF27` is structurally identical to `VF28`-`VF30` from the start of its config-space block.
- The file-level include guard and opening generated-header context are outside this chunk; this range only contains the closing `#endif`.
- Register offsets, default values, access permissions, reset behavior, and runtime call sites are not present in this shift/mask-only range.
- Hardware semantics for vendor scratch registers, exact VSEC content, AER side effects, and PF1 indexed MMIO aperture behavior require the generated register database, PCIe specification context, or driver usage outside this chunk.

