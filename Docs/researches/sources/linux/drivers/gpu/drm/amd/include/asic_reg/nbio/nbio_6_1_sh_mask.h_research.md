# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_10573048d1cb_0001: lines 1-2432
- chunk_e269b203f7ca_0002: lines 2433-4882
- chunk_d10f2ba47600_0003: lines 4883-7316
- chunk_d3e885a2d002_0004: lines 7317-9753
- chunk_eb5e6580cee2_0005: lines 9754-12203
- chunk_ba5983d5303f_0006: lines 12204-14629
- chunk_b7a96b8fd47f_0007: lines 14630-17132
- chunk_1de12db4068f_0008: lines 17133-19673
- chunk_7792ebb6957d_0009: lines 19674-22155
- chunk_c7f7f2c261e9_0010: lines 22156-24581
- chunk_72feae2eb7ff_0011: lines 24582-27030
- chunk_e30ea718bb19_0012: lines 27031-29478
- chunk_13fe7588ba4d_0013: lines 29479-31909
- chunk_b27fc08add7c_0014: lines 31910-34356
- chunk_a77d4c7871b9_0015: lines 34357-36791
- chunk_ac4de41dc9cb_0016: lines 36792-39259
- chunk_f22661665d91_0017: lines 39260-41619
- chunk_03a5323ffaa5_0018: lines 41620-43995
- chunk_516a7229cc80_0019: lines 43996-46361
- chunk_8715533a619c_0020: lines 46362-48876
- chunk_8ddced71c608_0021: lines 48877-51626
- chunk_11b7ad8e003b_0022: lines 51627-54054
- chunk_93f645726117_0023: lines 54055-56425
- chunk_46a2403b84b8_0024: lines 56426-59016
- chunk_d1d44cca6f9f_0025: lines 59017-61689
- chunk_6008ca9f5d29_0026: lines 61690-64106
- chunk_d602e95103f6_0027: lines 64107-66460
- chunk_75ab60699028_0028: lines 66461-68826
- chunk_cd27b4fd5dfa_0029: lines 68827-71203
- chunk_747daa82abbe_0030: lines 71204-73879
- chunk_19bb355e6459_0031: lines 73880-76483
- chunk_c187f096ef6d_0032: lines 76484-78913
- chunk_941ab6397473_0033: lines 78914-81270
- chunk_a597755bb024_0034: lines 81271-84013
- chunk_f5abaa2bca57_0035: lines 84014-86535
- chunk_8c3c6a084f5b_0036: lines 86536-88896
- chunk_56c455d0c379_0037: lines 88897-91265
- chunk_8194778fd1fb_0038: lines 91266-93641
- chunk_956e8942f2b6_0039: lines 93642-96341
- chunk_4faff8a8d478_0040: lines 96342-98926
- chunk_eac7edc5e641_0041: lines 98927-101341
- chunk_05b686f542ff_0042: lines 101342-103731
- chunk_25537345f31a_0043: lines 103732-106474
- chunk_eddcd66ae321_0044: lines 106475-108964
- chunk_af158b2de079_0045: lines 108965-111332
- chunk_2a345cfb148d_0046: lines 111333-113705
- chunk_30435c4b0492_0047: lines 113706-116078
- chunk_4c093ba77dbf_0048: lines 116079-118803
- chunk_dcfa29e42ade_0049: lines 118804-121368
- chunk_8d7b271244ac_0050: lines 121369-123770
- chunk_936737be7085_0051: lines 123771-126192
- chunk_6930b5528f6c_0052: lines 126193-128935
- chunk_7608fcfd2dcd_0053: lines 128936-131465
- chunk_057aaf5bd751_0054: lines 131466-133888

## Synthesized Findings

### chunk_10573048d1cb_0001 lines 1-2432

# Chunk Research: chunk_10573048d1cb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 1-2432

## Scope

This chunk is the opening portion of a very large generated AMD NBIO 6.1 register bitfield header. It contains the copyright/license block, starts the `_nbio_6_1_SH_MASK_HEADER` include guard, and then defines C preprocessor macros for register field shifts and masks.

The chunk covers two address blocks:

- `nbio_pcie_pswuscfg0_cfgdecp`, beginning at line 25 and running through the root/bridge-side PSWUSCFG0 PCI/PCIe capability definitions.
- `nbio_nbif_bif_cfg_dev0_epf0_bifcfgdecp`, beginning at line 1617 and covering the beginning of BIF device 0 endpoint function 0 configuration masks up to the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` section header at the chunk boundary.

## APIs And Exports

The exported surface is entirely macro based. For each register field, the file provides one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset used before insertion or after extraction.
- `<REGISTER>__<FIELD>_MASK`, the mask used to isolate the field in a register value.

There are no functions, structs, enums, inline helpers, or runtime symbols in this chunk. Consumers are expected to combine these macros with register offset macros from companion generated headers and with AMDGPU register access helpers elsewhere in the driver.

Major macro families in this chunk include:

- `PSWUSCFG0_*`: PCI bridge/root-port configuration fields, including vendor/device IDs, command/status, revision/class fields, bus numbering, I/O and memory windows, interrupt fields, bridge control, power management, PCIe capability, MSI, subsystem ID, MSI map, vendor-specific extended capability, virtual channel capability, device serial number, AER, secondary PCIe capability, lane equalization, ACS, multicast, LTR, ARI, L1 PM substates, and ESM capability masks.
- `PCIE_*`: shared capability sections inside the PSWUSCFG0 block, such as multicast overlay BARs, L1 PM substate controls, and ESM capability/control/status fields.
- `BIF_CFG_DEV0_EPF0_0_*`: endpoint function 0 configuration fields, covering the standard PCI config header, BARs, ROM BAR, capability pointers, MSI/MSI-X, PCIe capability, VC, device serial number, AER, TLP header/prefix logs, and the start of BAR extended capability definitions.

## Control Flow

There is no executable control flow. The only ordering is declaration order:

1. License and include guard.
2. PSWUSCFG0 address-block comments and mask/shift macros for each register in PCI config-space order.
3. Repeated PCIe extended-capability groups, with each group exposing a capability-list header followed by capability-specific fields.
4. BIF endpoint address-block comments and similarly ordered mask/shift macros for device/function configuration space.

At compile time, C source files that include this header use macro expansion to build masks, extract fields, or program hardware register fields. Runtime sequencing, read/modify/write policy, and side-effect handling are not encoded in this header.

## State Model

The state represented here is hardware register state, not software state. Important represented state categories include:

- PCI command/status bits controlling I/O access, memory access, bus mastering, parity/SERR behavior, interrupts, and error flags.
- PCI identity and classification fields: vendor ID, device ID, revision, programming interface, subclass, base class, subsystem vendor, and subsystem ID.
- Bridge/root-port aperture state for PSWUSCFG0: primary/secondary/subordinate buses, I/O base/limit, memory base/limit, prefetchable memory windows, and bridge IRQ/control fields.
- Endpoint BAR and ROM BAR fields in the BIF block, represented as full 32-bit base-address masks for standard BAR registers.
- Power-management and PCIe capability state: power state, PME enable/status, max payload/read request sizes, relaxed ordering, no-snoop, FLR, link capabilities/control/status, Gen3+ link equalization fields, LTR, ARI, ACS, and L1 substate controls.
- Interrupt delivery state: legacy interrupt line/pin, MSI address/data/mask/pending fields, MSI map registers, and MSI-X table/PBA descriptors.
- Error-reporting state: AER uncorrectable/correctable status, masks, severity, ECRC controls, TLP header logs, and TLP prefix logs.
- Extended speed-mode state in `PCIE_ESM_*`, especially dense per-speed capability bitmaps from approximately 8.0G through 28.0G.

Many status fields are likely read-only or write-one-to-clear in hardware terms, but this chunk only gives bit positions and does not define access semantics.

## Dependencies And Integration

This header has no textual `#include` dependencies in the chunk. It depends conceptually on:

- Companion register-address headers for NBIO 6.1, likely defining register offsets and instance addresses for the same register names.
- AMDGPU/DRM register access helpers that perform MMIO/SMN/config-space reads and writes using these masks.
- PCIe and PCI configuration-space semantics for interpreting standard fields.
- The surrounding include guard, whose closing `#endif` is outside this chunk because the source file continues for many later chunks.

The `L` suffix on mask constants means consumers receive `long` constants. That matches the generated AMD header style, but downstream code must still avoid accidental signedness or width surprises when combining these masks with 32-bit register values.

## Risks

- This is generated register metadata; hand edits would be high risk because one wrong shift or mask silently corrupts hardware programming.
- Several registers represent side-effecting hardware status, enable, reset, FLR, link retrain, equalization, interrupt, and error bits. The masks alone are not sufficient to determine safe write policy.
- Reserved fields are exposed for some registers. Consumers should not program reserved masks unless the relevant hardware programming guide explicitly allows it.
- Repetitive lane and ESM capability definitions are easy to misread during manual review. The lane equalization macros repeat the same field layout for lanes 0-15, and ESM capability registers map many nearby speed names to individual bits.
- The chunk boundary cuts the BIF BAR extended capability area at `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL`; the associated field macros and subsequent BAR6/power-budget definitions are outside this chunk.
- The open include guard and incomplete source-file context mean duplicate names, later address blocks, and final guard closure must be validated by later chunks.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_nbio_6_1_SH_MASK_HEADER` is outside this chunk.
- `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` begins at the chunk boundary; its field definitions continue in the next chunk.
- Later BIF endpoint capability groups, additional device/function blocks, and any repeated NBIO/PCIE register families are not visible here.
- Register offset definitions for these masks are not present in this file chunk and must be correlated with companion `*_d.h` or related generated ASIC register headers.
- Runtime users of these macros are not visible in this chunk, so actual read/write ordering, locking, and hardware-generation selection must be researched in AMDGPU NBIO/PCIe implementation files.


### chunk_e269b203f7ca_0002 lines 2433-4882

# Chunk Research: chunk_e269b203f7ca_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 2433-4882

## Scope

This chunk is a generated-style AMD NBIO 6.1 register bitfield mask header slice. It contains C preprocessor constants only: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` definitions grouped by `//<REGISTER>` comments. There are no functions, structs, enums, storage definitions, branches, loops, or inline helpers in this range.

The range starts immediately after the `//BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` comment, so it includes the BAR5 control field definitions but not the comment line itself. It then finishes the EPF0 PCIe configuration-space capability/register layout, switches at line 3357 to `addressBlock: nbio_nbif_bif_cfg_dev0_epf1_bifcfgdecp`, and covers EPF1 PCIe configuration-space fields through the start of the EPF1 GPUIOV HVVM mailbox `DW1` mask list. The range ends mid-register at `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1__VF2_TRN_ACK_MASK`; the remaining `DW1` masks and later EPF1 fields are outside this chunk.

Within this line range there are 2,097 `#define` lines: 1,062 shift definitions and 1,035 mask definitions. The mismatch is expected from the ending boundary, which includes all `DW1` shifts for VF0-VF15 but only the first few masks.

## APIs And Register Surface

The exported API is the macro namespace for NBIO 6.1 PCIe configuration registers on device 0 endpoint functions EPF0 and EPF1:

- EPF0 tail capability fields: BAR5/BAR6 enhanced BAR control, power budget, dynamic power allocation, secondary PCIe capability, link control 3, lane error status, per-lane equalization controls for lanes 0-15, ACS, ATS, page request, PASID, TPH requester, multicasting, LTR, ARI, SR-IOV, and vendor-specific GPUIOV capability fields.
- EPF0 GPUIOV fields: VSEC header, SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE and HVVM mailbox events, reset control, HVVM mailbox words, context state, total framebuffer sizing, offset controls, per-VF framebuffer allocation for VF0-VF15, and UVD/VCE/GFX scheduler data words.
- EPF1 standard PCI configuration fields: vendor/device IDs, command/status, revision/class codes, cache/latency/header/BIST, BAR1-BAR6, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant/max latency, vendor capability, and PCI power-management fields.
- EPF1 PCIe capability fields: PCIe capability header, device capability/control/status, link capability/control/status, second-generation device/link/slot capability/control/status registers, MSI/MSI-X message controls, virtual-channel capability/resource controls, device serial number, advanced error reporting status/mask/severity/control, header logs, TLP prefix logs, enhanced BAR controls, power budget, DPA, secondary PCIe/link equalization, ACS, ATS, page request, PASID, TPH, multicast, LTR, ARI, SR-IOV, and GPUIOV VSEC/mailbox fields.

Consumers use these definitions directly in bitwise operations or indirectly through AMDGPU register helpers such as `REG_SET_FIELD()`, `REG_GET_FIELD()`, and SOC15 MMIO access wrappers. Register address macros are not defined here; they are supplied by the companion NBIO 6.1 offset/SMN headers.

## Control Flow

There is no runtime control flow in this chunk. Its practical flow is compile-time substitution:

1. AMDGPU or power-management code includes the NBIO 6.1 address/header files plus this shift/mask header.
2. Runtime code reads, constructs, or modifies a 16-bit or 32-bit PCIe/NBIO register value.
3. Shared register helpers combine a field value with this chunk's shift and mask constants.
4. The value is written to hardware, or a read value is decoded for PCIe capability, virtualization, error-reporting, mailbox, interrupt, or resource-management handling.

The file order follows generated hardware register layout rather than executable logic. Many sections repeat the same field pattern across endpoint functions, lanes, virtual functions, capability blocks, or scheduler data words.

## State And Invariants

- This chunk defines no mutable software state. It encodes hardware ABI bit positions as preprocessor integer literals.
- Each mask/shift pair must match the same hardware field. A wrong literal compiles normally but can misprogram PCIe configuration, virtualization, error reporting, power management, or mailbox state.
- The EPF0 and EPF1 macro prefixes are separate register namespaces. Similar field names under `BIF_CFG_DEV0_EPF0_0_...` and `BIF_CFG_DEV0_EPF1_0_...` must not be treated as aliases.
- Lane equalization fields repeat for lanes 0-15 and carry downstream/upstream TX preset and RX preset hint subfields. The lane number is part of the hardware slot identity.
- SR-IOV and GPUIOV groups model virtualization state: VF enable/count, VF BAR bases, migration array offsets, per-VF framebuffer allocation, VF mailbox acknowledgements, receive-valid bits, reset controls, and GFX/UVD/VCE scheduler words.
- Interrupt enable/status field families use parallel bit positions for GFX, UVD, VCE, and HVVM mailbox events. The header does not document whether status bits are read-only, write-one-to-clear, latched, or otherwise side-effecting.
- Full-width fields such as BAR addresses, MSI addresses/masks/pending bits, AER header logs, TLP prefix logs, mailbox words, scheduler words, and framebuffer sizes use `0xFFFFFFFFL` masks with shift `0x0`.

## Dependencies

- The rest of `nbio_6_1_sh_mask.h` provides the include guard, earlier EPF0 register fields, and later EPF1 fields that complete the partially visible mailbox register.
- Companion generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, and `nbio_6_1_default.h` provide register addresses, SMN addresses, and reset/default data. This chunk only defines field positions.
- Runtime users include NBIO and virtualization-related AMDGPU code that includes this header, for example `drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and the Vega10/Vega12 powerplay include aggregators.
- Shared AMDGPU/SOC15 access infrastructure supplies the normal use pattern: `RREG32*`, `WREG32*`, `SOC15_REG_OFFSET()`, `REG_SET_FIELD()`, `REG_GET_FIELD()`, and related helpers.
- Full semantic contracts for field values, access permissions, reset behavior, side effects, and programming order are not present in this header and must come from generated metadata, hardware documentation, or established driver code.

## Risks

- Manual edits are high risk because this is generated hardware ABI data. Small mask or shift changes can silently affect PCIe capability advertisement, interrupt routing, AER handling, ATS/PASID/page-request behavior, SR-IOV setup, GPUIOV scheduling, or host/VF mailbox handshakes.
- The chunk begins after the BAR5 control comment and ends mid-way through the EPF1 GPUIOV mailbox `DW1` masks. Boundary-aware tooling is needed when validating complete register blocks.
- Field names can look generic across EPF0 and EPF1, but the endpoint-function prefix matters. Reusing an EPF0 field with an EPF1 register address, or vice versa, would not be caught by the C preprocessor.
- Capability-list fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` describe PCIe extended capability chaining. Incorrect values can break discovery by system software or firmware.
- Side-effect and access semantics are invisible here. Interrupt status, reset control, mailbox valid/ack bits, error status bits, page-request status, SR-IOV controls, and AER logs may have latch, clear-on-write, privilege, or sequencing requirements outside the masks.
- Some fields encode counts, sizes, offsets, page sizes, BAR size selections, or VF strides. The bit width is visible, but the units, legal values, alignment, and host/firmware ownership rules are not.

## Unresolved Cross-Chunk References

- Lines before 2433 are needed for the preceding EPF0 BAR capability/control sequence, including the `BIF_CFG_DEV0_EPF0_0_PCIE_BAR5_CNTL` comment and earlier BAR1-BAR5 capability definitions.
- Lines after 4882 are needed to complete `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`; this chunk contains all VF0-VF15 `TRN_ACK`/`RCV_VALID` shifts but only masks through `VF2_TRN_ACK`.
- Register address definitions are outside this chunk, so this report cannot map each field to an MMIO/SMN/config-space offset.
- Valid enumerations, reset values, write ordering, and read/write/clear semantics for PCIe capabilities, SR-IOV, GPUIOV, AER, mailbox, and scheduler fields require external hardware metadata or downstream driver consumers.
- Direct runtime use of many long `BIF_CFG_DEV0_EPF*` PCIe config macros is not visible from this chunk alone; some definitions may exist for generated-header completeness or firmware/hypervisor paths rather than obvious local C references.


### chunk_d10f2ba47600_0003 lines 4883-7316

# Chunk Research: chunk_d10f2ba47600_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 4883-7316

## Scope and Role

This chunk is a generated AMD NBIO 6.1 shift/mask header segment. It contains preprocessor `#define` constants only: there are no functions, structs, enums, local variables, executable statements, or include directives in the requested range.

The visible API is a large set of globally named bitfield macros for NBIF/BIF PCI configuration registers. Within this line range there are 2,127 `#define` lines: 1,053 `__SHIFT` macros and 1,074 `_MASK` macros, grouped under 299 register comments. These macros describe how to extract, compose, or update bitfields in register values whose offsets live in companion generated offset headers.

## Visible APIs and Register Surface

- Lines 4883-5094 cover the tail and continuation of `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` masks. The chunk starts inside `HVVM_MBOX_DW1`, showing VF2-VF15 transmit-acknowledge and receive-valid mask bits. It then defines `HVVM_MBOX_DW2` PF handshake bits, GPUIOV context sizing/location/offset fields, total frame-buffer available/consumed fields, scheduler-offset fields, per-VF0 through per-VF15 frame-buffer size/offset fields, and raw scheduler dword masks for UVD, VCE, and GFX scheduler data dwords 0-8.
- Lines 5097-6183 define the complete `nbio_nbif_bif_cfg_dev0_swds_bifcfgdecp` address block's shift/mask API under the `BIF_CFG_DEV0_SWDS0_*` prefix. This is a switch/downstream-port-like PCIe configuration-space view with standard PCI header fields, bridge bus/window fields, interrupt bridge control, power-management capability fields, PCIe capability fields, device/link/slot capability-control-status groups, MSI fields, subsystem ID capability fields, vendor-specific capabilities, virtual-channel capabilities/resources, device serial number, AER fields, header/TLP-prefix logs, secondary PCIe capability fields, per-lane equalization controls for lanes 0-15, and ACS capability/control fields.
- Lines 6185-6836 define the complete `nbio_nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block under `BIF_CFG_DEV0_EPF0_VF0_0_*`. This virtual-function config-space view includes vendor/device IDs, command/status, class/header/BIST fields, six BARs, adapter/ROM/capability/interrupt fields, PCIe capability fields, device/link capability-control-status pairs, MSI and MSI-X fields, vendor-specific capability fields, AER status/mask/severity/logging fields, ATS capability/control fields, and ARI capability/control fields.
- Lines 6839-7316 begin the `nbio_nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp` block under `BIF_CFG_DEV0_EPF0_VF1_0_*`. The visible portion mirrors the VF0 layout from IDs through MSI/MSI-X, vendor-specific fields, the AER enhanced capability header, and complete uncorrectable error status masks. It ends inside the `PCIE_UNCORR_ERR_MASK` shift definitions after `CPL_ABORT_ERR_MASK__SHIFT`.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated declaration order, separated by register-name comments and `addressBlock` comments.

The implicit use flow is compile-time constant selection. Driver code includes this header, reads or constructs a register value from an address/index macro in a matching offset header, then applies these `__SHIFT` and `_MASK` constants to isolate or update bitfields. Typical operations are `field = (value & FIELD_MASK) >> FIELD__SHIFT` and read-modify-write sequences that clear `FIELD_MASK` and OR in a shifted value.

## State and Data Model

- The chunk models hardware register bit layouts, not software-owned mutable state.
- Every macro has global preprocessor scope. Register identity is encoded into the macro name, while the final name component encodes the field and whether the constant is a shift or mask.
- GPUIOV state modeled here includes mailbox-valid/acknowledge state for PF/VF communication, context table sizing/location, total frame-buffer accounting, per-VF frame-buffer size/offset allocations, and scheduler payload dwords for UVD, VCE, and GFX scheduler contexts.
- `BIF_CFG_DEV0_SWDS0_*` models a PCIe downstream/switch configuration surface: bridge command/status, bus numbering, IO/memory/prefetch windows, device/link/slot control, MSI, VC resources, AER, link equalization, and ACS policy bits.
- `BIF_CFG_DEV0_EPF0_VF0_0_*` and `BIF_CFG_DEV0_EPF0_VF1_0_*` model SR-IOV virtual-function PCI config-space bit layouts. The VF0 block is complete in this chunk; the VF1 block is partial and continues beyond the requested range.
- PCI configuration fields of 8, 16, and 32 bits are represented as masks over the containing register value. Many fields are one-bit enables/statuses, while others are multi-bit encodings such as class codes, BAR address bits, max payload/request sizes, link speed/width, MSI vector counts, MSI-X table offsets, AER masks, and ARI function group fields.
- Full-register payload fields use a shift of `0x0` and mask `0xFFFFFFFFL`, for example GPUIOV scheduler dwords, scratch/vendor-specific fields, AER header logs, and TLP prefix logs.

## Dependencies

- Correct use depends on companion generated offset/address headers for NBIO 6.1. This file describes bit positions only; it does not provide register addresses.
- Consumers depend on AMDGPU/NBIO register access helpers that choose the correct access path for PCI config space, NBIF, endpoint-function, virtual-function, or downstream-port registers.
- The surrounding AMDGPU driver code supplies sequencing for mailbox handshakes, frame-buffer partitioning, scheduler context setup, PCIe link configuration, MSI/MSI-X programming, AER status handling, ATS/ARI programming, ACS policy, and lane equalization.
- PCI/PCIe architectural definitions are implicit dependencies. The names map closely to standard PCI command/status, PCIe capability, MSI/MSI-X, AER, VC, ACS, ATS, and ARI fields, but this generated header does not document access width, reset values, read/write permissions, write-one-to-clear behavior, or side effects.
- The file-level include guard, license, and adjacent generated blocks are outside the local semantic scope of this chunk.

## Risks and Invariants

- Boundary risk: line 4883 starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1`, so the matching register comment, shift definitions, and VF0-VF2 leading fields are in the previous chunk.
- Boundary risk: line 7316 ends in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`; remaining shift definitions, all mask definitions for that register, and later VF1 AER/capability groups are in the next chunk.
- Shift/mask constants must be used as pairs from the same field. Mixing a `VF0` shift with a `VF1` mask, or a SWDS0 field with an EPF0 VF field, can compile cleanly while targeting the wrong bits.
- Several field names imply side effects when written through their actual registers, especially mailbox acknowledge/valid bits, PCI command enables, MSI/MSI-X enables and masks, AER status bits, ATS/ARI controls, VC resource controls, ACS controls, and link/equalization controls. This header does not encode those semantics.
- Repetition is a key invariant. GPUIOV VF0-VF15 frame-buffer fields all use size at bits 15:0 and offset at bits 31:16. UVD/VCE/GFX scheduler dwords all expose full 32-bit payload masks. VF0 and VF1 config-space fields are highly parallel, with identical field positions in the visible shared groups.
- PCI capability fields intentionally pack multiple subfields into the same 16-bit or 32-bit register. Scripts should not treat adjacent masks sharing a register prefix as independent storage locations without preserving field widths and shifts.
- Numeric masks use `L` suffixes. Consumers or generators that reinterpret them in narrower signed types risk truncation or sign-related warnings for high-bit masks such as `0x80000000L`.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `HVVM_MBOX_DW1`, including its register comment and the initial VF/PF shift and mask fields that precede line 4883.
- The next chunk is needed to complete `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` and the rest of the VF1 config-space shift/mask definitions.
- Earlier and later chunks are needed to verify whether EPF0 VF2-VF15 blocks repeat the same VF0/VF1 field layout and to compare EPF1 GPUIOV fields against their offset/address definitions.
- Matching NBIO 6.1 offset headers are required to bind these bit layouts to register addresses or register indices.
- Runtime AMDGPU call sites are required to resolve access widths, sequencing, side effects, polling requirements, and which of these fields are actively used on supported ASICs.


### chunk_d3e885a2d002_0004 lines 7317-9753

# Chunk Research: chunk_d3e885a2d002_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 7317-9753

## Scope

This chunk is a generated-style slice of the AMD NBIO 6.1 register shift/mask header. It exports C preprocessor constants for PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_*`, mainly virtual-function config blocks for `VF2`, `VF3`, `VF4`, and the beginning of `VF5`, plus the tail of `VF1`.

There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range. The visible API surface is 2,137 `#define` constants: 1,066 `__SHIFT` definitions and 1,071 mask definitions. Most registers have a paired set of field shift and field mask macros; the mismatch is from chunk boundaries and mask names that themselves include `MASK`, such as `*_ERR_MASK__*_MASK_MASK`.

The range begins in the middle of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` and ends in the middle of `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2`.

## APIs And Data Defined

The exported API is the macro naming convention:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a field.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- For registers whose names or fields include `MASK`, generated names can contain doubled wording such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`.

Visible register groups:

- Tail of `VF1` advanced error reporting: uncorrectable error mask fields, uncorrectable severity, correctable status/mask, AER capability/control, TLP header logs, TLP prefix logs, ATS enhanced capability/cap/control, and ARI enhanced capability/cap/control.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf2_bifcfgdecp`: PCI config ID/class/header/BIST/BAR/ROM/capability fields, PCIe capability and device/link controls, MSI/MSI-X, vendor-specific capability, AER, ATS, and ARI fields for `VF2`.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf3_bifcfgdecp`: the same generated PCIe VF register families for `VF3`.
- Complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp`: the same generated PCIe VF register families for `VF4`.
- Start of `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp`: standard PCI config and PCIe capability fields through most of `DEVICE_CNTL2`; later `VF5` registers are outside this chunk.

Major fields covered include command/status enables, interrupt status, BAR apertures, PCIe link capabilities/control/status, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, MSI/MSI-X table/PBA fields, vendor-specific headers/scratch registers, AER uncorrectable/correctable error status/masks/severity, ECRC and multi-header logging controls, ATS invalidate and ATC enable, and ARI function group controls.

## Control Flow

There is no runtime control flow and no preprocessor branching in this chunk. The ordering is generated register-map order:

1. Finish the visible tail of the `VF1` PCIe AER/ATS/ARI block.
2. Define the complete `VF2` config-decode block.
3. Define the complete `VF3` config-decode block.
4. Define the complete `VF4` config-decode block.
5. Start the `VF5` config-decode block and stop during `DEVICE_CNTL2`.

Runtime behavior lives in consumers that include this header, combine these masks with matching register offsets, and call AMDGPU register access helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read hardware, write hardware, allocate memory, mutate driver state, or take locks.

The constants indirectly affect hardware state when consumers use them to extract, compose, or update NBIO PCIe configuration registers. Incorrect values in this range would affect VF PCIe configuration, including device command/status reporting, BAR decoding, link configuration and status interpretation, MSI/MSI-X setup, advanced error reporting, ATS, ARI, completion timeout policy, atomic operation policy, ID-based ordering, LTR, and OBFF.

The default reset values for some matching registers are defined elsewhere, for example `nbio_6_1_default.h`; this chunk only defines bit positions and masks.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the matching `cfgBIF_CFG_DEV0_EPF0_*` register offsets used with these field masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` provides generated default values for corresponding NBIO 6.1 registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c` includes this header and is the primary NBIO 6.1 implementation consumer.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` includes this header for SR-IOV/MxGPU-related ASIC initialization paths.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` and `vega12_inc.h` include the NBIO 6.1 offset/default/sh_mask bundle for power-management code paths.
- AMDGPU register helper macros and PCIe/NBIO programming code depend on these constants being synchronized with the offset header, default header, and hardware register database.

## Risks And Invariants

- Boundary risk: line 7317 starts after the beginning of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK`, so the first visible register is missing earlier shift definitions and context from the previous chunk.
- Boundary risk: line 9753 stops before `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2__END_END_TLP_PREFIX_BLOCKING_MASK` at line 9754 and before all later `VF5` status/link/MSI/AER/ATS/ARI groups.
- The generated pairing between each `__SHIFT` and mask macro is an invariant. Consumers usually shift values by `__SHIFT` and mask with the paired `_MASK`; a mismatched pair can silently corrupt field extraction or writes.
- Many fields are repeated verbatim across `VF2`, `VF3`, `VF4`, and `VF5`. Instance-number errors are easy to miss because only the `VF<n>` token changes while bit positions often remain identical.
- AER fields include write-sensitive error status, mask, and severity surfaces. Incorrect masks could hide fatal/nonfatal errors, misclassify errors, or clear/report the wrong PCIe condition.
- Control fields such as `INITIATE_FLR`, `ARI_FORWARDING_EN`, `ATOMICOP_REQUEST_EN`, `ATOMICOP_EGRESS_BLOCKING`, `IDO_REQUEST_ENABLE`, `IDO_COMPLETION_ENABLE`, `LTR_EN`, and `OBFF_EN` represent real PCIe behavior changes when written by consumers.
- This header uses a global macro namespace. Including mismatched ASIC-generation NBIO headers in the same translation unit risks duplicate macro definitions or using masks from the wrong hardware generation.
- Generated register metadata must stay aligned with silicon documentation. Local source review can verify structure and naming, but not prove every bit position is correct for the ASIC.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV0_EPF0_VF1_0_PCIE_UNCORR_ERR_MASK` is before this range, including earlier fields such as DLP, surprise-down, poisoned TLP, flow-control, and completion-error entries.
- The file-level license, include guard, earlier NBIO register families, and earlier virtual-function blocks are outside this chunk.
- The remainder of `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2` follows immediately after this chunk, and `VF5` continues with device status, link capability/control/status, MSI/MSI-X, vendor-specific, AER, ATS, and ARI fields.
- Later chunks likely continue additional VF config blocks after `VF5`; this chunk alone cannot establish the full VF count or whether later instances diverge.
- Actual register access sequencing, locking, polling, and SR-IOV policy are not present in this macro-only slice and must be resolved in consumers such as `nbio_v6_1.c`, `mxgpu_ai.c`, powerplay code, and the matching offset/default headers.


### chunk_eb5e6580cee2_0005 lines 9754-12203

# Chunk Research: chunk_eb5e6580cee2_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 9754-12203

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header segment. It contains C preprocessor constants only: 2,130 `#define` lines, balanced as 1,065 `__SHIFT` macros and 1,065 `_MASK` macros, plus register/address-block comments. There are no functions, structs, enums, runtime branches, loops, storage objects, or direct MMIO accesses in this range.

The macro namespace describes BIF PCI configuration-space fields for SR-IOV virtual functions using names of the form `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`.

The range starts at the final visible mask for `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2`, covers the rest of VF5, complete generated blocks for VF6, VF7, and VF8, then begins VF9 through `BIF_CFG_DEV0_EPF0_VF9_0_PCIE_CAP`. It ends after the `PCIE_CAP` masks, before VF9's later device/link capability fields.

## APIs And Register Blocks

### VF5 Tail

Lines 9754-10100 finish the visible `VF5_0` block:

- `DEVICE_CNTL2` tail: only `END_END_TLP_PREFIX_BLOCKING_MASK` is inside this range; the comment, shifts, and earlier masks are in the previous chunk.
- PCIe Gen2 status and link controls: `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status registers.
- MSI/MSI-X capability fields: capability-list headers, MSI enable/multiple-message/64-bit/per-vector-mask fields, message address/data registers, mask/pending registers, MSI-X table size, function mask, enable bit, table pointer, and PBA pointer.
- Vendor-specific extended capability fields: enhanced-capability header, vendor-specific header, and two full-width scratch registers.
- Advanced Error Reporting fields: AER enhanced-capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ATS and ARI extended capabilities: capability-list headers, ATS queue depth/page-aligned/global-invalidate support, ATS control `STU` and `ATC_ENABLE`, ARI capability bits, ARI next-function number, and ARI control/function-group fields.

### VF6, VF7, And VF8 Complete Blocks

Lines 10109-12066 define complete repeated virtual-function blocks under these address-block comments:

- `nbio_nbif_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `nbio_nbif_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `nbio_nbif_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

Each block exports the same register-field API:

- Basic PCI configuration header: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- Interrupt capability registers: MSI and MSI-X list/control, MSI message address/data/mask/pending registers for 32-bit and 64-bit layouts, MSI-X table pointer, and MSI-X PBA pointer.
- Vendor-specific and AER registers: vendor-specific enhanced capability, vendor-specific header/scratch registers, AER capability header, uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, and TLP prefix logs.
- Translation and function-routing registers: ATS capability/control and ARI capability/control.

The repeated VF6/VF7/VF8 layouts are structurally identical in this chunk; only the `VF6`, `VF7`, or `VF8` namespace changes.

### VF9 Start

Lines 12071-12203 begin the next address block, `nbio_nbif_bif_cfg_dev0_epf0_vf9_bifcfgdecp`. The visible portion includes:

- Basic identity and PCI header fields from `VENDOR_ID` through `INTERRUPT_PIN`.
- PCI command/status fields for I/O, memory, bus mastering, SERR, interrupt disable, capability-list presence, target/master aborts, system error, and parity reporting.
- BAR-style full-width base address fields `BASE_ADDR_1` through `BASE_ADDR_6`, ROM base address, subsystem adapter ID fields, and capability pointer.
- The PCIe capability-list header and `PCIE_CAP` fields: version, device type, slot implemented, and interrupt message number.

VF9 continues after this chunk with `DEVICE_CAP` and later PCIe capability, MSI/MSI-X, AER, ATS, and ARI fields.

## Control Flow

There is no executable control flow in this header chunk. The practical flow is compile-time token expansion:

1. An AMDGPU/NBIO implementation includes `nbio_6_1_sh_mask.h` together with the matching offset/default headers.
2. Register helper macros or hand-written code choose a generated register name such as `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_ATS_CNTL`.
3. Token-pasted field helpers resolve the corresponding `__SHIFT` and `_MASK` constants from this file.
4. Runtime code uses those constants to compose, update, or decode hardware register bitfields while performing PCI config/NBIO register access elsewhere.

The ordering in this chunk follows hardware register-map order, not software execution order. It models PCI configuration header space, PCIe capabilities, MSI/MSI-X, vendor-specific capability space, Advanced Error Reporting, ATS, and ARI as repeated per-VF register families.

## State Represented

The macros are immutable compile-time constants. The mutable state they describe lives in NBIO/BIF hardware registers:

- PCI configuration state: vendor/device IDs, command enables, interrupt disable, class and revision bytes, header type, BIST, BARs, ROM BAR, subsystem IDs, capability pointer, and interrupt routing bytes.
- PCI/PCIe status state: legacy PCI error bits, interrupt status, PCIe device error status, pending transactions, current link speed/width, link training, data-link active, bandwidth-management status, equalization phases, and link equalization request.
- PCIe capability/control state: max payload/read request sizes, relaxed ordering, extended tag, no-snoop, FLR initiation, completion timeout configuration, ARI forwarding, atomic-op controls, ID-based ordering, LTR, OBFF, TLP prefix blocking, link retraining/compliance, common clock, and deemphasis settings.
- Interrupt state: MSI enablement, multiple-message capability/enable, 64-bit support, per-vector masking capability, message address/data, mask and pending bits, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Error-reporting state: AER uncorrectable status/mask/severity, correctable status/mask, first-error pointer, ECRC generation/check capability and enables, multiple-header recording controls, header log words, and TLP prefix log words.
- Translation and function-routing state: ATS invalidate queue depth, page-aligned requests, global invalidate support, ATS STU, ATC enable, ARI next-function number, ARI MFVC/ACS function-group capabilities, enables, and selected function group.

## Dependencies And Integration

- The actual register offsets are outside this chunk and are supplied by `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`. Default reset values are supplied by `nbio_6_1_default.h`.
- Direct include users visible in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega power-management aggregate headers such as `vega10_inc.h` and `vega12_inc.h`.
- Runtime behavior depends on AMDGPU register helpers and PCI/NBIO access paths; this header only provides numeric field positions and masks.
- The VF blocks must stay synchronized across the offset, shift/mask, and default headers. For example, `cfgBIF_CFG_DEV0_EPF0_VF6_0_DEVICE_CNTL` and `cfgBIF_CFG_DEV0_EPF0_VF8_0_PCIE_ATS_CNTL` offsets exist in the companion offset header, while this chunk provides their bitfield layout.
- Similar-looking VF field families exist in other NBIO generation headers, but these values are the NBIO 6.1 hardware contract and should not be substituted with another ASIC generation's macros.

## Risks And Invariants

- Numeric fidelity is the main invariant. An incorrect shift or mask can compile cleanly while reading, clearing, or programming the wrong hardware bit.
- Shift/mask pairs must remain aligned by exact register and field names. Some generated names intentionally produce doubled words such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` or `MSIX_MSG_CNTL__MSIX_FUNC_MASK_MASK`; tooling must preserve them.
- The chunk starts and ends on register-family boundaries that are incomplete for VF5 and VF9. Whole-register or whole-VF validation must include adjacent chunks.
- Many fields are status, enable, clear, mask, severity, or control bits with hardware semantics not represented here, such as sticky status, write-one-to-clear, self-clearing controls, or sequencing requirements.
- Full-width and high-bit masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L` should be handled as unsigned 32-bit register values by consumers.
- PCIe AER, MSI/MSI-X, ATS, ARI, FLR, atomic-operation, and link-control fields can affect interrupt delivery, DMA translation, virtual-function isolation, and link stability. Incorrect use can cause device or virtualization failures that are not caught by C type checking.
- The repeated VF6/VF7/VF8 blocks are copy/generation sensitive. Drift in one VF namespace could affect only one virtual function and be difficult to detect in generic SR-IOV paths.

## Unresolved Cross-Chunk References

- The previous chunk contains the `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CNTL2` comment, all of its shift definitions, and the earlier masks. This range includes only its final `END_END_TLP_PREFIX_BLOCKING_MASK`.
- The previous chunk also contains VF5's basic PCI header, PCIe capability, device/link control, and `DEVICE_CAP2` definitions needed for a complete VF5 block.
- The next chunk contains the continuation of VF9 beginning with `BIF_CFG_DEV0_EPF0_VF9_0_DEVICE_CAP` and the rest of VF9's PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI registers.
- Cross-file validation against `nbio_6_1_offset.h` and `nbio_6_1_default.h` is outside this line range.
- Runtime access ordering, side effects, and SR-IOV policy decisions must be resolved in AMDGPU/NBIO implementation files that include this header.


### chunk_ba5983d5303f_0006 lines 12204-14629

# Chunk Research: chunk_ba5983d5303f_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 12204-14629

## Scope

This chunk is a generated AMD NBIO 6.1 ASIC register bitfield-mask header slice. It contains preprocessor constants only: no functions, structs, runtime branches, storage definitions, or executable code. The exported API surface is a dense set of `#define` names that describe field shifts and masks for PCI configuration-space registers belonging to `BIF_CFG_DEV0_EPF0` virtual functions.

The visible line range contains 2,137 macro definitions: 1,068 `__SHIFT` constants and 1,069 mask constants. The prefix distribution is:

- `BIF_CFG_DEV0_EPF0_VF9_0`: 465 definitions, starting mid-register from the previous chunk and continuing through the end of VF9 PCIe/ATS/ARI capability masks.
- `BIF_CFG_DEV0_EPF0_VF10_0`: 572 definitions, covering the full VF10 block.
- `BIF_CFG_DEV0_EPF0_VF11_0`: 572 definitions, covering the full VF11 block.
- `BIF_CFG_DEV0_EPF0_VF12_0`: 528 definitions, covering the beginning and most of VF12 through `PCIE_HDR_LOG2`.

## APIs And Exports

The chunk exports C preprocessor constants following the local generated naming scheme:

- Register field shift: `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- Register field mask: `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

For consumers, these macros provide register-field metadata used by AMDGPU/NBIO code and generated register helpers to extract or compose bitfields. The constants are not guarded per field in this slice; they rely on the enclosing header guard and include discipline outside the chunk.

Visible register families include:

- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and placeholder slot capability/control/status 2 registers.
- MSI and MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO`, `MSI_MSG_ADDR_HI`, `MSI_MSG_DATA`, `MSI_MASK`, 64-bit MSI data/mask/pending aliases, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific PCIe extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, and header/TLP-prefix log registers.
- ATS and ARI fields for VF9-VF11: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`. VF12 begins later capability coverage but this chunk ends before its ATS/ARI region.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is generated declaration order:

1. The chunk starts inside the VF9 PCIe capability definition with `BIF_CFG_DEV0_EPF0_VF9_0_PCIE_CAP__INT_MESSAGE_NUM_MASK`.
2. It completes the remaining VF9 PCIe capability, device, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field constants.
3. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf10_bifcfgdecp` address block and emits a complete VF10 register-field set.
4. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf11_bifcfgdecp` address block and emits a complete VF11 register-field set.
5. It starts the `nbio_nbif_bif_cfg_dev0_epf0_vf12_bifcfgdecp` address block and emits VF12 register fields through `PCIE_HDR_LOG2`.

Ordering matters for human review and generated-header consistency, but C preprocessing does not impose runtime dependencies between these macros.

## State And Data Model

This chunk models hardware register layouts, not mutable program state. Each macro encodes one of:

- A bit offset, for example shift `0x0`, `0x4`, `0x10`, or `0x1c`.
- A bit mask, usually expressed as a hexadecimal literal with `L` suffix.

The data model is repeated per virtual function. VF10 and VF11 appear complete and structurally identical in this slice. VF9 is partial because its earlier PCI config header and beginning of `PCIE_CAP` are in the previous chunk. VF12 is partial because later AER log, ATS, and ARI definitions continue in the next chunk.

The constants reflect PCI/PCIe semantics:

- `COMMAND` and `STATUS` expose enable/status bits such as IO space, memory space, bus mastering, parity errors, capability-list presence, and interrupt status.
- `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS` cover payload/read-request sizing, error enables, FLR, relaxed ordering, no-snoop, and pending transaction bits.
- `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS` cover link speed, width, power management, retraining, link disable, clock settings, bandwidth notification, and active/training state.
- `DEVICE_CAP2` and `DEVICE_CNTL2` cover completion-timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, and TLP prefix blocking.
- MSI/MSI-X fields encode message control, address/data, masks, pending bits, table size/BIR/offset, and PBA BIR/offset.
- AER fields encode uncorrectable/correctable error status, masks, severities, ECRC capability/control, first-error pointer, multi-header recording, and header/TLP-prefix logs.

## Dependencies

The chunk has no local include dependencies and defines no symbols requiring linker support. It depends on external conventions:

- The enclosing header guard, file-level license/comments, and any surrounding generated metadata outside the chunk.
- Register address headers or offset headers that pair these `_SHIFT` and `_MASK` constants with actual register addresses. This file slice exposes masks only; it does not reveal register offsets.
- AMDGPU/NBIO helper macros elsewhere that likely combine masks and shifts to read, write, or update fields.
- Generated register naming stability. Consumers may refer to exact macro spellings, so prefix or field-name changes are source-breaking even though the values are simple constants.

## Risks

- Boundary risk: the first visible line is a mask for `VF9_0_PCIE_CAP` whose comment and shift definitions are immediately before the chunk. Any merged report must connect this line back to the prior chunk.
- Boundary risk: the chunk ends after `VF12_0_PCIE_HDR_LOG2` and before `VF12_0_PCIE_HDR_LOG3`, TLP prefix logs, ATS, and ARI fields. VF12 is not complete from this chunk alone.
- Generated duplication risk: VF10 and VF11 have near-identical layouts, and VF12 appears to follow the same pattern. Manual edits would be error-prone because a one-bit mismatch across copied VF blocks could silently corrupt register access.
- Macro naming risk: several mask names intentionally contain repeated words, such as `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register is itself named `*_MASK` and the generated field suffix adds `_MASK`. Consumers must use exact generated names rather than trying to normalize them.
- Width risk: masks use both 16-bit-looking and 32-bit-looking literals with an `L` suffix. Code that stores them in too-narrow temporary types could truncate fields such as BARs, AER status, MSI-X table offsets, or full header-log values.
- Semantic risk: write-one-to-clear, read-only, or hardware side-effect behavior is not represented by these macros. The header only states bit positions; safe access rules must come from register documentation and driver code.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of VF9 and the `VF9_0_PCIE_CAP` field shifts/masks preceding `INT_MESSAGE_NUM_MASK`, plus all earlier VF9 PCI config header definitions before `DEVICE_CAP`.
- Next chunk: needed for the remainder of VF12 after `PCIE_HDR_LOG2`, including at least `PCIE_HDR_LOG3`, TLP prefix log registers, ATS capability/control fields, and ARI capability/control fields if VF12 mirrors VF9-VF11.
- Whole-file context: needed to identify the enclosing include guard, generated source/version metadata, companion register-offset headers, and whether later VF blocks continue beyond VF12.


### chunk_b7a96b8fd47f_0007 lines 14630-17132

# Chunk Research: chunk_b7a96b8fd47f_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 14630-17132

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants only: 2,124 `#define` lines, organized as 1,062 `__SHIFT` macros and 1,062 matching `_MASK` macros. There are no functions, structs, enums, variables, conditionals, includes, or executable statements in this range.

The slice starts at the `BIF_CFG_DEV0_EPF0_VF12_0_PCIE_HDR_LOG3` register-field block, after earlier VF12 Advanced Error Reporting fields. It then covers complete PCI/PCIe configuration-space field definitions for virtual functions VF13, VF14, and VF15, followed by BIF system/PF aperture fields, SYSHUB indirect fields, RCC strap fields, RCC endpoint fields, and the beginning of downstream-port RCC/PCIe fields. It ends after `PCIE_LC_SPEED_CNTL` in `nbio_nbif_rcc_dwnp_dev0_BIFDEC1`; later downstream `PCIE_LC_CNTL2`, strap, LTR, and RCC PF blocks continue after this chunk.

## APIs And Data Defined

The exported surface is a set of globally visible preprocessor symbols for hardware bitfield packing and extraction:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register position.

Major address blocks and register families:

- Tail of `BIF_CFG_DEV0_EPF0_VF12_0`: AER header log/prefix log fields plus ATS and ARI enhanced capability fields.
- Complete `nbio_nbif_bif_cfg_dev0_epf0_vf13_bifcfgdecp`, `vf14`, and `vf15` blocks: standard PCI config fields, PCIe capability fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER status/mask/severity/header-log fields, TLP prefix logs, ATS controls, and ARI controls.
- `nbio_nbif_bif_bx_pf_SYSPFVFDEC[0..767]`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` fields for PF/VF MMIO aperture indexing.
- `nbio_nbif_bif_bx_pf_SYSDEC[0..767]`: SYSHUB/PCIE indirect index/data fields, SBIOS and BIOS scratch registers, BIF RLC/VCE/UVD interrupt controls, and GFX MMIO register CAM address/remap/control/completion fields.
- `nbio_nbif_syshub_mmreg_ind_syshubdec[32..39]`: direct `SYSHUB_INDEX` and `SYSHUB_DATA` indirect-access fields.
- `nbio_nbif_rcc_strap_BIFDEC1[13440..14975]`: PX-capable strap and Dev0/EPF0 strap fields for function enable, device ID, revision, D1/D2 support, and legacy device type.
- `nbio_nbif_rcc_ep_dev0_BIFDEC1[13440..14975]`: endpoint PCIe scratch/control/interrupt/status/RX/TX/LTR/DPA/PME/error/link-speed fields.
- `nbio_nbif_rcc_dwn_dev0_BIFDEC1[13440..14975]`: downstream PCIe reserved/scratch/control/config/RX/bus/cfg fields.
- `nbio_nbif_rcc_dwnp_dev0_BIFDEC1[13440..14975]`: downstream-port PCIe error, RX, and link-speed field definitions through the chunk end.

Representative field domains include PCI command/status bits, revision/class/header/BIST fields, BAR and ROM base address fields, subsystem IDs, capability linked-list pointers, PCIe device/link capabilities and controls, MSI/MSI-X table/PBA controls, AER uncorrectable/correctable status masks and severity selectors, ATS translation control, ARI function grouping, scratch registers, interrupt enables/status bits, CAM programming fields, LTR policy controls, DPA substates, requester ID composition, and error-reporting controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish the already-open VF12 PCIe AER/ATS/ARI capability region.
2. Emit three nearly identical complete virtual-function config blocks for VF13, VF14, and VF15.
3. Emit PF/VF system aperture, system decode, and SYSHUB indirect mask definitions.
4. Emit RCC strap and endpoint/downstream PCIe control mask definitions.
5. Stop inside the downstream-port RCC PCIe block.

Runtime behavior is entirely in consumers. Driver code includes this header, combines these field masks and shifts with companion register offset macros, and then uses AMDGPU/SOC15 register helpers to construct, update, read, or decode MMIO/config-space register values.

## State And Data Effects

This chunk declares no software storage and has no direct side effects. The macros describe hardware state surfaces that can be observed or modified by other code.

For VF13-VF15, the represented state is mostly virtual-function PCI/PCIe configuration state: command/status enables, BAR images, interrupt line/pin values, PCIe link/device negotiation state, MSI/MSI-X programming, AER error latches and masks, ATS enable/STU fields, and ARI grouping/next-function fields. The VF12 portion represents the tail of the same capability pattern.

For BIF/SYS/RCC blocks, the represented state includes indirect register-window selectors/data, BIOS scratch values, BIF interrupt routing for RLC/VCE/UVD command/hang/VM-busy events, GFX MMIO CAM remap entries, strap-derived device/function capabilities, endpoint/downstream error policy, FLR/PMI/config decode controls, LTR/DPA/PME power-management controls, requester-ID fields, and PCIe link-speed enable straps.

Many fields are status, interrupt, error, or control bits. The header records only bit placement; it does not encode access type, reset value, write-one-to-clear behavior, sticky/latch behavior, privilege requirements, or required ordering around hardware programming.

## Dependencies

Visible and inferred dependencies:

- C preprocessor support for the `#define` macros.
- Companion NBIO 6.1 offset/address headers that define the registers corresponding to these shift/mask names. This chunk provides field layout only, not register offsets.
- AMDGPU/NBIO register access helpers that apply masks and shifts consistently.
- PCI/PCIe capability semantics for command/status, MSI/MSI-X, AER, ATS, ARI, LTR, DPA, PME, requester ID, and link control fields.
- The external hardware register database that generated `nbio_6_1_sh_mask.h`; this local slice has no independent validation for field widths, legal values, or access policy.

The file-level include guard and any higher-level generated metadata are outside this line range.

## Risks And Invariants

- Boundary incompleteness: the chunk begins at `BIF_CFG_DEV0_EPF0_VF12_0_PCIE_HDR_LOG3`, so earlier VF12 AER capability, uncorrectable/correctable status, masks, severity, and `PCIE_HDR_LOG0-2` fields are outside this report.
- Boundary incompleteness: the chunk ends after `PCIE_LC_SPEED_CNTL`; `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, `LTR_MSG_INFO_FROM_EP`, and later RCC PF blocks follow in the next chunk.
- Mask/shift pairs are a strict invariant. Consumers commonly assume each field has a matching `__SHIFT` and `_MASK` name with compatible width and position.
- VF13, VF14, and VF15 are highly repetitive. A generation error in only one VF block would compile cleanly but affect only that virtual function's PCIe config behavior.
- Several masks use high bits or full 32-bit masks such as `0x80000000L` and `0xFFFFFFFFL`. Consumer code should use unsigned-width-safe register operations to avoid signed `long` surprises.
- Status/error/interrupt fields are behaviorally sensitive. Misprogramming AER masks/severity, interrupt enables, FLR extension, LTR/DPA, or error-reporting disable bits can hide hardware faults, spuriously report faults, or alter PCIe recovery behavior.
- Generic register names such as `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, and `PCIE_LC_SPEED_CNTL` live in the global preprocessor namespace after inclusion. Mixing incompatible ASIC-family generated headers in one translation unit can create macro conflicts or wrong-field use.
- This header does not document reserved bits or legal enumerations. Writing a masked value that is syntactically well formed can still violate hardware programming requirements.

## Unresolved Cross-Chunk References

- Previous chunk: the start and most of the VF12 PCIe configuration block precede line 14630, including earlier AER status/mask/severity fields and `PCIE_HDR_LOG0-2`.
- Next chunk: the downstream-port RCC block continues after line 17132 with `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, `LTR_MSG_INFO_FROM_EP`, then RCC PF BIFPFVFDEC/BIFDEC fields.
- Whole-file context: the header guard, license/provenance comments, and final `#endif` are outside this chunk.
- Companion files: corresponding register offsets and base indices are not present in this `sh_mask` range and must be resolved from nearby NBIO 6.1 offset headers or generated register tables.
- Consumer behavior: exact call sites, programming sequences, locking, polling, and interrupt handling for these NBIO PCIe fields are outside the chunk and cannot be inferred from masks alone.


### chunk_1de12db4068f_0008 lines 17133-19673

# Chunk Research: chunk_1de12db4068f_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 17133-19673

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header slice. It contains only C preprocessor field-layout constants: `*_SHIFT` bit positions and `*_MASK` bit masks for NBIO, BIF, RCC, GDC, SYSHUB, SION, SHUB reset/RAS, and SWDS1 PCI configuration registers. There are no functions, structs, enums, inline helpers, executable statements, include directives, or preprocessor conditionals in the requested range.

The range starts in the tail of a PCIe/link/LTR region with `PCIE_LC_CNTL2`, `PCIEP_STRAP_MISC`, and `LTR_MSG_INFO_FROM_EP`. It then covers 12 visible generated address blocks:

- `nbio_nbif_rcc_pf_0_BIFPFVFDEC1[13440..14975]`
- `nbio_nbif_rcc_pf_0_BIFDEC1[13440..14975]`
- `nbio_nbif_bif_bx_pf_BIFDEC1[13440..14975]`
- `nbio_nbif_bif_bx_pf_BIFPFVFDEC1`
- `nbio_nbif_gdc_GDCDEC[14976..15487]`
- `nbio_nbif_rcc_pf_0_BIFDEC2`
- `nbio_nbif_gdc_GDCDEC`
- `nbio_nbif_syshub_mmreg_direct_syshubdirect`
- `nbio_nbif_nbif_sion_SIONDEC`
- `nbio_nbif_gdc_rst_GDCRST_DEC`
- `nbio_nbif_gdc_ras_gdc_ras_regblk`
- `nbio_nbif_bif_cfg_dev0_swds_bifcfgdecp`

Within this slice there are 1058 shift macros and 1055 mask macros across 392 register-name prefixes. The small mismatch is because the requested range ends before the final three `BIF_CFG_DEV0_SWDS1_LINK_CNTL` mask definitions that continue after line 19673.

## APIs And Data Defined

The public API is the macro naming contract used by AMDGPU register access code. For a register field `REG__FIELD`, consumers use `REG__FIELD__SHIFT` to place or extract values and `REG__FIELD_MASK` to preserve or isolate bits. The chunk does not provide addresses; those come from sibling offset headers and `mm...`/`reg...` macros.

The initial PCIe fields provide:

- `PCIE_LC_CNTL2__LC_LINK_BW_NOTIFICATION_DIS`, bit 27, for link bandwidth notification suppression.
- `PCIEP_STRAP_MISC__STRAP_MULTI_FUNC_EN`, bit 10, for multifunction strap state.
- `LTR_MSG_INFO_FROM_EP__LTR_MSG_INFO_FROM_EP`, full 32-bit LTR message payload.

The RCC/PF register families define fields for:

- SR-IOV and doorbell access status/control: `RCC_PF_0_0_RCC_ERR_LOG`, `RCC_PF_0_0_RCC_DOORBELL_APER_EN`, `RCC_PF_0_0_RCC_IOV_FUNC_IDENTIFIER`, and `RCC_ERR_INT_CNTL`.
- Configuration sizing and apertures: `RCC_PF_0_0_RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_F0_BASE`, `RCC_CONFIG_APER_SIZE`, `RCC_CONFIG_REG_APER_SIZE`, `RCC_XDMA_LO`, and `RCC_XDMA_HI`.
- PCIe/root-complex behavior: `RCC_BUS_CNTL`, `RCC_CONFIG_CNTL`, `RCC_VDM_SUPPORT`, peer register ranges, peer FB offsets, bus-number capture/list/update controls, requester-ID restore, LTR switch control, and arbitration.
- MSI-X vector table/PBA layout under `RCC_PF_0_GFXMSIX_VECT0_*` through `VECT2_*` and `RCC_PF_0_GFXMSIX_PBA`.

The BIF/BX register families define fields for:

- Global bus, VGA, PMI, INTx, ECRC, zero-byte-enable, and flush behavior in `BUS_CNTL`.
- Reset and config access control in `BX_RESET_EN`, `BX_RESET_CNTL`, and `MM_CFGREGS_CNTL`.
- Interrupt handling in `INTERRUPT_CNTL`, `INTERRUPT_CNTL2`, and doorbell interrupt controls.
- Clock request pad programming in `CLKREQB_PAD_CNTL`, plus per-pad variants `BIF_PERSTB_PAD_CNTL`, `BIF_PX_EN_PAD_CNTL`, `BIF_REFPADKIN_PAD_CNTL`, and `BIF_CLKREQB_PAD_CNTL`.
- Feature switches in `BIF_FEATURES_CONTROL_MISC`, including endpoint request/completion disables, atomic error interrupt disable, FLR pending checks, and self-ring GPA aperture checking.
- Doorbell setup in `BIF_DOORBELL_CNTL`, `BIF_DOORBELL_INT_CNTL`, global aperture lower/upper pairs, SDMA/IH/MMSCH doorbell ranges, and doorbell fence controls.
- BACO and power-related state in `BACO_CNTL`, `BIF_BACO_EXIT_TIME0`, `BIF_BACO_EXIT_TIMER1` through `TIMER4`, `MEM_TYPE_CNTL`, `SMU_BIF_VDDGFX_PWR_STATUS`, and `BIF_VDDGFX_*` lower/upper compare windows.
- HDP coherency and flush signaling in `REMAP_HDP_*`, `BIF_RB_*`, `BIF_BX_PF0_HDP_*`, `BIF_BX_PF0_GPU_HDP_FLUSH_REQ`, and `BIF_BX_PF0_GPU_HDP_FLUSH_DONE`.
- PF0 virtualization/mailbox state in `BIF_BX_PF0_BIF_BME_STATUS`, `BIF_BX_PF0_BIF_ATOMIC_ERR_LOG`, self-ring GPA aperture registers, transaction pending flags, transmit/receive mailbox dwords, mailbox control/int enable, and `BIF_BX_PF0_BIF_VMHV_MAILBOX`.

The GDC, SYSHUB, and SION families define fields for:

- GDC SDP port control, reserved registers, SHUB register filtering, doorbell range windows, and `S2A_MISC_CNTL` / `GDC1_S2A_MISC_CNTL`.
- SYSHUB deep-sleep and clock gating controls for SOCCLK and SHUBCLK, including per-HST and per-DMA client deep-sleep allow bits, timers, bgen bypass/immediate controls, MGCG modes, and clock-gating hysteresis fields.
- SYSHUB DMA/HST QoS and client controls across repeated `DMA_CLK0`, `DMA_CLK1`, and `HST_CLK0` switch/client registers. These expose FLR-on-reset, link-reset-on-reset, static QoS override, read/write weighted round-robin weights, and QoS min/max fields.
- SYSHUB transaction idle status for HST and DMA clients, a high-priority timer, scratch/mask registers, and NIC400 read/write issuing override bits.
- SION bandwidth/credit programming for clients `CL0` through `CL5`, with 64-bit values split into low/high 32-bit register pairs for read responses, write responses, requests, time slots, burst targets, and request/data/read-response/write-response pool credit allocation.
- `SION_CNTL_REG0` and `SION_CNTL_REG1`, which expose clock soft-override bits, cg_en fields, and clock-control selectors.

The SHUB reset and GDC RAS families define fields for:

- PF/VF FLR reset selection in `SHUB_PF_FLR_RST` and `SHUB_PF0_VF_FLR_RST`.
- GFX driver/VPU and link reset bits, hard/soft reset enable bits, SDP port reset, and reset timing/trail control.
- `GDC_RAS_LEAF0_CTRL` through `GDC_RAS_LEAF5_CTRL`, each with the same poison/parity detect, error-event, stall, received, sent, and egress-stalled field pattern.

The final SWDS1 PCI configuration-space block defines standard and PCIe capability field layouts for a downstream/bridge-style function:

- Identity/class/header fields: vendor ID, device ID, revision, programming interface, subclass, base class, cache line, latency, header, BIST, BAR1, bus numbers, IO/memory/prefetchable windows, capability pointer, interrupt line/pin, and bridge control.
- Command/status fields: IO/memory enable, bus mastering, SERR, interrupt disable, capability-list status, parity/abort/system-error status, and secondary status.
- PM capability fields: capability-list header, PM version, PME support, power state, PME enable/status, data select/scale, B2/B3 support, and bus power enable.
- PCIe capability fields: PCIe capability header, device type, slot implemented, interrupt message number, device capabilities, device control/status, link capabilities, and the first portion of link control.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is source order: generated comment headings name a register, followed by all of that register's field shift constants and mask constants. Repeated register families follow predictable patterns, such as:

1. Low/high register pairs for 64-bit values, for example SION burst/slot/credit and VDDGFX aperture bounds.
2. Status/control pairs, for example HDP flush request/done and mailbox valid/ack flags.
3. Repeated per-client or per-leaf blocks, for example `SYSHUB_MMREG_DIRECT_DMA_CLK*_*_CL*_CNTL` and `GDC_RAS_LEAF*_CTRL`.
4. PCI config-space fields in conventional config header order near the end of the range.

Typical runtime flow is indirect. A C source includes this header, uses offset macros from the matching NBIO 6.1 offset header to select a register, and uses these shift/mask macros through helpers such as `WREG32_FIELD15`, read-modify-write logic, or manual bit extraction. For example, `nbio_v6_1.c` includes this header and uses `RCC_PF_0_0_RCC_CONFIG_MEMSIZE`, `RCC_PF_0_0_RCC_DOORBELL_APER_EN__BIF_DOORBELL_APER_EN`, and `BIF_BX_PF0_GPU_HDP_FLUSH_DONE__CP*/SDMA*` masks in surrounding code.

## State And Data Effects

This chunk has no mutable software state and performs no reads or writes. Its constants describe hardware-visible bit layout. State effects happen only in consumers that use these macros to access registers.

The state represented by these bitfields includes:

- PCIe/NBIO link, bus, reset, power, LTR, MSI-X, and error-reporting state.
- Doorbell routing, aperture, interrupt, fence, and per-engine range configuration.
- HDP flush request/done state for CP0 through CP9 and SDMA0/SDMA1.
- SR-IOV/PF/VF reset and mailbox state used by virtualization paths.
- BACO, VDDGFX, deep-sleep, MGCG, clock-gating, and QoS control state.
- SION scheduling and credit-allocation state.
- SHUB reset and GDC RAS poison/parity state.
- PCI config-space command/status/capability state for the `BIF_CFG_DEV0_SWDS1` function.

Because many masks cover control bits, an incorrect consumer write can change hardware behavior immediately: disabling interrupts, enabling reset paths, altering PCI command bits, changing QoS/clock-gating, or acknowledging/clearing status. The header itself only makes those operations possible.

## Dependencies

- This header is included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega powerplay include aggregators `vega10_inc.h` and `vega12_inc.h`.
- The macros depend on matching offset/address macros from sibling generated NBIO 6.1 headers, especially `nbio_6_1_offset.h`. This chunk has field layout but not register addresses or base indexes.
- AMDGPU register helpers provide the runtime access mechanism. In-tree examples include `RREG32_SOC15`, `WREG32_FIELD15`, `SOC15_REG_OFFSET`, `RREG32_PCIE`, and `WREG32_PCIE`, though the helpers are outside this chunk.
- The macro spellings are part of the generated AMD register-header ABI. Consumers may rely on exact register and field tokens for helper macro token-pasting.
- Hardware and PCIe specifications provide semantic constraints for fields such as command/status, PCIe device/link capability/control, MSI-X vector control, PM state, RAS status, reset enables, and FLR behavior. This header records bit positions but not legal sequences or default values.
- Sibling ASIC-generation headers contain similarly named fields for related NBIO/NBIF versions; this chunk should not be generalized across generations without checking the matching offset and mask header pair.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can redirect a read-modify-write to a neighboring hardware control bit.
- Shift/mask pairs must remain consistent. For every full field, the mask width and position should match the field shift. The requested range itself is incomplete at the end: `BIF_CFG_DEV0_SWDS1_LINK_CNTL` has shifts and its first seven masks visible, while masks for `HW_AUTONOMOUS_WIDTH_DISABLE`, `LINK_BW_MANAGEMENT_INT_EN`, and `LINK_AUTONOMOUS_BW_INT_EN` continue after line 19673.
- Register field names with similar meanings are not interchangeable. For example, RCC bus controls, BIF bus controls, GDC/GDC1 doorbell ranges, and SOCCLK/SHUBCLK SYSHUB controls use parallel names but represent different address blocks or clock domains.
- Several fields are status/clear or valid/ack handshakes, such as doorbell interrupt clear/status, mailbox valid/ack, RAS received/sent bits, and HDP flush request/done. Consuming code must respect hardware-specific read/write semantics not expressed here.
- Full-width masks such as `0xFFFFFFFFL` should not be assumed to mean arbitrary software storage. They often represent complete hardware payload registers, aperture bounds, mailbox data, or reserved fields.
- Low/high split fields require coordinated access by consumers. Examples include VDDGFX lower/upper windows, doorbell aperture base high/low, SION 64-bit split values, MSI-X address low/high, and PCI prefetchable/IO upper windows.
- Reset and FLR fields can affect device availability. Misusing `BX_RESET_EN`, `SHUB_*RST*`, `SHUB_PF0_VF_FLR_RST`, or related SYSHUB `FLR_ON_RS_RESET_EN` bits can reset blocks or functions unexpectedly.
- PCI config field masks use mixed widths, including 8-bit, 16-bit, and 32-bit masks. Consumers must use the correct access width and offset from the paired offset header.
- Generated style and exact token names should be preserved. Manual edits risk divergence from AMD's authoritative register database and may break token-pasting helpers or out-of-tree code.

## Unresolved Cross-Chunk References

- Lines before 17133 contain the start of the surrounding PCIe/link/LTR register region and likely the preceding fields for `PCIE_LC_CNTL2` or related PCIe registers.
- The `BIF_CFG_DEV0_SWDS1_LINK_CNTL` register continues after line 19673 with the remaining three mask definitions, followed by `BIF_CFG_DEV0_SWDS1_LINK_STATUS` and later PCIe capability/config fields.
- Register addresses, base indexes, reset defaults, and default masks are outside this slice in sibling generated headers.
- Runtime sequencing for LTR, doorbell programming, BACO entry/exit timers, HDP flush, FLR/reset, mailbox handshakes, SYSHUB clock/power transitions, SION credit programming, and RAS handling is outside this header.
- Direct in-tree usage was visible for a subset of macros in `nbio_v6_1.c`, but many definitions in this slice appear to be exported generated surface for completeness, diagnostics, future code, or out-of-tree users rather than directly referenced in the searched C sources.


### chunk_7792ebb6957d_0009 lines 19674-22155

# Chunk Research: chunk_7792ebb6957d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 19674-22155

## Scope

This chunk is a generated-style C header fragment for AMD NBIO 6.1 register bitfield metadata. It exposes preprocessor constants only: each visible register field is represented as a `__SHIFT` value and a matching `__MASK` value. There are no functions, types, includes, or runtime statements in this slice.

The chunk begins in the middle of `BIF_CFG_DEV0_SWDS1_LINK_CNTL` masks and ends in the middle of `BIFC_PERF_CNTL_1`, so the first and last register blocks are incomplete within this chunk.

## API Surface

The exported API is a flat macro namespace consumed by AMDGPU/NBIO register access code. Consumers use these constants to extract, compose, and update fields in MMIO/config-space register values, usually alongside address definitions from related `*_d.h` or register offset headers.

Major visible macro families:

- `BIF_CFG_DEV0_SWDS1_*`: PCIe configuration capability fields for device 0 switch/downstream port 1, including link status/control, slot capability/control/status, MSI/SSID capability lists, vendor-specific and VC enhanced capabilities, AER uncorrectable/correctable error status/mask/severity, secondary PCIe capability fields, lane equalization controls for lanes 0-15, and ACS capability/control.
- `BIF_BX_PF3_*`: indirect MM index/data fields for PF3 in the `SYSPFVFDEC` address block.
- `BIF_BX_PF1_*`: PF1 system decode and BIF decode fields, including syshub/PCIe indirect apertures, S(B)IOS scratch registers, interrupt controls for RLC/VCE/UVD, graphics MMIO register CAM remap registers, bus/reset controls, doorbell controls, BACO controls and timers, VDDGFX range comparators, ring-buffer controls, mailbox registers, HDP coherency/flush controls, VMHV mailbox, and transaction-pending status.
- `RCC_STRAP*` and `RCC_PF_0_1_*`: RCC strap/configuration fields, including endpoint strap values, RCC error logging, doorbell aperture enable, config memory size, reserved config field, and IOV function identifier.
- `SHADOW_*`, `SUC_*`, and `SUM_*`: shadow bridge/config-space register fields and indirect index/data pairs.
- `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*`: endpoint/downstream RCC PCIe control fields, including scratch/control/config, interrupt control/status, RX/TX controls, LTR/DPA support, requester ID, error control, and link speed control.
- `MISC_*`, `INTR_LINE_*`, `OUTSTANDING_VC_ALLOC`, and `BIFC_MISC_CTRL*`: miscellaneous BIFC controls for interrupt lines, outstanding VC allocation, function/posted-request behavior, PME/FLR/error-response behavior, ATS/ATC, multi-client access, ordering, interrupt mode, and DMA read/write attributes.
- `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG`, and `BME_DUMMY_CNTL_0`: bus-master-enable error logging and dummy response status fields per function.
- `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `_F6_F7`: per-function DMA attribute override fields for request attributes, ID-based ordering, passthrough, snoop behavior, virtual channel, and function numbers.
- `NBIF_*_VWR_*`, `SMN_MST_*`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK`: virtual-wire change/reset/trigger controls, SMN master controls, multi-transaction ID disable bits, LCLK clock gating, and deep-sleep control.
- `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_SDP_CNTL_0`, and `BIFC_SDP_CNTL_1`: BIFC credit thresholds, host arbitration mode, GSI arbitration/unsupported-request behavior, PCIe function routing, and SDP disconnect hysteresis/disable controls.
- `BIFC_PERF_CNTL_0` and partial `BIFC_PERF_CNTL_1`: performance counter enables, resets, and selectors. `BIFC_PERF_CNTL_1` is only partially visible at the chunk end.

## Control Flow

There is no executable control flow. The only ordering is the source order of register blocks, which mirrors hardware/register-map grouping:

1. Continues PCIe capability definitions for `BIF_CFG_DEV0_SWDS1`.
2. Switches through generated `addressBlock` comment sections for PF, RCC, shadow, endpoint/downstream, summary, and miscellaneous blocks.
3. Ends in BIFC control/performance-counter definitions.

Downstream control flow is indirect: driver code may read a register, mask and shift field values using these macros, branch on the decoded value, or write composed values back. That behavior is outside this chunk.

## State Model

This header does not own mutable software state. It describes hardware state layout:

- `*_STATUS`, `*_ERR_STATUS`, `*_ERR_LOG`, `*_TRANS_PENDING`, `*_FLUSH_DONE`, and similar fields represent hardware-observed state or sticky status bits.
- `*_CNTL`, `*_CONTROL`, `*_MASK`, `*_SEVERITY`, `*_EN`, `*_DIS`, `*_OVERRIDE`, and `*_RST_*` fields represent software-programmable controls.
- Scratch, mailbox, indirect index/data, and base/limit fields represent hardware-visible storage or access windows shared between driver, firmware, BIOS, or virtualized functions.
- Per-function patterns (`F0` through `F7`, `PF1`, `PF3`, `DEV0`) encode virtualization/function-specific state partitions.

Bitfield definitions use hexadecimal constants with an `L` suffix. Width is inferred from mask shape and shift value rather than expressed through typed metadata.

## Dependencies

Visible dependencies are compile-time only:

- C preprocessor consumers must include this header, directly or indirectly, before using these macro names.
- The macros depend on a matching NBIO 6.1 register address/header set for the actual register offsets. This file supplies shifts/masks, not register addresses.
- Correctness depends on synchronization with AMD hardware register specifications and with sibling generated files for the same ASIC/IP version.
- The naming scheme assumes external helper macros or driver idioms that combine `REG_FIELD`, mask, and shift values; those helpers are not present in this chunk.

There are no library, kernel symbol, function-call, allocation, locking, or runtime dependency edges visible in the chunk itself.

## Risks

- Generated macro drift is the primary risk: a wrong shift or mask silently corrupts hardware register programming or status decoding.
- Boundary incompleteness is significant for this chunk. `BIF_CFG_DEV0_SWDS1_LINK_CNTL` is missing its preceding comment and shift definitions here, while `BIFC_PERF_CNTL_1` is missing its later masks and remaining fields.
- Many fields are low-level control bits for PCIe, doorbells, BACO, resets, mailbox paths, HDP flush/coherency, interrupt delivery, virtual-wire signaling, and DMA attributes. Misuse can cause hangs, lost interrupts, bad PCIe behavior, virtualization isolation faults, or power-management failures.
- Repeated lane/function blocks increase copy-generation risk. Lane equalization macros for lanes 0-15 and per-function DMA/virtual-wire fields must remain structurally consistent across all repeated instances.
- Reserved fields are exposed as masks in several blocks. Driver code should avoid treating reserved masks as safe writable feature bits unless another hardware document explicitly allows it.
- The `L` suffix may be sensitive to word size in generic C expressions. Linux register code usually normalizes this through unsigned integer operations, but ad hoc arithmetic should avoid sign/width surprises.

## Unresolved Cross-Chunk References

- Lines before 19674 are required to complete `BIF_CFG_DEV0_SWDS1_LINK_CNTL`, including the register-block comment and its visible `__SHIFT` definitions for the masks continued at lines 19674-19676.
- Lines after 22155 are required to complete `BIFC_PERF_CNTL_1`, including masks for `PERF_CNT_DMA_RD_EN` and `PERF_CNT_DMA_WR_EN` and any additional DMA performance-counter fields.
- Whole-file consumers need the paired address definitions for every register named here; this chunk does not show the corresponding offset macros.
- Any semantic interpretation of field values, reset defaults, write-one-to-clear behavior, or access restrictions is not visible in this mask/shift-only fragment and must be resolved from adjacent generated register headers or hardware documentation.


### chunk_c7f7f2c261e9_0010 lines 22156-24581

# Chunk Research: chunk_c7f7f2c261e9_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 22156-24581

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, structs, runtime branches, or storage definitions are introduced here. The visible lines define field bit positions (`__SHIFT`) and masks (`_MASK`) for NBIF/BIFC/SMN control registers, RCC PFC registers, BIF reset/RAS registers, and a large portion of PCIe configuration-space fields for `BIF_CFG_DEV0_EPF0_1`.

The chunk begins in the middle of the `BIFC_PERF_CNTL_1` register definition and ends in the middle of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS`; neighboring chunks are required for complete boundary registers.

## APIs and Definitions

The exported "API" is the generated macro namespace consumed by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- Comment lines such as `//DEV0_PF0_FLR_RST_CTRL` identify the current hardware register.
- `// addressBlock: ...` comments delimit generated hardware address blocks but do not define symbols.

Within this line range there are 2,147 `#define` lines: 1,073 shift constants and 1,074 mask constants. The count mismatch is caused by chunk boundaries: the start omits earlier `BIFC_PERF_CNTL_1` shift fields, and the end includes the `SRIOV_INITIAL_VFS` shift but not its matching mask.

Main register groups visible in this chunk:

- Residual NBIF/BIFC/SMN controls:
  - `BIFC_PERF_CNTL_1` completion and 32-bit MMIO/DMA performance counter value registers.
  - `NBIF_REGIF_ERRSET_CTRL`, SMN endpoint zero-byte write/read enables for PF0-PF7, SMN error-response data behavior, self-ring interrupt/vector controls, and `BIF_GMI_WRR_WEIGHT`.
- `nbio_nbif_rcc_pfc_amdgfx_RCCPFCDEC` and `nbio_nbif_rcc_pfc_amdgfxaz_RCCPFCDEC`:
  - Parallel `RCC_PFC_AMDGFX*` and `RCC_PFC_AMDGFXAZ*` definitions for PCIe LTR snoop/non-snoop latency fields, PME restore enable/status, sticky restore of PCIe error status/TLP header logs, and auxiliary power overrides.
- `nbio_nbif_bif_rst_bif_rst_regblk`:
  - Hard and soft reset controls (`HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`) for NBIF, SMN, interrupt, DMA, host, GMI, XGMI, audio, ACP, HDA, and related sub-blocks.
  - Reset miscellaneous controls, FLR idle status for GFX VFs, per-PF FLR reset controls for PF0-PF7, interrupt status/mask registers for instance reset, PF FLR, D3hot-to-D0, power, PF D-state, and PF0 VF FLR events.
  - PF FLR reset request registers, PF/VF D-state value registers, per-PF D3hot/D0 reset controls, and port D-state value.
- `nbio_nbif_bif_ras_bif_ras_regblk`:
  - `BIF_RAS_LEAF0_CTRL`, `LEAF1_CTRL`, and `LEAF2_CTRL` poison/parity detection, error-event, stall, local/remote error, and interrupt-vector fields.
  - Miscellaneous BIF RAS controls, IOHUB RAS interrupt control, and IOHUB virtual wire routing.
- `nbio_nbif_bif_cfg_dev0_epf0_bifcfgdecp`:
  - Standard PCI config fields for endpoint function `DEV0_EPF0_1`: vendor/device IDs, command/status, revision/class/header/BIST, BARs, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency.
  - PCI power management capability and status/control fields, PCIe capability, device/link capabilities, controls, and status including PCIe capability 2/link 2/slot 2 fields.
  - MSI and MSI-X capability fields, vendor-specific enhanced capability, virtual-channel capabilities/resources, device serial number, AER uncorrectable/correctable status/mask/severity/header logs/TLP prefix logs.
  - Resizable BAR capability/control fields for BAR1-BAR6, power-budgeting, Dynamic Power Allocation, secondary PCIe capability, link control 3, lane error status, and per-lane equalization control for lanes 0-15.
  - ACS, ATS, Page Request Interface, PASID, TPH requester, multicast, LTR, ARI, and the beginning of SR-IOV enhanced capability/control/status fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior occurs only in C code that includes this header and uses the constants with register access helpers such as `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`.

The encoded layouts support runtime flows such as:

- Programming NBIO performance counters and SMN/BIF routing policies.
- Enabling, masking, polling, and clearing PF/VF FLR, D-state, power, and reset interrupts.
- Handling BIF RAS poison/parity reporting and IOHUB interrupt routing.
- Reading and writing PCIe configuration-space capability fields for power management, PCIe link/device control, MSI/MSI-X, AER, ACS/ATS/PRI/PASID, ARI, and SR-IOV.

This header does not validate values, sequence register writes, or enforce PCIe/RAS/reset ordering.

## State and Data Model

The macros describe mutable memory-mapped hardware state, but do not store state themselves. State represented by this chunk includes:

- NBIF/BIFC counter enable/reset/select fields and 32-bit counter values.
- SMN endpoint policy bits for PF0-PF7 and SMN error-response handling.
- RCC PFC LTR and PME/sticky error restore state for the AMDGFX and AMDGFXAZ PFC decode blocks.
- Reset topology state across hard reset, RSMU soft reset, self soft reset, function-level reset, D-state transitions, and per-PF/per-VF reset interrupt status/masks.
- BIF RAS detection/reporting/stall state for poison and parity errors, plus IOHUB RAS interrupt routing.
- PCIe endpoint configuration and capability state for PF0, including BAR layout, power management, link/device capabilities, interrupt capabilities, AER logs, lane equalization, ACS/ATS/PRI/PASID, multicast, LTR, ARI, and partial SR-IOV capability state.

Most masks are 16-bit or 32-bit constants with an `L` suffix. Several PCIe config fields are packed low/high within a 32-bit word, while many capability registers expose full-width payload/log fields with `0xFFFFFFFFL` masks.

## Dependencies and Consumers

This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, which provides the matching register offsets. The macros are included directly by:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- Vega powerplay include aggregators such as `vega10_inc.h` and `vega12_inc.h`

Visible consumers use this generated namespace through AMDGPU register helper macros:

- `nbio_v6_1.c` programs NBIO/PCIe behavior with `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_SOC15`, `WREG32_SOC15`, and `REG_SET_FIELD`. The file includes this header and the matching offset header, although the specific fields in this chunk are mostly generated surface rather than heavily direct-referenced there.
- `mxgpu_ai.c` includes this header for SR-IOV/MxGPU mailbox and interrupt register access. Its FLR and mailbox flows are related to the PF/VF virtualization and reset state represented by this chunk, even where the exact visible fields are in adjacent parts of the same generated header.
- Other ASIC generations have parallel `nbif_6_1`, `nbif_6_3_1`, `nbio_7_0`, and `nbio_2_3` shift/mask headers with similar register names, so consumers must include the NBIO 6.1-specific header for this ASIC's exact bit layout.

## Risks and Edge Cases

- Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can corrupt hardware register programming, especially for reset, RAS, PCIe capability, or SR-IOV fields.
- The chunk boundaries split register definitions. `BIFC_PERF_CNTL_1` is incomplete at the start, and `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS` is incomplete at the end.
- Reset and FLR fields are stateful and timing-sensitive. This header exposes masks for reset enables, masks, status, and triggers, but the safe ordering lives in runtime reset and virtualization code.
- RAS fields include detection, event-generation, stall, and status bits. Confusing enable/status masks can suppress error reporting or leave error conditions uncleared.
- PCIe capability fields are standardized but hardware-specific in placement within this generated config decode block. Using the wrong generation's header can misprogram capabilities such as ACS, ATS, PASID, PRI, ARI, or SR-IOV.
- Many repeated per-PF and per-lane definitions are visually similar. Single-field generation errors or copy/paste mistakes are hard to detect by inspection and can affect only one PF, VF group, or PCIe lane.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `BIFC_PERF_CNTL_1`, including the missing enable shift definitions and the comment/register context before line 22156.
- Previous chunks: needed for earlier NBIO 6.1 register groups, including the offset/mask context that precedes the residual BIFC and SMN definitions in this chunk.
- Next chunk: needed for the rest of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS` and the remaining SR-IOV fields such as total/number of VFs, VF stride/device ID, supported/system page size, VF BARs, migration-state array, and following GPU IOV vendor-specific capabilities.
- Matching `nbio_6_1_offset.h`: required to pair these field layouts with actual register addresses and base indices.
- Runtime reset, RAS, PCIe, and SR-IOV code: required to determine which of the many generated masks are actively used on each supported ASIC and which are generated but dormant.


### chunk_72feae2eb7ff_0011 lines 24582-27030

# Chunk Research: chunk_72feae2eb7ff_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 24582-27030

## Scope

This chunk is a generated AMDGPU NBIO 6.1 register bitfield-mask header segment. It contains preprocessor constants only: 2,086 `#define` entries, split into 1,046 `__SHIFT` macros and 1,040 `_MASK` macros. There are no C functions, structs, enums, global variables, include directives, or runtime statements in this range.

The line range covers three adjacent register-definition areas:

- The tail of `BIF_CFG_DEV0_EPF0_1` PCIe SR-IOV and GPU IOV vendor-specific fields, starting with only the mask half of `PCIE_SRIOV_INITIAL_VFS`.
- A complete `addressBlock: nbio_nbif_bif_cfg_dev0_epf1_bifcfgdecp` section for `BIF_CFG_DEV0_EPF1_1`, from standard PCI config-space fields through SR-IOV and GPU IOV vendor-specific fields.
- The beginning of `addressBlock: nbio_nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp` for `BIF_CFG_DEV0_EPF0_VF0_1`, ending mid-definition inside `LINK_CNTL2`.

## APIs And Exports

The public surface is the macro namespace exported by this header to AMDGPU NBIO/BIF code. Consumers can combine each register field's `__SHIFT` and `_MASK` constants with register values from the matching address header to extract or compose bitfields.

Primary macro families in this chunk:

- `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_*`: SR-IOV total/active VF counts, VF offset/stride/device ID, page-size fields, VF BAR base-address fields, and VF migration-state array offset.
- `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_*_GPUIOV`: vendor-specific GPU IOV capability/header fields, SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE/HVVM mailbox events, reset control, HVVM mailbox doublewords, context, framebuffer totals/offsets, per-VF framebuffer partitions for VF0-VF15, and scheduler doubleword payloads for UVD/VCE/GFX.
- `BIF_CFG_DEV0_EPF1_1_*`: a full endpoint-function-1 PCI config-space macro set, including vendor/device IDs, command/status, class/revision/header/BIST, BARs, adapter and ROM fields, legacy capability pointers, power-management capability/status/control, PCIe capability registers, MSI/MSI-X, vendor-specific capability, virtual-channel capability/resources, device serial number, AER status/mask/severity/capability/log fields, enhanced BAR controls, power-budgeting, DPA, secondary PCIe/link equalization, ACS, ATS, page-request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- `BIF_CFG_DEV0_EPF0_VF0_1_*`: the start of virtual-function-0 config-space macro definitions, covering IDs, command/status, class/revision/header/BIST, BARs, adapter/ROM/cap pointer, interrupt line/pin, PCIe capability, device/link capability/control/status, and the first PCIe Capability 2 fields through `LINK_CNTL2`.

These macros are compile-time constants. The file exposes no callable API and imposes no ABI beyond stable macro names and bit positions.

## Control Flow

There is no executable control flow. The only ordering is generated declaration order, which mirrors hardware register layout:

1. Continuation of physical function 0 SR-IOV/GPU IOV definitions.
2. Start and completion of the endpoint function 1 address block at line 24973.
3. Start of the endpoint function 0 virtual function 0 address block at line 26713.

Within each register group, the pattern is consistent: all field `__SHIFT` defines are emitted first, followed by corresponding `_MASK` defines. Multi-field registers, such as `COMMAND`, `STATUS`, AER, link capabilities, and GPU IOV interrupt registers, expose multiple field constants under one register prefix.

## State And Data Model

The chunk models hardware register state declaratively:

- Standard PCI configuration state: command enable bits, status/error flags, revision/class codes, BAR apertures, capability lists, MSI/MSI-X, and power-management fields.
- PCIe capability state: device capabilities/control/status, link capabilities/control/status, advanced capability lists, virtual channels, AER, secondary/link-equalization, ACS, ATS, PASID, page request, TPH, multicast, LTR, ARI, and SR-IOV.
- GPU IOV vendor-specific state: PF/VF enable and count shadows, per-engine interrupt enables/statuses, mailbox transmit/receive/ack state, per-VF framebuffer sizing/location, and per-engine scheduler data words.

The generated names encode the register path and field name. The numeric values encode bit offsets and masks, typically using `L`-suffixed hexadecimal constants. Widths vary from byte/word fields, such as `0xFFL` or `0xFFFFL`, to full 32-bit register masks such as `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the rest of `nbio_6_1_sh_mask.h` for complete macro families at both boundaries. It also depends conceptually on sibling generated AMD ASIC register headers, especially address/offset headers that define the register addresses corresponding to these mask/shift macros.

There are no local includes in this chunk. Consumers are expected to include this header through AMDGPU register-access code and use existing bitfield helpers or direct mask/shift operations. Correct use requires matching each mask/shift macro with the corresponding NBIO 6.1 register address definition from the same ASIC register database.

## Risks

- Boundary incompleteness: line 24582 contains only `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS__SRIOV_INITIAL_VFS_MASK`; its matching `__SHIFT` is in the previous chunk. Line 27030 ends before the remaining `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2` fields and masks.
- Generated-header drift: hand-editing any value risks desynchronizing the driver from the ASIC register database and from companion address headers.
- Namespace density: the large number of similarly named PF/EPF/VF macros increases the chance of using an `EPF0`, `EPF1`, or `VF0` constant with the wrong register address.
- Width/sign assumptions: constants use `L` suffixes. Downstream code should keep operations in appropriately sized unsigned register types to avoid sign-extension or truncation surprises around masks such as `0xFFFF0000L`, `0xFFE00000L`, and `0xFFFFFFFFL`.
- Repeated structures: many EPF1 definitions mirror EPF0/VF definitions. Mechanical generation makes this consistent, but manual reviews can miss a single shifted field or mask mismatch among repeated lanes, BARs, VFs, or interrupt bits.

## Unresolved Cross-Chunk References

- Previous chunk contains the start of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS`, including the missing `__SHIFT`, and likely earlier `EPF0_1` PCIe capability definitions that this chunk continues.
- Following chunk contains the rest of `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`, beginning after `COMPLIANCE_SOS__SHIFT`, plus `LINK_STATUS2`, slot/MSI/MSI-X, and later VF0 capability definitions.
- The line range does not include the top-level header guard, generation metadata, or include context for the file.
- Address macros for these mask/shift definitions are outside this chunk, likely in companion NBIO 6.1 offset/header files under the same `asic_reg/nbio` generated-header tree.


### chunk_e30ea718bb19_0012 lines 27031-29478

# Chunk Research: chunk_e30ea718bb19_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 27031-29478

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants for BIF PCI/PCIe configuration-space bitfields under `BIF_CFG_DEV0_EPF0_VF*_1_*` virtual-function namespaces. It defines field bit positions and masks only; it contains no functions, structs, enums, typedefs, variables, executable statements, direct config-space reads, direct MMIO writes, branches, loops, locks, or include structure.

The slice starts inside `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`: the earlier `LINK_CNTL2` shift definitions are in the preceding chunk, while this range contains `COMPLIANCE_DEEMPHASIS__SHIFT` and all visible `LINK_CNTL2` masks. It then completes the visible tail of the VF0 PCIe capability and extended capability region. The range fully covers generated VF1, VF2, and VF3 BIF config blocks. It starts VF4 at the `nbio_nbif_bif_cfg_dev0_epf0_vf4_bifcfgdecp` address-block marker and continues through line 29478, ending inside `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP` after the `ROLE_BASED_ERR_REPORTING_MASK`.

The visible slice has 2,130 `#define` lines: 1,063 `__SHIFT` macros and 1,067 `_MASK` macros. The count imbalance is expected because both ends cut through registers, and because the chunk begins with masks for earlier `VF0_1_LINK_CNTL2` fields whose shifts are above line 27031. There are 310 visible `//` register/comment markers and four visible `addressBlock` markers for VF1 through VF4.

## APIs And Macro Families

- The API surface is generated macro data in the form `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`.
- `VF0` coverage is the tail of a virtual-function config block: PCIe link status 2, reserved slot capability/control/status 2 fields, MSI/MSI-X, vendor-specific enhanced capability/header/scratch fields, AER status/mask/severity/capability/log fields, ATS, and ARI.
- `VF1`, `VF2`, and `VF3` are complete generated blocks in this range. Each starts with `VENDOR_ID` and `DEVICE_ID`, then standard PCI config fields, PCIe capability fields, MSI/MSI-X, vendor-specific enhanced capability fields, AER, ATS, and ARI.
- `VF4` coverage begins a generated block and includes identity, command/status, class code, revision, cache-line/latency/header/BIST, BAR1-BAR6, adapter/subsystem ID, ROM base, capability pointer, interrupt line/pin, PCIe capability list/header, and the first part of `DEVICE_CAP`.
- Standard PCI fields include `COMMAND` bits such as I/O access, memory access, bus mastering, special cycle, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits such as interrupt status, capability-list presence, DEVSEL timing, target/master aborts, system error, and parity error; and identity/class fields.
- PCIe device and link fields include payload support/size, read request size, extended tag and phantom-function controls, FLR capability/initiation, link speed/width, ASPM/power-management controls, common clock, retrain, bandwidth notification, data-link active status, completion-timeout controls, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, TLP prefix support/blocking, and link equalization/deemphasis status.
- Interrupt capability fields include MSI capability list/control, MSI message address/data/mask/pending registers, 64-bit MSI forms, MSI-X capability list/control, table BIR/offset, and PBA BIR/offset.
- Error-reporting and diagnostic fields include vendor-specific capability headers and scratch registers, AER uncorrectable status/mask/severity bits, correctable status/mask bits, ECRC generation/check capability and enables, first-error pointer, header log DWORDs, and TLP prefix log DWORDs.
- Virtualization/IOMMU-related extended capability fields include ATS capability/control (`INVALIDATE_Q_DEPTH`, page-aligned/global invalidate support, `STU`, `ATC_ENABLE`) and ARI capability/control (`ARI_NEXT_FUNC_NUM`, MFVC/ACS function groups, function group selection).

## Control Flow And Programming Model

There is no runtime control flow in this header chunk. The practical programming model is preprocessor substitution in driver code outside this file:

1. A consumer includes the NBIO 6.1 offset/header data and this shift/mask header.
2. The consumer identifies a BIF config register for the desired virtual function, usually through companion offset macros outside this chunk.
3. Field helpers or hand-written bit operations combine the `__SHIFT` and `_MASK` macros to read, preserve, update, or decode selected bits.
4. The resulting value is written back through AMDGPU config-space/MMIO access helpers outside this file, or decoded for status/error handling.

The macros represent several common control flows indirectly: PCI enumeration and resource assignment, bus mastering and memory-enable setup, interrupt routing through MSI/MSI-X, PCIe link control and status polling, FLR and transaction-pending checks, AER error masking/classification/log decoding, ATS enablement, and ARI function routing. The chunk does not define legal encodings, reset values, access permissions, write-one-to-clear behavior, or sequencing requirements for any of those flows.

## State And Data Effects

- The chunk has no mutable software state and performs no hardware access by itself.
- Its constants describe hardware-visible PCI/PCIe configuration state for NBIO/BIF virtual functions of device 0 endpoint function 0.
- Identity and enumeration state is represented by vendor/device IDs, revision/class code, header/BIST fields, BAR base-address fields, ROM base, adapter subsystem IDs, capability pointer, and interrupt line/pin fields.
- Command and status state is represented by access-enable bits, bus-master enable, interrupt disable/status, error-response controls, capability-list presence, abort/system-error/parity status, data-link state, and transaction pending state.
- PCIe device/link state is represented by payload/read-request sizing, relaxed ordering/no-snoop, extended tag, phantom functions, FLR, link speed/width, ASPM, common-clock configuration, link retraining, clock power management, link bandwidth notifications, supported speeds, compliance/deemphasis, and equalization phases.
- Interrupt state is represented by MSI/MSI-X enable bits, vector count fields, message address/data fields, per-vector masking/pending bits, MSI-X function mask, table/PBA BAR indicators, and table/PBA offsets.
- Error and diagnostic state is represented by AER status/mask/severity fields, ECRC controls, first-error pointer, full-width header/TLP-prefix log fields, and vendor-specific scratch registers.
- ATS and ARI state is represented by enhanced capability headers, invalidate queue depth, ATC enable, ARI next-function number, and ARI function-group capability/control fields.

## Dependencies And Consumers

- This file supplies field layouts only. Companion NBIO 6.1 offset/base-index headers are required to map the register names to actual BIF config-space addresses.
- The macros depend on the AMD generated register-header naming convention. Consumers often rely on token pasting, so the exact register and field token spelling is part of the API.
- Expected consumers are AMDGPU NBIO/BIF/PCIe/SR-IOV code paths that manipulate virtual-function PCI configuration registers, typically through helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()` or equivalent shift/mask operations.
- PCIe semantic dependencies are external. This chunk gives bit positions and widths, but valid values for payload size, read-request size, link speed/width, ASPM, completion timeout, OBFF, MSI vector counts, ARI function groups, ATS `STU`, and AER severity handling require PCIe specification and AMD hardware context.
- Hardware ownership and access policy are not visible here. Some fields may be read-only, write-one-to-clear, shadowed, virtualized, or controlled by firmware/hypervisor paths outside this generated header.

## Risks And Invariants

- Shift/mask pairs must remain aligned. A correct-looking mask with a wrong shift, or the reverse, would silently program or decode the wrong PCIe config bits.
- Namespace selection is critical. `VF1`, `VF2`, `VF3`, and `VF4` blocks are mechanically similar, and the preprocessor cannot prevent using a `VF2` field macro with a `VF3` register address.
- The generated API includes double `MASK` names where the hardware field name already ends in `MASK`, for example AER mask registers such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Tooling must distinguish the register/field name from the generated `_MASK` suffix.
- Reserved fields such as slot capability/control/status 2 `RESERVED` masks document occupied bit ranges but should not be treated as ordinary writable feature fields without external hardware guidance.
- Full-width masks such as BAR base address, MSI masks/pending bits, AER header logs, and TLP prefix logs all use `0xFFFFFFFFL` but have different semantics. Consumers should not infer access mode or clearing behavior from width alone.
- Write-sensitive fields are present: BARs, command access enables, bus mastering, interrupt disable, MSI/MSI-X enables, FLR initiation, link retraining, completion-timeout controls, AER masks/severity, ATS `ATC_ENABLE`, and ARI controls. Read-modify-write code must preserve unrelated fields.
- Multi-bit fields expose storage width, not legal encodings or units. Bad values can produce undefined or hardware-specific PCIe behavior even when they fit within the mask.
- Address-block comments are generated grouping metadata. They are not C scopes, not namespaces, and do not constrain macro visibility.

## Unresolved Cross-Chunk References

- Lines before 27031 contain the beginning of `BIF_CFG_DEV0_EPF0_VF0_1_LINK_CNTL2`, including most `LINK_CNTL2` shift definitions. This chunk starts with only `COMPLIANCE_DEEMPHASIS__SHIFT` and the masks for the register.
- Earlier chunks contain the rest of the VF0 standard PCI and PCIe capability layout before `LINK_CNTL2`; this chunk only covers the VF0 tail.
- Lines after 29478 complete `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP`, including the remaining masks for captured slot power and FLR capability, then continue into VF4 device control/status, link, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- Companion NBIO 6.1 offset/base-index headers are needed to resolve actual register addresses for all macros described here.
- Driver code outside this generated header is needed to resolve access widths, reset defaults, read-only/write-clear semantics, SR-IOV virtualization policy, legal values, polling/timeout rules, and required ordering around FLR, link training, MSI/MSI-X, AER, ATS, and ARI programming.


### chunk_13fe7588ba4d_0013 lines 29479-31909

# Chunk Research: chunk_13fe7588ba4d_0013

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 29479-31909

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, types, storage objects, inline helpers, or runtime control flow. The constants describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for PCI configuration-space registers exposed through the NBIF/BIF configuration decode path for virtual functions under `BIF_CFG_DEV0_EPF0`.

The visible range covers the tail of `VF4_1`, complete repeated blocks for `VF5_1` and `VF6_1`, most of `VF7_1`, and ends partway through the VF7 ATS control register.

## APIs And Constants

The exported API surface is a large set of macros named:

`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`

where `<N>` is mainly `4`, `5`, `6`, or `7` in this chunk. Consumers use these macros with the companion register-address header to extract, construct, or update register fields by shifting and masking values.

Major register groups visible here:

- PCI command/status and header identity for VF5, VF6, and VF7: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, `INTERRUPT_LINE`, and `INTERRUPT_PIN`.
- PCI Express capability registers for VF4 through VF7: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and slot capability/control/status placeholders.
- MSI/MSI-X registers for VF4 through VF7: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data registers, mask and pending registers including 64-bit forms, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific enhanced capability registers: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, and `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting registers: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs `PCIE_HDR_LOG0..3`, and TLP prefix logs `PCIE_TLP_PREFIX_LOG0..3`.
- Address Translation Services and Alternative Routing-ID Interpretation enhanced capabilities: `PCIE_ATS_ENH_CAP_LIST`, `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`. VF7 ATS definitions continue beyond the end of the chunk.

Representative field families include PCIe error enables/status bits, payload and read-request sizing, link speed/width and training state, completion timeout and LTR/OBFF controls, MSI/MSI-X table layout fields, AER uncorrectable/correctable error status/mask/severity bits, ECRC controls, ATS invalidation and ATC enable bits, and ARI forwarding/group/function-number fields.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative: each comment names a register, followed by the associated `__SHIFT` macros and matching `_MASK` macros for its fields.

The generated structure is highly regular:

- Register comments delimit logical groups.
- Shift constants precede mask constants for the same register.
- The same register layout repeats across adjacent virtual functions.
- VF address block comments introduce complete per-VF regions, for example `nbio_nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp`, `vf6_bifcfgdecp`, and `vf7_bifcfgdecp`.

## State Model

The macros model hardware state in PCI configuration registers, but they do not store state themselves. Runtime state is held in NBIO/NBIF PCIe configuration hardware for each virtual function. Driver code can use these constants to:

- Read status and capability fields from PCIe config-space registers.
- Compose writes to control registers such as `COMMAND`, `DEVICE_CNTL`, `LINK_CNTL`, `DEVICE_CNTL2`, MSI/MSI-X control registers, AER masks/severity controls, ATS control, and ARI control.
- Decode latched status/log registers such as AER status, header logs, TLP prefix logs, link status, device status, and MSI pending bits.

Because the same bit layouts are repeated per VF, changes to one VF macro family are expected to be mirrored in the corresponding VF families unless the hardware specification intentionally diverges.

## Dependencies

This header depends only on the C preprocessor. It is not self-sufficient for register access: consumers also need register offset/address definitions, usually from adjacent AMDGPU ASIC register headers, and access helpers that know whether a register is MMIO, indirect, or PCI config-space backed.

External semantic dependencies are the PCI/PCIe specifications and AMD NBIO 6.1 register definitions. Many field names map directly to standard PCIe concepts: device/link capabilities, MSI/MSI-X capabilities, Advanced Error Reporting, ATS, ARI, completion timeout, LTR, OBFF, ECRC, TLP header logs, and TLP prefix logs.

The macros are likely included transitively by AMDGPU NBIO, PCIe, SR-IOV, reset, error handling, and interrupt setup code. This chunk does not reveal those call sites.

## Risks And Edge Cases

- Boundary risk: line 29479 starts inside `BIF_CFG_DEV0_EPF0_VF4_1_DEVICE_CAP`; earlier shift definitions for the same register are outside this chunk. Any per-register analysis of VF4 `DEVICE_CAP` must merge with the previous chunk.
- Boundary risk: line 31909 ends inside `BIF_CFG_DEV0_EPF0_VF7_1_PCIE_ATS_CNTL`; remaining mask or subsequent ATS/ARI definitions for VF7 are outside this chunk. Consumers relying on full VF7 ATS/ARI coverage need the next chunk.
- Copy/paste or generation drift would be high impact because the same PCIe layout repeats across VF4, VF5, VF6, and VF7. A wrong shift/mask value can silently corrupt field extraction or writes.
- Several masks occupy 16-bit PCI config registers while others occupy 32-bit enhanced capability registers. Consumers must use access widths consistent with the underlying register, not merely the C literal type.
- Macros use `L` suffixes and raw hexadecimal constants. On normal kernel targets this is expected, but generated constants should still be treated as unsigned bitfields by consumers to avoid sign or promotion surprises around high-bit masks such as `0xFFFFFFFFL` and `0xFF000000L`.
- Write-sensitive fields are present, including FLR initiation, link disable/retrain, error masks/severities, MSI/MSI-X enables/masks, ATS `ATC_ENABLE`, and ARI controls. Incorrect use can affect virtual-function availability, interrupt delivery, link behavior, or error reporting.
- Read/clear semantics for AER status and log fields are not described by this header. Driver code must rely on hardware documentation and existing register access helpers for correct clearing and ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the beginning of VF4 `DEVICE_CAP`, the VF4 address block introduction, and earlier VF4 standard PCI header/capability definitions.
- Next chunk: needed for the rest of VF7 `PCIE_ATS_CNTL`, likely the remaining VF7 ATS/ARI fields, and whatever VF8 or later blocks follow.
- Companion address headers: required to pair these shift/mask macros with actual register offsets for each `BIF_CFG_DEV0_EPF0_VF<N>_1_*` register.
- Consumer code: not visible here, so actual runtime paths for SR-IOV VF setup, PCIe capability programming, MSI/MSI-X setup, AER handling, ATS/ARI enablement, and reset/link management remain unresolved.


### chunk_b27fc08add7c_0014 lines 31910-34356

# Chunk Research: chunk_b27fc08add7c_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 31910-34356

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains C preprocessor constants for PCIe configuration-space bitfields on SR-IOV virtual-function endpoint blocks, not executable driver logic.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF7_1` PCIe ATS/ARI capability definitions, covers complete repeated `BIF_CFG_DEV0_EPF0_VF8_1`, `VF9_1`, and `VF10_1` PCI config blocks, then enters `BIF_CFG_DEV0_EPF0_VF11_1` and stops inside `PCIE_UNCORR_ERR_STATUS`. The chunk boundaries therefore split the generated VF7 and VF11 register families.

## APIs And Data Defined

- Public API surface is 2,133 `#define` macros in generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` form.
- The visible macros consist of 1,072 shift definitions and 1,061 mask definitions. The imbalance is a chunk-boundary artifact: line 34356 ends after several VF11 uncorrectable-error status shifts, while the matching masks continue after this range.
- Register comments identify 302 visible register groups: 5 for the VF7 tail, 79 each for VF8, VF9, and VF10, and 60 for the partial VF11 block.
- The visible address blocks are `nbio_nbif_bif_cfg_dev0_epf0_vf8_bifcfgdecp`, `nbio_nbif_bif_cfg_dev0_epf0_vf9_bifcfgdecp`, `nbio_nbif_bif_cfg_dev0_epf0_vf10_bifcfgdecp`, and `nbio_nbif_bif_cfg_dev0_epf0_vf11_bifcfgdecp`.
- VF8/VF9/VF10 each define the same PCI configuration and extended capability layout: vendor/device IDs, command/status, revision/class/header/BIST, BARs 1-6, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, PCIe capability, device/link capability-control-status registers, PCIe capability 2 registers, slot capability 2 placeholders, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, AER fields, header/TLP prefix logs, ATS capability/control, and ARI capability/control.
- The VF7 tail only includes `PCIE_ATS_CAP`, `PCIE_ATS_CNTL`, `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL`.
- The partial VF11 block covers the same standard PCI config prefix through vendor-specific enhanced capability, AER enhanced capability list, and the beginning of `PCIE_UNCORR_ERR_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. AMDGPU or PowerPlay code includes `nbio_6_1_offset.h` for register addresses and `nbio_6_1_sh_mask.h` for field positions and masks.
2. Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and SOC15/MMIO read-write helpers token-paste the register and field names to obtain these `__SHIFT` and `_MASK` constants.
3. Runtime code reads or updates NBIO/PCIe registers using the generated offsets plus these field layouts.

This chunk affects runtime behavior indirectly. Incorrect constants can still compile while causing the driver to interpret or program the wrong PCIe VF capability, MSI/MSI-X, AER, ATS, ARI, BAR, command/status, or link-control bit.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for NBIO hardware state exposed through device 0, endpoint PF0, virtual functions 7 through 11.
- Consumer-visible state includes PCI command/status enable bits, class/revision identifiers, BAR and ROM base fields, interrupt metadata, PCIe payload/read-request/link settings, FLR and pending-transaction state, completion timeout and LTR/OBFF controls, MSI/MSI-X enable/table/PBA data, AER status/mask/severity fields, captured TLP/header logs, ATS queue/STU/ATC controls, and ARI function group controls.
- `VF8`, `VF9`, `VF10`, and `VF11` prefixes are part of the API and select distinct virtual-function register instances even when the field names and numeric masks are repeated.

## Dependencies

- Direct include users found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- The matching offset/default peers are `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and related SMN/register headers. This file supplies only field shifts and masks, not register addresses or reset values.
- Runtime semantics depend on AMDGPU register helpers and higher-level NBIO, SR-IOV, virtualization, reset, interrupt, and PCIe management code outside this chunk.
- The authoritative source for these values is the generated ASIC register database; this chunk does not document hardware behavior beyond field names and bit positions.

## Risks And Invariants

- Exact numeric values are the core invariant. A single wrong shift or mask can silently corrupt PCIe configuration handling for one virtual function.
- Token spelling is API. Renaming a register prefix, field token, `__SHIFT` suffix, or `_MASK` suffix can break token-pasted consumers even if values remain correct.
- VF instance prefixes must not be mixed with another VF instance's offset. The repeated layouts make copy/paste mistakes easy to miss in review.
- Shift/mask pairs should align at file scope. Missing masks for the final VF11 `PCIE_UNCORR_ERR_STATUS` fields are expected from this chunk boundary, not necessarily file-level defects.
- Some status fields may be write-one-to-clear, sticky, latched, or hardware-owned, especially AER, MSI/MSI-X pending, transaction-pending, link-status, and header-log fields. Those access semantics are not represented by these macros.
- Reserved slot capability/control/status 2 fields and full-width scratch/log fields should be preserved exactly; consumers may depend on generated names even where the hardware semantics are opaque.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding VF7 capability chain, including `PCIE_TLP_PREFIX_LOG*` and `PCIE_ATS_ENH_CAP_LIST`, which lead into the VF7 ATS/ARI tail visible here.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` masks and continue through the remaining VF11 AER, header-log, TLP-prefix, ATS, and ARI definitions.
- Offset definitions for these VF registers are outside this file slice and must be resolved in `nbio_6_1_offset.h` or related generated NBIO address headers.
- Default/reset values for the same VF8-VF11 registers are outside this chunk in `nbio_6_1_default.h`.
- The code paths that actually enumerate, expose, mask errors for, reset, or configure these SR-IOV virtual-function PCIe capabilities are outside this generated header region.


### chunk_a77d4c7871b9_0015 lines 34357-36791

# Chunk Research: chunk_a77d4c7871b9_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 34357-36791

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header segment for BIF configuration-space register fields. It contains only C preprocessor constants using the generated `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK` naming convention. It defines no functions, types, storage, includes, or executable code.

The range starts inside `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS`, continues through the tail of VF11 PCIe AER, ATS, and ARI field definitions, then covers the repeated configuration field blocks for virtual functions VF12, VF13, and VF14. It ends inside the VF15 `DEVICE_CAP2` mask definitions, after the first four masks for that register.

## APIs And Macro Surface

The public API surface is the set of generated field macros consumed by AMDGPU/NBIO code when composing or decoding PCI configuration-space values for SR-IOV virtual functions:

- VF11 tail: advanced error reporting fields for uncorrectable status, uncorrectable mask, uncorrectable severity, correctable status/mask, AER capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.
- VF12, VF13, and VF14: complete repeated blocks for PCI config identity and header fields, BARs, subsystem adapter ID, ROM base, capability pointers, interrupt line/pin, PCIe capability, device/link capability, control, and status registers, second-generation device/link/slot registers, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, AER registers, ATS registers, and ARI registers.
- VF15 partial: identity/header fields through PCIe device/link capability, control, and status, ending partway through `DEVICE_CAP2`.

The macro values are bit positions and masks only. Register addresses, offsets, reset values, access permissions, and read/write behavior are provided elsewhere, most likely in sibling generated NBIO offset headers and hardware documentation.

## Control Flow

There is no C control flow in this chunk. Consumers create control flow externally by reading or writing hardware config registers and using these constants to isolate fields.

The implied hardware flows visible from field naming are:

- PCIe command/status programming, including I/O, memory, bus mastering, parity, SERR, interrupt disable, capability-list status, and error status bits.
- PCIe link and device setup, including payload/read request sizes, relaxed ordering, extended tags, no-snoop, FLR initiation, link retrain/disable, common-clock configuration, ASPM-related controls, link speed, link width, and link-bandwidth notifications.
- MSI/MSI-X setup through message control, address/data, masks, pending bits, table and PBA BAR/offset fields.
- AER observation and policy through uncorrectable/correctable status, mask, severity, header log, TLP prefix log, and ECRC/multi-header capability/control fields.
- ATS and ARI capability/control handling through invalidate queue depth, ATC enable, STU, ARI forwarding, function group, and next-function fields.

## State Represented

The state modeled here is static bitfield layout for NBIO/BIF PCIe virtual-function config space:

- Identity and class state: vendor/device IDs, revision ID, programming interface, subclass, base class, header type, BIST, subsystem vendor ID, and subsystem ID.
- Resource mapping state: six BAR/base-address registers, ROM base address, MSI-X table and PBA offsets/BIR fields.
- PCIe capability state: device capabilities, link capabilities, device/link control, device/link status, second-generation device/link/slot fields, atomic operation support, LTR, OBFF, end-to-end TLP prefix support, completion-timeout controls, and ARI support.
- Interrupt state: legacy interrupt line/pin, MSI enable and multi-message fields, 64-bit/per-vector mask capability, MSI mask/pending words, MSI-X enable/mask/table-size fields.
- Error-reporting state: AER uncorrectable/correctable error status and masks, severity selection, first-error pointer, ECRC generation/check controls, multi-header receipt controls, and header/TLP-prefix logs.
- Translation/routing state: ATS capability/control fields and ARI enhanced capability/control fields.

VF12, VF13, and VF14 are mechanically parallel, which strongly suggests a generated per-VF template. VF15 follows the same pattern but is incomplete within this line range.

## Dependencies

This chunk depends on the broader AMD generated register-header contract:

- C consumers need matching NBIO 6.1 register address/offset definitions to know which config-space register each shift/mask pair applies to.
- Bitfield helpers elsewhere in the driver must combine these constants with register values through masking and shifting; this file does not provide helper macros or accessors by itself.
- Correct semantics depend on PCIe, AER, MSI/MSI-X, ATS, ARI, and AMD NBIO hardware documentation. Names expose likely semantics, but the header does not encode read-only, write-one-to-clear, self-clearing, or reserved-bit behavior.
- Adjacent chunks are required for register definitions split by the requested range boundaries.

## Risks

- Manual edits are high risk because each constant encodes hardware-visible bit positions. A single wrong mask or shift can silently corrupt PCIe config-space programming for a virtual function.
- The range begins mid-register: the earlier `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` comment and lower-field shifts are outside this chunk. A merged report must reconstruct the full VF11 register from the previous chunk.
- The range ends mid-register: `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` has only shifts and the first masks through `ATOMICOP_ROUTING_SUPPORTED_MASK`; the remaining masks continue in the next chunk.
- Repeated VF12/VF13/VF14 blocks are likely generated from one template. A duplicated but subtly wrong field in one VF block would compile cleanly and could affect only that virtual function at runtime.
- The header exposes status, mask, clear-like, enable, and control fields uniformly as constants. Consumer code must know which fields are safe to write and must preserve reserved bits during read-modify-write sequences.
- Multi-bit capability fields such as payload size, link width, port number, completion-timeout range/value, OBFF, table size, BAR indicator, and offsets need external encoding rules; masks alone do not define valid values.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete the start of `BIF_CFG_DEV0_EPF0_VF11_1_PCIE_UNCORR_ERR_STATUS` and the earlier VF11 PCIe/vendor-specific capability blocks.
- Previous chunk: needed to determine whether VF11 has the same full identity, BAR, MSI/MSI-X, vendor-specific, AER, ATS, and ARI sequence as VF12 through VF14.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` and the rest of the VF15 capability/control/status, MSI/MSI-X, vendor-specific, AER, ATS, and ARI definitions.
- External generated headers: needed to pair these shift/mask macros with register offsets and base-index constants.
- External driver users: needed to confirm which fields are actively used by AMDGPU SR-IOV/NBIO code and which exist only as generated hardware-description coverage.


### chunk_ac4de41dc9cb_0016 lines 36792-39259

# Chunk Research: chunk_ac4de41dc9cb_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 36792-39259

## Scope

This chunk is a generated AMD NBIO 6.1 shift/mask header slice. It contains preprocessor constants only: `#define` symbols for register field bit shifts and masks, plus register/address-block comments. There are no C functions, structs, runtime branches, storage objects, or direct MMIO/SMN/PCI accesses in this range.

The visible API surface is the macro namespace used by AMDGPU NBIO, SR-IOV, MXGPU, and Vega power-management code together with matching `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h` headers. Direct include sites visible in this repository include `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, `pm/powerplay/hwmgr/vega12_inc.h`, `amdgpu/psp_v3_1.c` for offsets, and `display/dc/resource/dce120/dce120_resource.c` for offsets.

This range contains 2,148 `#define` lines and 312 comment lines. It starts in the middle of `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2`, after several `*_SHIFT` and early capability mask definitions, and ends at the comment for `PCIE_PERF_COUNT1_SLV_NS_C_CLK` before that register's counter shift/mask definitions.

## APIs And Register Blocks

### VF15 PCIe capability/configuration tail

Lines 36792-37175 finish the `BIF_CFG_DEV0_EPF0_VF15_1` PCI configuration-space macro block for virtual function 15, function 0, endpoint function instance 1:

- Device and link extended capability controls: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot capability/control/status registers.
- MSI and MSI-X capability fields: capability IDs, next pointers, MSI enable/multi-message/64-bit/per-vector-mask fields, MSI address/data/mask/pending fields, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- PCIe vendor-specific enhanced capability and header fields, plus two full-width scratch registers.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four header-log dwords, four TLP prefix-log dwords, ATS enhanced capability/capability/control, and ARI enhanced capability/capability/control.

The error-status groups expose masks for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic egress blocked, and TLP prefix blocked conditions. The same bit names appear in status, mask, and severity registers, so consumers must pair them with the intended register.

### AMDGFX MSI-X table decoder

Lines 37177-37563 define the `nbio_nbif_pciemsix_amdgfx_MSIXTDEC` block for 32 MSI-X vectors:

- `PCIEMSIX_VECT0` through `PCIEMSIX_VECT31` each have `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` registers.
- Low address fields start at bit 2 and use mask `0xFFFFFFFC`, matching MSI-X message-address alignment.
- High address and message-data fields are full-width `0xFFFFFFFF`.
- Each vector control register exposes a single `MASK_BIT` at bit 0.

This is a repeated generated table. The macro pattern is uniform for all 32 vectors, and the actual vector register offsets come from the matching offset header/default tables.

### AMDGFX MSI-X pending-bit array

Lines 37564-37568 define `nbio_nbif_pciemsix_amdgfx_MSIXPDEC`:

- `PCIEMSIX_PBA__PENDING_BITS` is a full-width 32-bit pending-bit window for MSI-X vector pending state.

### Port-specific PCIe directory block

Lines 37570-38671 cover `nbio_pcie_pswusp0_pciedir_p`, the port-side PCIe block:

- Port shell and transmit controls: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_CNTL`, requester ID, vendor data, outstanding non-posted request controls, TX sequence/replay/ACK latency, advertised/initial P/NP/CPL credits, credit status, and FCU thresholds.
- Flow-control and lane status: `PCIE_P_PORT_LANE_STATUS`, `PCIE_FC_P`, `PCIE_FC_NP`, and `PCIE_FC_CPL`.
- Error and RX controls: `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, expected sequence number, RX vendor-specific data, RX control 3, allocated P/NP/CPL credits, physical and transaction error injection, SR-IOV privilege control, and NAK counter.
- Link controller programming: `PCIE_LC_CNTL`, training control, link-width control, N_FTS, `PSWUSP0_PCIE_LC_SPEED_CNTL`, link-controller state registers 0-5, link-management control/status/mask, `PSWUSP0_PCIE_LC_CNTL2`, bandwidth-change control, CDR, lane control, LC control 3-7, forced coefficients, best equalization settings, forced equalization request coefficients, strap controls, L1 PM substates, port order, and BCH ECC control.

The fields represent low-level PCIe link bring-up, equalization, width/speed negotiation, credit accounting, error handling, and diagnostics. This header only defines bit layouts; it does not encode required training sequences, polling, or reset ordering.

### Global PCIe directory block

Lines 38674-39259 begin `nbio_pcie_pciedir`, the non-port-specific PCIe block:

- General registers: `PCIE_RESERVED`, `PCIE_SCRATCH`, NAK counters, `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, TX tracking address/control/status, bandwidth by unit ID, `PCIE_CNTL2`, and `PCIE_RX_CNTL2`.
- Attribute and CI/bus controls: `PCIE_TX_F0_ATTR_CNTL`, `PCIE_TX_SWUS_ATTR_CNTL`, `PCIE_CI_CNTL`, and `PCIE_BUS_CNTL`.
- Additional link-controller state/status: `PCIE_LC_STATE6` through `PCIE_LC_STATE11`, `PCIE_LC_STATUS1`, `PCIE_LC_STATUS2`, `PCIE_LC_PM_CNTL`, and `PCIE_LC_PORT_ORDER_CNTL`.
- Diagnostics and sideband interfaces: write-protect control, RX/TX last-TLP dword windows, I2C register address/data expansion, config control, `PCIE_P_CNTL`, buffer/decoder/misc status, L0s FTS detect, RX action/drop/unsupported-request controls, SDP control, and SWUS slave attribute override control.
- Performance counter setup starts at `PCIE_PERF_COUNT_CNTL` and continues through `PCIE_PERF_COUNT0_SLV_NS_C_CLK` in this chunk. It includes global counter enable/shadow/reset, event selectors, high counter nibbles, and 32-bit counter windows for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, and the first visible SLV_NS_C_CLK counter.

The line range ends before the body of `PCIE_PERF_COUNT1_SLV_NS_C_CLK` and before event port-selection registers.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by code that includes this header and uses register helper macros or direct bit operations to combine `*_SHIFT` and `*_MASK` symbols with offsets from `nbio_6_1_offset.h`.

The implicit hardware flows represented by field names include:

- PCIe capability programming for VF15: link speed control/status, MSI/MSI-X setup, AER status/masking/severity, ATS, and ARI.
- MSI-X interrupt flow: program vector message address/data, mask or unmask individual vectors, and inspect pending bits.
- PCIe transmit/receive flow: requester IDs, outstanding requests, sequence numbers, replay timers, ACK latency, flow-control credits, NAK counters, packet drop/UR policy, and last-TLP capture.
- Link-controller flow: training enable, lane-width/speed negotiation, equalization coefficients, L1 PM substates, link-management interrupts/status, and port-order/lane controls.
- Error and diagnostic flow: error injection controls, credit error state, BCH ECC controls, buffer/decoder/deskeW/symbol-unlock status, and AER status/mask/severity bits.
- Performance-counter flow: select events, enable/reset global counters, capture high/low counter values, and choose clock-domain-specific counters.

Ordering constraints, write-one-to-clear semantics, self-clearing bits, and polling requirements are not represented by these constants.

## State

This chunk defines immutable compile-time constants. The runtime state represented by the constants falls into several groups:

- Configuration state: PCIe link target speed/compliance/deemphasis, MSI/MSI-X enable and vector mask bits, AER masks/severity, ATS/ARI enable fields, TX/RX policy overrides, outstanding request limits, credit thresholds, link training/equalization controls, L1 PM substate timers, bus/config controls, SDP/SWUS attributes, and performance-counter event selection.
- Live status state: link status/equalization status, AER correctable and uncorrectable status, MSI/MSI-X pending state, TX/RX credit status, port lane status, NAK counters, LC state/status registers, link-management status, RX/TX last-TLP windows, buffer/decoder/misc physical-layer status, and performance-counter values.
- Interrupt/error state: correctable and uncorrectable PCIe error bits, link-management interrupt/mask/control fields, error injection enables, RX drop/unsupported-request handling controls, and status bits for replay/credit/decoder/overflow conditions.
- Data/value windows: MSI/MSI-X message addresses and data, header/TLP-prefix logs, vendor scratch/data registers, TX tracking addresses, full-width last-TLP capture dwords, I2C expanded register data, and per-clock-domain performance counters.

Because all symbols are untyped preprocessor constants, consumers must use the correct register width and must not mix same-named field concepts across status, mask, control, and severity registers.

## Dependencies

- Depends on matching NBIO 6.1 offset/default/SMN headers for register addresses, default values, and access domains: `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h`.
- Depends on AMDGPU register helper conventions that token-paste register names and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
- Directly included by NBIO/MXGPU/Vega code visible in this repository, including `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h`.
- Depends on PCIe and MSI/MSI-X hardware semantics from NBIO 6.1 specifications. The generated naming overlaps with other ASIC generations and with NBIF/PCIE headers, so generation consistency matters.
- Depends on adjacent chunks for complete boundary registers: the first visible register starts before this range, and the last visible register continues after this range.

## Risks

- The chunk starts mid-register. `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2` shift definitions and early masks are before line 36792, so this chunk alone is incomplete for that register.
- The chunk ends on the `PCIE_PERF_COUNT1_SLV_NS_C_CLK` comment; its `COUNTER1` shift and mask definitions are after line 39259.
- Repeated generated blocks create copy/generation risk. The 32 `PCIEMSIX_VECT<n>` groups are uniform, and a single bad mask or offset pairing could affect one interrupt vector while compiling normally.
- Field names such as `*_MASK` can produce macro names ending in `_MASK_MASK` when the hardware field itself is a mask field. This is expected in generated AMD headers but easy to misread in manual code.
- Full-width and high-bit masks such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFF000000L` require unsigned 32-bit register handling. Signed intermediates or narrower types can cause truncation or sign-extension bugs.
- Error status, clear, injection, reset, and enable bits may have write-side effects not visible in this header. Treating them as ordinary read/modify/write fields can break PCIe error handling or link training.
- Cross-generation macro collisions are possible because many PCIE register/field names are reused in `bif`, `nbif`, `nbio`, and `pcie` generated headers. Include ordering and ASIC-specific tables must keep the intended generation selected.
- Manual edits to this generated file are fragile because offset, default, and related mask headers must remain synchronized with the same hardware source data.

## Unresolved Cross-Chunk References

- Lines before 36792 contain the start of `BIF_CFG_DEV0_EPF0_VF15_1_DEVICE_CAP2`, including capability `*_SHIFT` definitions and masks through `ATOMICOP_ROUTING_SUPPORTED_MASK`.
- Earlier chunks likely contain the preceding VF15 PCI config registers, including the first part of the PCIe capability, device, link, and slot structures.
- Lines after 39259 contain the `PCIE_PERF_COUNT1_SLV_NS_C_CLK` shift/mask definitions and the following performance-counter event port-selection registers.
- Runtime sequencing for NBIO 6.1 link training, MSI/MSI-X programming, AER handling, SR-IOV/MXGPU setup, performance-counter use, and register access domain selection must be resolved in consuming source files such as `nbio_v6_1.c`, `mxgpu_ai.c`, Vega powerplay includes, and any shared AMDGPU register helper code.


### chunk_f22661665d91_0017 lines 39260-41619

# Chunk Research: chunk_f22661665d91_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 39260-41619

## Scope

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment. It exports only C preprocessor constants: every visible API is a `#define` for a register field shift or mask, using the local convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask.
- Register comment markers such as `//PCIE_PRBS_MISC` and `//DWC_E12MP_PHY_X4_NS_X4_0_SUP_DIG_REFCLK_OVRD_IN` group the following field constants.

There are no functions, structs, enums, inline helpers, runtime statements, includes, or local storage in this range.

## API Surface

The chunk begins with the tail of `PCIE_PERF_COUNT1_SLV_NS_C_CLK`, exposing `COUNTER1` shift and full 32-bit mask. It then defines PCIe performance counter selection and counter registers:

- `PCIE_PERF_CNTL_EVENT0_PORT_SEL` and `PCIE_PERF_CNTL_EVENT1_PORT_SEL` select event ports for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, SLV_NS_C_CLK, and TXCLK2 nibbles.
- `PCIE_PERF_CNTL_TXCLK2` carries `EVENT0_SEL`, `EVENT1_SEL`, and upper-byte counter fields.
- `PCIE_PERF_COUNT0_TXCLK2` and `PCIE_PERF_COUNT1_TXCLK2` expose full-width 32-bit counter fields.

The PCIe PRBS block exports masks and shifts for pseudo-random bit sequence diagnostics:

- `PCIE_PRBS_CLR`, `PCIE_PRBS_STATUS1`, `PCIE_PRBS_STATUS2`, and `PCIE_PRBS_FREERUN` cover clear, polarity, error status, lock status, bit-count done, and freerun lane bitfields.
- `PCIE_PRBS_MISC` covers PRBS enable, test mode, user-pattern toggle, 8-bit selection, comma count, lock count, data rate, and error-check mask.
- `PCIE_PRBS_USER_PATTERN`, `PCIE_PRBS_LO_BITCNT`, `PCIE_PRBS_HI_BITCNT`, and `PCIE_PRBS_ERRCNT_0` through `_15` expose pattern, bit count, and per-lane error counters.

The software reset block defines command, status, control, and write-enable fields:

- `SWRST_COMMAND_STATUS` covers reconfigure/atomic reset control bits, completion/wait state, upstream/downstream software link resets, config-only and PHY-calibration reset modes, and link reset type encodings.
- `SWRST_GENERAL_CONTROL` enables reconfigure and atomic reset behavior, reset timing, link-up wait behavior, register-idle blocking, config transfer mode, PCS hold bypass, MP1 crossfire lockdown, and SDP reset ignore.
- `SWRST_COMMAND_0` and `SWRST_COMMAND_1` expose reset command bits for port config resets, BIF0 global/calib/core/register/PHY/sticky/config resets, PCS reset bits 0-15, AXI/config/LNC/monitor/HLTR/CPM/PHY resets, clock switching, and strap toggling.
- `SWRST_CONTROL_0` through `_5` provide parallel reset-control enable families: `RCEN`, `ATEN`, and write-enable forms for the same port, BIF0, PCS, AXI, config, LNC, monitor, HLTR, CPM, PHY, and strap-valid fields.
- `SWRST_CONTROL_6` exposes training-hold bits `HOLD_TRAINING_A` through `HOLD_TRAINING_K`.
- `SWRST_EP_COMMAND_0` and `SWRST_EP_CONTROL_0` expose endpoint config-only, hot-reset, link-down-reset, and link-disable-reset command/enable fields.

Additional NBIO/SMU-related register masks in this chunk include:

- `CPM_CONTROL` for LCLK/TXCLK/refclk clock gating, latency controls, receiver-detect clock, CLKREQb ungate, and spare fields.
- `SMN_APERTURE_ID_A` and `_B` for SMU, PCS, IOHUB, and NBIF aperture IDs.
- `RSMU_MASTER_CONTROL`, `RSMU_SLAVE_CONTROL`, `RSMU_POWER_GATING_CONTROL`, `RSMU_BIOS_TIMER_CMD`, and `RSMU_BIOS_TIMER_CNTL`.
- `LNCNT_CONTROL`, `CFG_LNC_WINDOW_REGISTER`, `LNCNT_QUAN_THRD`, `LNCNT_WEIGHT`, `LNC_TOTAL_WACC_REGISTER`, `LNC_BW_WACC_REGISTER`, and `LNC_CMN_WACC_REGISTER`.
- `SMU_INT_PIN_SHARING_PORT_INDICATOR` and `SMU_PCIE_FENCED1_REG`.
- `SMU_PCIE_FENCED2_REG` appears only as a comment marker with no field macros visible before the next address block marker.

At line 39952 the chunk enters the address block `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns0_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`. The visible DWC E12MP PHY x4 namespace exports masks for supervisor digital, supervisor analog, RTUNE, lane0 ASIC, TX power, RX power, RX VCO calibration, RX alignment, LBERT, CDR/DPLL, and early RX adaptation-control registers. Major groups include:

- Identification and reference clock override: `SUP_DIG_IDCODE_LO`, `SUP_DIG_IDCODE_HI`, `SUP_DIG_REFCLK_OVRD_IN`.
- MPLLA/MPLLB override and ASIC-input programming: `MPLLA_B_DIV_CLK_OVRD_IN`, `MPLLA_OVRD_IN_0..2`, `MPLLB_OVRD_IN_0..2`, `MPLLA_ASIC_IN_0..2`, `MPLLB_ASIC_IN_0..2`, and `MPLLA_B_DIV_CLK_ASIC_IN`.
- Supervisor override/status and level control: `SUP_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `ASIC_IN`, `LVL_ASIC_IN`.
- Analog override/status for PLLs and tuning: `ANA_MPLLA_OVRD_OUT`, `ANA_MPLLB_OVRD_OUT`, `ANA_RTUNE_OVRD_OUT`, `ANA_RX_TERM_OVRD_OUT`, `ANA_STAT`, and `SUP_ANA_*` MPLLA/MPLLB/RTUNE/switch/bandgap registers.
- MPLL power control, calibration, status, timing thresholds, coarse tuning, skip-calibration, and SSC frequency/phase registers for both MPLLA and MPLLB.
- RTUNE configuration, status, set values, and observed values for RX, TXDN, and TXUP.
- Lane0 ASIC override/input/output groups for lane, TX, RX, RX EQ, RX CDR/VCO, and associated outputs.
- Lane0 TX and RX power-state and power-up timing fields, lane BERT controls, RX VCO calibration controls/status, RX alignment/XAUI comma mask, RX LBERT control/error count, CDR controls/status, DPLL frequency/bounds, and RX adaptation-control config registers `ADPT_CFG_0` through the beginning of `ADPT_CFG_8`.

## Control Flow

There is no executable control flow in this chunk. Control is represented declaratively by register field names and bit assignments. Runtime users elsewhere will combine these constants with register read/modify/write helpers, typically by shifting field values by `__SHIFT` and constraining or extracting them with `_MASK`.

The only ordering signal inside this chunk is source ordering: related `_SHIFT` definitions precede their corresponding `_MASK` definitions under each register comment. The transition from NBIO/PCIe-facing registers to DWC PHY registers is marked by the address-block comment at line 39952.

## State

This header chunk does not allocate or mutate software state. It describes hardware state layouts:

- 32-bit NBIO/PCIe registers dominate the performance, PRBS, reset, CPM, SMN, RSMU, LNCNT, and SMU groups.
- The DWC E12MP PHY address block mostly exposes 16-bit register layouts, visible through `0xFFFFL`, `0xFC00L`, `0xE000L`, and similar 16-bit masks.
- Several fields represent hardware status rather than writable control, including PRBS lock/error state, reset completion/wait state, MPLL power/calibration state, RTUNE status, RX VCO status, CDR status, and LBERT error count.
- Many fields are explicitly reserved, especially in the DWC PHY section. These constants document reserved bit positions but do not imply that software should write nonzero values there.

## Dependencies

This chunk has no textual include dependencies of its own, but it depends on the larger generated header contract:

- Consumers need matching register address definitions from adjacent AMD NBIO 6.1 headers, commonly the paired offset/header files for this ASIC register block.
- The symbols are intended for AMDGPU/DRM low-level register access code that already knows the target MMIO/SMN address, register width, and access sequencing.
- The DWC E12MP PHY fields are tied to the address block named in the comment. Correct use depends on the corresponding address map and lane/instance selection, which are outside this chunk.
- Macro names must remain synchronized with any generated register accessor code or scripts that construct names from register and field identifiers.

## Risks

- The line range starts in the middle of `PCIE_PERF_COUNT1_SLV_NS_C_CLK`; the register comment and any preceding related fields are outside this chunk.
- The line range ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_0_LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8`; only the `__SHIFT` fields are visible here, while corresponding masks likely continue in the next chunk.
- Because these are raw register bit definitions, a wrong shift or mask can silently corrupt unrelated hardware bits during read/modify/write operations.
- Reserved-field masks are exported like normal fields. Call sites must avoid treating reserved bits as usable controls unless the hardware programming guide says otherwise.
- Several reset and clock/power-control fields can affect PCIe link training, PHY state, fabric resets, or SMU/BIOS interactions. Misuse can produce link loss, hangs, or platform-dependent behavior.
- The generated naming convention includes very long macro names. Manual edits or ad hoc string generation in consumers are prone to typo-driven build failures.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `PCIE_PERF_COUNT1_SLV_NS_C_CLK` register block and for the register/address definitions preceding line 39260.
- Previous chunks likely contain earlier PCIe performance counter groups for TXCLK, MST, and slave clocks that pair with the event-port selectors visible here.
- The empty `SMU_PCIE_FENCED2_REG` marker may be intentional if the register has no generated fields, but confirmation requires adjacent source or generator context.
- Next chunk context is needed for the rest of `DWC_E12MP_PHY_X4_NS_X4_0_LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8`, including masks for the visible `DFE1_MU`, `DFE2_MU`, `DFE3_MU`, `DFE4_MU`, `DFE5_MU`, and reserved fields.
- Later chunks likely continue lane0 RX adaptation controls and may define equivalent lane1-lane3 or additional PHY instance macros that consumers use alongside this lane0 subset.


### chunk_03a5323ffaa5_0018 lines 41620-43995

# Chunk Research: chunk_03a5323ffaa5_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 41620-43995

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header section. It contains only preprocessor constants for Synopsys `DWC_E12MP_PHY_X4_NS_X4_0` PCIe PHY lane registers: `__SHIFT` bit positions and `_MASK` bit ranges, mostly for 16-bit PHY registers. There are no C functions, structs, enums, conditionals, or executable statements.

The slice starts inside `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` with the mask half of that register group, covers the rest of `LANE0` RX adaptation/stat/analog definitions, then covers the beginning and middle of `LANE1` through `LANE1_ANA_TX_ALT_BUS`. It ends before the final two masks for that `ALT_BUS` group and before later lane 1 analog TX/RX groups.

## APIs and Macro Surface

The API surface is the macro namespace consumed by AMDGPU register access code and generated register helper macros. Callers combine companion address macros with these field names to encode register writes and decode register reads.

- Lines 41620-41756 finish `LANE0_DIG_RX_ADPTCTL` fields. These include DFE adaptation step-size masks from `ADPT_CFG_8`, error slicer initialization, reset bits for ATT/VGA/CTLE/TAP1 adaptation, adaptation status fields for ATT, VGA, CTLE, DFE taps 1-5, VDAC offsets for even/odd high/low data/error/bypass paths, slicer control, and error slicer level fields.
- Lines 41757-41906 define `LANE0_DIG_RX_STAT` control and result fields: load/start, data mask, pattern match controls, statistic source/correlation selection, counter enables, sample count, statistic counters 0-6, comparator clock control, additional match controls, and counter selection.
- Lines 41907-42171 expose `LANE0_DIG_ANA` digital-to-analog override/status registers. These cover TX override outputs, TX termination and equalization overrides, RX control/power/VCO overrides, RX calibration DAC/mux controls, AFE attenuation/VGA/CTLE, scope, slicer controls, IQ phase/sense controls, self-clear disables, analog update enables, and analog status readback.
- Lines 42172-42538 expose lower-level `LANE0_ANA` TX/RX analog control masks: TX override measurement, power override, alternate bus, ATB selectors, vboost, termination code, iboost, override clock, miscellaneous TX controls, RX ATB/IQ skew, DCC override, RX power controls, register-reference/measurement muxing, CDR/AFE, calibration muxes, termination, slicer, and ATB/VREG controls.
- Lines 42539-42862 begin `LANE1_DIG_ASIC` lane interface and override/ASIC signal definitions. These include lane loopback enables, TX/RX override inputs and outputs, TX/RX ASIC input mirrors, RX equalization override and ASIC fields, CDR/VCO ASIC input fields, and RX override equalization extensions.
- Lines 42863-43297 define `LANE1` TX/RX power, LBERT, VCO calibration, CDR, DPLL, and frequency bound fields. The repeated TX and RX P-state groups (`P0`, `P0S`, `P1`, `P2`) expose analog and digital enable/reset bits; timing groups expose power-up delays; status groups expose VCO FSM/frequency/counter state.
- Lines 43298-43677 define `LANE1_DIG_RX_ADPTCTL` and `LANE1_DIG_RX_STAT`, mirroring the lane 0 adaptation and statistic pattern with lane 1 prefixes.
- Lines 43678-43995 define `LANE1_DIG_ANA` override/status fields and the first three `LANE1_ANA_TX_*` groups: TX override measurement, TX power override, and most of TX alternate bus.

## Control Flow and Data Flow

There is no runtime control flow in this chunk. Compile-time data flow is token based:

1. Driver code selects a register field by name.
2. Register helper macros concatenate the register and field tokens to this header's `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
3. The shift/mask pair is used to place a software value into the correct hardware bit range or extract a value from a raw MMIO register read.

Most register groups are regular pairs: all fields first get `__SHIFT` defines, followed by matching `_MASK` defines. The chunk also contains many repeated lane 0/lane 1 layouts, where identical field semantics are distinguished only by the `LANE0` or `LANE1` token.

## State Represented

The state represented here is hardware register state, not C object state:

- RX adaptation state: adaptation startup, step sizes, reset bits, ATT/VGA/CTLE/DFE status codes, DFE tap values, slicer levels, VDAC offsets, and bypass/error paths.
- RX statistic state: pattern masks, comparator settings, statistic source selection, sample counters, statistic counters, valid-loss handling, clock enables, and correlation controls.
- TX/RX lane interface state: ASIC-side request/acknowledge, reset, invert, data-enable, power-state, rate, width, loopback, RX detect, equalization, and override-enable fields.
- Power management state: TX/RX P-state enables, analog power sequencing, VCO/DPLL reset and calibration controls, power-up timing values, fast-wait bypasses, and low-power disable controls.
- PHY calibration and analog state: VCO calibration controls/status, CDR phase/frequency gain controls, DPLL frequency bounds, analog AFE/VGA/CTLE controls, calibration muxes and DACs, scope/slicer/IQ controls, termination, vboost, iboost, alternate test bus, and measurement controls.
- Diagnostic/readback state: LBERT mode/error counters, analog status bits, VCO FSM/final counter flags, RX loss-of-signal, calibration result, and scope data.

## Dependencies

This header depends on companion NBIO 6.1 register address/default headers, including the address symbols and reset defaults for the same `DWC_E12MP_PHY_X4_NS_X4_0` lane registers. The chunk is meaningful only with the AMDGPU/NBIO register access infrastructure that maps these generated names to MMIO addresses and uses shift/mask pairs consistently.

The visible definitions also depend on adjacent generated sections for complete register groups and for repeated lane patterns. Lane 1 mirrors many lane 0 groups, so comparing across chunks is useful for detecting generation drift or lane-specific omissions.

## Risks and Edge Cases

- Boundary incompleteness: line 41620 starts after the `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` `__SHIFT` constants, and line 43995 stops before all masks for `LANE1_ANA_TX_ALT_BUS`.
- Generated macro drift: these constants must match the hardware register specification and companion address header. Manual edits can compile cleanly while programming the wrong PHY bit.
- Pairing assumptions: register helper macros usually expect both `__SHIFT` and `_MASK` symbols. Missing one half, changing a suffix, or crossing a chunk boundary without the paired macro can break token concatenation.
- Repeated-lane consistency: lane 0 and lane 1 groups are nearly identical but not textually adjacent for the whole file. A generation error could affect only one lane and be hard to catch by local inspection.
- Reserved-bit handling: many groups expose `RESERVED_*` masks. Callers should avoid writing reserved fields unless the generated programming sequence explicitly requires preserving or clearing them.
- Width assumptions: masks mostly use 16-bit values with `L` suffixes. Callers should still treat them through the register helper layer to avoid signedness or field-width mistakes in ad hoc arithmetic.
- Hardware sequencing sensitivity: power, reset, VCO calibration, CDR, DFE adaptation, and self-clear-disable fields likely have ordering requirements outside this header. The masks alone do not document safe sequencing.

## Unresolved Cross-Chunk References

- `LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8` begins in the previous chunk at lines 41613-41619 with the missing shift definitions for `DFE1_MU` through `DFE5_MU` and `RESERVED_15_15`.
- Earlier `LANE0` digital ASIC, TX/RX power, VCO calibration, CDR/DPLL, and the first adaptation config groups are outside this range and are needed for a full lane 0 lifecycle view.
- `LANE1_ANA_TX_ALT_BUS` continues after this range at lines 43996-43997 with `jtag_data_reg_MASK` and `RESERVED_15_8_MASK`.
- Later chunks continue `LANE1_ANA_TX_ATB1`, `ATB2`, vboost, termination, iboost, TX/RX misc, RX calibration, termination, slicer, and ATB/VREG groups.
- Companion NBIO 6.1 address and default headers are required to map these field macros to concrete MMIO offsets and reset values.


### chunk_516a7229cc80_0019 lines 43996-46361

# Chunk Research: chunk_516a7229cc80_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 43996-46361

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It does not define C functions, structs, enums, or executable control flow. Its API surface is preprocessor-only: register field macros named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, mostly for `DWC_E12MP_PHY_X4_NS_X4_0` PCIe/PHY lane registers.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_LANE1_ANA_TX_ALT_BUS` and continues through lane-1 analog TX/RX fields, most of lane-2 digital/analog PHY fields, and the beginning of lane-3 digital ASIC fields. It ends on the comment introducing `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`, before that register's field macros.

## APIs and Exported Macros

The macros in this chunk are consumed by including `nbio_6_1_sh_mask.h`, typically alongside `nbio_6_1_offset.h` and sometimes `nbio_6_1_default.h`. In this repository those headers are included by AMDGPU/NBIO and power-management code such as `amdgpu/nbio_v6_1.c`, `amdgpu/mxgpu_ai.c`, `amdgpu/psp_v3_1.c`, and Vega powerplay include files. The specific PHY lane macros visible here appear primarily as generated register metadata; representative searches found matching default-value entries in `nbio_6_1_default.h` but no obvious direct in-tree runtime use for the sampled PHY-lane field names.

The exported macro groups in this line range include:

- Tail of lane-1 analog TX alternate bus: `LANE1_ANA_TX_ALT_BUS` mask macros for `jtag_data_reg` and reserved bits.
- Lane-1 analog TX control and measurement: `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_VBOOST`, `ANA_TX_TERM_CODE_DN`, `ANA_TX_TERM_CODE_UP`, `ANA_TX_IBOOST_CODE`, `ANA_TX_OVRD_CLK`, and `ANA_TX_MISC`.
- Lane-1 analog RX control, measurement, and termination: `ANA_RX_ATB_IQSKEW`, `ANA_RX_DCC_OVRD`, `ANA_RX_PWR_CTRL1`, `ANA_RX_ATB_REGREF`, `ANA_RX_CDR_AFE`, `ANA_RX_PWR_CTRL2`, `ANA_RX_MISC_OVRD`, `ANA_RX_CAL_MUXA`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, `ANA_RX_CAL_MUXB`, `ANA_RX_TERM`, `ANA_RX_SLC_CTRL`, and `ANA_RX_ATB_VREG`.
- Lane-2 digital ASIC override and ASIC-facing registers: `DIG_ASIC_LANE_OVRD_IN`, TX/RX override input/output registers, TX/RX ASIC input/output registers, RX EQ input registers, and RX CDR/VCO ASIC input/output registers.
- Lane-2 digital TX power control: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_3`, and `DIG_TX_LBERT_CTL`.
- Lane-2 digital RX power, VCO, CDR, DPLL, adaptation, and statistics: RX P-state fields, RX power-up timing/control, VCO calibration controls/timers/status, XAUI common mask, RX LBERT controls/errors, CDR control/status, DPLL frequency/bounds, `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/config/status fields, DFE tap and slicer status/offset fields, statistic match/control/count registers, and calibration comparator clock control.
- Lane-2 digital-to-analog override/status registers: TX analog override, TX termination/equalization override outputs, RX analog control/power/VCO override outputs, RX calibration/DAC/scope/slicer/IQ signal controls, and analog status registers.
- Lane-2 analog TX/RX register mirror similar to lane 1: TX override/ATB/vboost/term/iboost/clock/misc fields, then RX ATB/DCC/power/regref/CDR/calibration/termination/slicer/vreg fields.
- Beginning of lane-3 digital ASIC register set: lane override, TX override, RX override, EQ override, TX/RX ASIC input/output fields, and the full `LANE3_DIG_ASIC_RX_EQ_ASIC_IN_0` macro set.

All fields in this chunk are 16-bit register slices with masks such as `0x0001L`, `0x00FEL`, `0x7FFFL`, or `0xFFFFL`. Shift values are hex constants matching the low bit position of the mask.

## Control Flow

There is no executable control flow in this chunk. The effective "flow" is data declaration order:

1. A comment names a register.
2. One or more `__SHIFT` macros define bit positions.
3. Corresponding `_MASK` macros define the field width and occupied bits.
4. The pattern repeats for the next register.

Runtime behavior is external: callers include this header and use the masks/shifts with MMIO or SMN register addresses from the companion offset header. This chunk therefore supplies bitfield contracts for register read/modify/write code but does not itself perform register access, validation, locking, or sequencing.

## State and Hardware Semantics

The state represented here is hardware register state for Synopsys/AMD `DWC_E12MP_PHY_X4_NS_X4_0` PHY lanes:

- Lane-1 analog state covers TX boost/current/termination/clocking and RX analog measurement, CDR/AFE, power, loopback, calibration mux, slicer, termination, and ATB/vreg observation paths.
- Lane-2 has the broadest coverage in this chunk. It includes ASIC-facing control state (`RESET`, `REQ`, `LPD`, `PSTATE`, `RATE`, `WIDTH`, `MPLLB_SEL`, `DETECT_RX_REQ`, `DISABLE`), override enable/ack state, TX/RX equalization values, VCO calibration counters/status, RX adaptation thresholds and gains, DFE tap status, statistic counters, and digital-to-analog override outputs.
- Lane-3 begins the same digital ASIC pattern as lane 2, including TX/RX override fields, TX/RX ASIC state, RX EQ override/input fields, and status output fields such as `ACK`, `LOS`, `VALID`, and `ADAPT_STS`.

Many fields named `RESERVED_*`, `NC*`, or `RESERVED_15_*` are explicitly exposed as masks. These are part of the generated register layout but should generally be preserved or written according to hardware documentation rather than treated as free software state.

## Dependencies

Primary dependencies are implicit companion generated headers:

- `nbio_6_1_offset.h` supplies the register addresses corresponding to these field names.
- `nbio_6_1_default.h` supplies default values for many of the same `smnDWC_E12MP_PHY_X4_NS_X4_0_*` registers.
- AMDGPU register helper macros elsewhere in the driver tree typically combine register addresses, masks, and shifts for MMIO/SMN access.

The chunk depends on the global include guard and license/header content at the top of `nbio_6_1_sh_mask.h`, outside this range. No local includes or conditional compilation appear in this chunk.

## Risks and Invariants

- Generated-name stability is critical. A single typo in a macro name, field suffix, or lane number would silently break downstream register code at compile time or cause callers to use the wrong lane/field.
- Shift/mask consistency is the main correctness invariant. For each field, the mask must align with the shift and field width. Examples include multi-bit fields such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `RX_VCO_LD_VAL`, DFE taps, adaptation thresholds, and statistic counters.
- Reserved-bit masks should not encourage indiscriminate writes. Callers doing read/modify/write must avoid changing reserved bits unless hardware documentation requires it.
- Lane duplication increases copy-generation risk. Lane-2 analog fields mirror lane-1 patterns, and lane-3 starts a mirror of lane-2 digital ASIC fields. Cross-lane differences such as override-enable fields versus plain ASIC input fields must remain intentional.
- Hardware power/training fields are high impact. Incorrect values for TX/RX P-state bits, VCO calibration, CDR/DPLL settings, equalization, or RX adaptation can affect link training, stability, signal integrity, or device bring-up.
- This header has no type safety. All safety depends on callers pairing the right address macro with the right field macros and preserving the correct 16-bit register semantics.

## Unresolved Cross-Chunk References

- The chunk starts at lines 43996-43997 with the last two mask definitions for `DWC_E12MP_PHY_X4_NS_X4_0_LANE1_ANA_TX_ALT_BUS`; that register's comment and preceding shift/mask definitions are in the previous chunk.
- The lane-1 sequence itself began before this chunk, so earlier lane-1 digital/analog context and any offset/default definitions must be resolved from adjacent chunks or companion headers.
- The chunk ends at line 46361 on the comment for `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`; the field macros for that register and the rest of the lane-3 digital/analog register set continue in the next chunk.
- Register addresses, default values, and access semantics are not present here. They must be resolved from `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and the AMDGPU code that performs register reads/writes.


### chunk_8715533a619c_0020 lines 46362-48876

# Chunk Research: chunk_8715533a619c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 46362-48876

## Scope

This chunk is a generated-style AMD NBIO 6.1 shift/mask header slice for PCIe PHY register fields. It contains C preprocessor constants only. The visible API items are `#define` macros ending in `__SHIFT` or `_MASK`, grouped under register-name comments such as `//DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0`.

The range starts inside the already-open `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1` field list and ends inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21`, with that final register missing its `DATA_MASK` in this chunk. Inside those boundaries it covers the rest of PHY x4 instance 0 lane 3 digital RX/TX and analog control/status field masks, then the beginning of common raw memory banks `CMN2` and `CMN3`.

The chunk contributes 2,029 `#define` lines across 487 visible register prefixes. It has no functions, structs, enums, include directives, include guards, or executable statements.

## APIs And Data Defined

- Lane 3 ASIC RX interface fields: `DIG_ASIC_RX_EQ_ASIC_IN_1`, `DIG_ASIC_RX_CDR_VCO_ASIC_IN_0/1`, `DIG_ASIC_RX_ASIC_OUT_0`, and override equalizer inputs `DIG_ASIC_RX_OVRD_EQ_IN_2/3`. These expose CTLE/DFE tap settings, VCO load/reference values, acknowledge/loss/valid/adaptation status bits, and DFE tap override fields.
- Lane 3 TX power-control fields: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, and `P2` plus `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_3`. These define per-P-state reference generator, VCM hold, analog/digital clock, reset, serial, data, and RX-detect enable bits, plus power-up timing fields.
- Lane 3 RX power-control fields: `DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, and `P2`, `RX_PWRUP_TIME_0` through `RX_PWRUP_TIME_2`, and `RX_PWRUP_CTL_0`. These cover LOS, AFE, clock regulator, DIV16P5, analog clock/DCC/deserializer/CDR enables, VCO reset/calibration/continuous-calibration controls, digital clock enable, and RX timing/override timing controls.
- Lane 3 RX VCO calibration fields: `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_0/1/2`, `RX_VCO_CAL_TIME_0/1`, and `RX_VCO_STAT_0/1/2`. Visible fields include calibration enable/mode/select controls, threshold/status limits, accumulation/count values, reference/VCO load values, and done/error flags.
- Lane 3 RX CDR/DPLL and LBERT fields: `DIG_RX_LBERT_CTL`, `DIG_RX_LBERT_ERR`, `DIG_RX_CDR_CDR_CTL_0` through `CTL_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, and `DIG_RX_DPLL_FREQ_BOUND_0/1`. These define loopback BERT mode/pattern/error counter controls, CDR/DPLL coefficients, lock/status flags, frequency readback, and frequency bounds.
- Lane 3 RX adaptation fields: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `ADPT_CFG_9`, `RST_ADPT_CFG`, and status registers for ATT/VGA/CTLE/DFE taps 1-5. They expose adaptation enable, thresholds, skip/preset/hold behavior, compare/idle/update controls, per-tap status values, and adaptation reset settings.
- Lane 3 slicer and DFE offset fields: even/odd high/low data VDAC offsets, error slicer level, bypass VDAC offsets, and even/odd slicer controls are represented as 16-bit or small packed fields.
- Lane 3 RX statistic/match fields: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, and `CAL_COMP_CLK_CTL`. These provide pattern/statistic match controls, masks, counters, sampled counts, and clock/calibration compare controls.
- Lane 3 digital-to-analog override/status fields: `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, and `DIG_ANA_STATUS_*` groups define override outputs, selected override values, analog TX equalization, RX control/power/VCO overrides, RX DAC/calibration/scope/slicer/IQ controls, and digital-visible analog status.
- Lane 3 analog register fields: `LANE3_ANA_TX_*` and `LANE3_ANA_RX_*` groups expose analog test bus, override measurement, TX power/term/boost/clock/misc controls, RX ATB/IQ skew/DCC/power/CDR/mux/term/slicer/VREG controls, and related override-select/value fields.
- RAW common memory fields: `RAWCMN_DIG_MEM_CMN2_B0` through `CMN2_B7` are complete for `R0` through `R31`, each with `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`. `RAWCMN_DIG_MEM_CMN3_B0` and `CMN3_B1` are also complete for `R0` through `R31`; `CMN3_B2` is visible from `R0` through the `R21` shift line only.

## Control Flow

There is no runtime control flow in this chunk. The macros become compile-time constants for driver code that writes, reads, or updates NBIO/PCIe PHY registers.

The typical consuming flow is:

1. AMDGPU NBIO or powerplay code includes `nbio_6_1_sh_mask.h` through local include wrappers.
2. Register-access helpers combine a register address macro, a field `__SHIFT`, and a field `_MASK`.
3. Callers encode values by shifting into place and masking, or decode hardware values by masking and shifting down.
4. Hardware-side behavior changes when consumers program the resulting MMIO or SMN register values.

Because the file is declarative, any behavioral effect is indirect. A wrong constant can make otherwise-correct driver code touch the wrong bit in a PCIe PHY lane, status register, calibration control, adaptation control, or raw PHY memory word.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define how consumers address bitfields in 16-bit-looking PHY registers stored in wider C integer constants.
- Visible controlled hardware state includes lane 3 TX/RX power state sequencing, RX VCO calibration, CDR/DPLL tracking, equalizer/adaptation controls, test/status counters, TX/RX analog override selection, and raw common PHY memory contents.
- Visible status data includes RX ASIC `ACK`, `LOS`, `VALID`, `ADAPT_STS`; RX VCO calibration status/done/error fields; CDR status; adaptation status for ATT/VGA/CTLE/DFE; statistic counters; and analog status fields.
- RAW common memory macros model opaque 16-bit `DATA` words. Their semantics are not decoded in this header; callers must know which firmware, PHY, or register-database entries those memory rows correspond to.

## Dependencies

- This header is included by local AMDGPU NBIO/powerplay code, including `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega10/Vega12 powerplay include files.
- It depends structurally on the neighboring generated NBIO files. `nbio_6_1_default.h` provides matching default values for visible names such as `smnDWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1_DEFAULT`, `...DIG_TX_PWRCTL_TX_PSTATE_P0_DEFAULT`, and `...RAWCMN_DIG_MEM_CMN3_B2_R21_DEFAULT`.
- Register addresses are not defined in this slice. Address/base information for consumers must come from adjacent generated headers such as `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, or other AMD register-access tables outside this chunk.
- The macro naming convention is part of the API: consumers and helper macros can paste tokens together from register and field names. Renaming any prefix or suffix can break compile-time lookup.
- Hardware semantics depend on the AMD NBIO 6.1 / DWC E12MP PHY register specification or generator database, neither of which is present in the line range.

## Risks And Invariants

- Shift/mask pairs must stay consistent. For each field, the mask width and position must match the shift; this is especially important for packed timing, coefficient, and status fields.
- Reserved fields are explicitly named and masked. Consumers should avoid treating `RESERVED_*` masks as writable feature bits unless the hardware specification says otherwise.
- Many register families repeat with only P-state, tap number, bank number, or row number changes. Generator or manual copy errors can compile cleanly while affecting the wrong P-state, DFE tap, RAW memory bank, or lane analog control.
- Several fields appear to be status, clear, reset, hold, or override-enable bits, not ordinary configuration. The header does not encode access policy, so read-modify-write helpers must preserve hardware-specific write-one-to-clear, self-clearing, or reserved-bit behavior known elsewhere.
- The analog override groups have paired enable/select/value fields. Programming a value without the corresponding override enable, or leaving an override enabled after calibration/test use, can disrupt normal PHY operation.
- TX/RX power-state and calibration timing fields participate in sequencing. Incorrect masks can alter reset timing, RX detect timing, VCO calibration timing, or CDR behavior in ways that look like link-training instability rather than a simple software fault.
- RAW common memory banks expose opaque `DATA` fields only. Automated tooling should not infer per-bit semantics from the repeated `0xFFFFL` masks.
- The range boundary cuts through two registers. Chunk-local validation cannot prove that `DIG_ASIC_RX_EQ_ASIC_IN_1` has all fields before line 46362 or that `RAWCMN_DIG_MEM_CMN3_B2_R21` is complete after line 48876.

## Unresolved Cross-Chunk References

- Lines before 46362 contain the comment and earlier context for `DWC_E12MP_PHY_X4_NS_X4_0_LANE3_DIG_ASIC_RX_EQ_ASIC_IN_1`, plus preceding lane 3 ASIC RX input/equalizer registers. This chunk only sees the complete shift/mask pairs for CTLE pole, DFE tap1, and reserved bits, not the register's leading comment.
- Lines after 48876 contain at least the missing `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21__DATA_MASK` and likely the remainder of `CMN3_B2` plus later RAWCMN memory banks.
- The actual register offsets, address blocks, and SMN/MMIO access paths are outside this chunk. Some DWC PHY names have defaults in `nbio_6_1_default.h`, but their address definitions were not visible in this line range.
- Runtime code deciding when to program these fields is outside this header. Power sequencing, calibration polling, adaptation control, LBERT use, statistic counter collection, and raw memory programming policies must be resolved in NBIO/PCIe PHY consumer code or hardware documentation.
- The generator source is not visible here, so repeated bank layouts and reserved masks cannot be independently verified from this chunk alone.


### chunk_8ddced71c608_0021 lines 48877-51626

# Chunk Research: chunk_8ddced71c608_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 48877-51626

## Scope

This chunk is part of a generated AMDGPU NBIO 6.1 register shift/mask header. It does not define functions, types, storage, or executable logic. Its API surface is a set of C preprocessor constants for register bitfield extraction and composition, following the local naming convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers are expected to include this header with companion address headers and use the constants when reading, writing, or composing MMIO/SMN register values for NBIO/DWC E12MP PHY common digital registers.

## APIs And Macro Families

The dominant API family in this chunk covers repeated 16-bit `DATA` fields for `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_*` registers. Each memory row visible here maps the whole 16-bit register payload to:

- `__DATA__SHIFT 0x0`
- `__DATA_MASK 0xFFFFL`

Visible memory blocks are:

- Tail of `MEM_CMN3_B2`, continuing from prior lines with `R21` mask at line 48877 and complete `R22` through `R31` definitions.
- Complete 32-row banks for `MEM_CMN3_B3` through `MEM_CMN3_B7`.
- Complete 32-row banks for `MEM_CMN4_B0` through `MEM_CMN4_B7`.
- Complete 32-row banks for `MEM_CMN5_B0` through `MEM_CMN5_B7`.
- Complete 32-row banks for `MEM_CMN6_B0` through `MEM_CMN6_B6`.

At the end of the chunk, the register family changes from raw common memory rows to named common digital control fields:

- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_CMN_CTL`
  - `PHY_FUNC_RST`: bit 0, mask `0x0001L`.
  - `RESERVED_15_1`: bits 1-15, mask `0xFFFEL`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_BW_OVRD_IN`
  - `MPLLA_BW_OVRD_VAL`: bits 0-10, mask `0x07FFL`.
  - `MPLLA_BW_OVRD_EN`: bit 11, mask `0x0800L`.
  - `RESERVED_15_12`: bits 12-15, mask `0xF000L`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_SSC_CTL_OVRD_IN`
  - `MPLLA_SSC_RANGE`: bits 0-2, mask `0x0007L`.
  - `MPLLA_FRACN_CTRL`: bits 3-11, mask `0x0FF8L`.
  - `MPLLA_SSC_CLK_SEL`: bits 12-14, mask `0x7000L`.
  - `MPLLA_SSC_CTL_OVRD_EN`: bit 15, mask `0x8000L`.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLA_SSC_EN_OVRD_IN`
  - `MPLLA_SSC_EN_OVRD_VAL`: bit 0, mask `0x0001L`.
  - `MPLLA_SSC_EN_OVRD_EN`: bit 1, mask `0x0002L`.
  - `RESERVED_15_2`: bits 2-15, mask `0xFFFCL`.
- Start of `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLB_BW_OVRD_IN`
  - This chunk includes only `MPLLB_BW_OVRD_VAL__SHIFT 0x0` and `MPLLB_BW_OVRD_EN__SHIFT 0xb`; its remaining shift and mask macros continue after the chunk boundary.

## Control Flow

There is no runtime control flow in this line range. The practical control flow is compile-time symbol resolution:

1. Driver code includes the generated register header.
2. The preprocessor exposes shift and mask constants.
3. Caller-side helper macros or inline register access code use these constants to isolate fields, insert field values, or preserve reserved bits during register writes.

The chunk itself performs no validation, sequencing, register access, or side effects.

## State Model

The modeled hardware state is a sequence of 16-bit common PHY digital registers:

- Memory-style registers expose a single full-width `DATA` field. Their state contract is simply "all 16 bits are data."
- Control and override registers split the same 16-bit register width into named fields and reserved ranges.
- `CMN_CTL` exposes a functional PHY reset bit. Misuse of this mask by callers can affect PHY reset state.
- MPLL override inputs expose enable/value pairs for bandwidth and spread-spectrum clocking controls. These constants identify the bit layout only; policy for when overrides may be asserted is outside this chunk.

The repeated `MEM_CMN*` rows imply an indexed hardware table or RAM-like register window. The header does not describe semantics for the stored `DATA` words.

## Dependencies

This chunk depends on repository-wide generated AMD register-header conventions:

- Register comments precede related `#define` symbols and act as grouping labels.
- `_SHIFT` and `_MASK` suffixes are consumed by AMDGPU register helper patterns elsewhere in the driver tree.
- Register addresses are not present in this file segment; consumers need companion `*_d.h`, `*_offset.h`, or related NBIO address headers to pair these masks with actual register offsets.
- Hardware semantic meaning comes from the NBIO 6.1 / DWC E12MP PHY register specification, not from this header alone.

There are no C includes, structs, enums, functions, or local dependencies visible inside this chunk.

## Risks

- The chunk starts mid-register: line 48877 contains only the `DATA_MASK` for `MEM_CMN3_B2_R21`; the matching comment and shift macro are immediately before the requested range. A merger must preserve that cross-boundary association.
- The chunk ends mid-register: `MPLLB_BW_OVRD_IN` has only two shift macros in this range. The remaining shift and mask macros are after line 51626.
- The repeated memory macros are mechanically uniform. Manual edits or partial regeneration could introduce off-by-one bank/row naming errors that compile cleanly but map callers to the wrong hardware row.
- Masks use `L`-suffixed constants and 16-bit field layouts. Callers should avoid assuming 32-bit field width from the C literal type; the meaningful hardware field width here is 16 bits.
- Reserved fields are explicitly named and masked in several control registers. Write paths must preserve documented reserved bits or follow the hardware programming guide; the presence of reserved masks does not mean reserved bits are safe to program arbitrarily.
- `PHY_FUNC_RST` is a reset control bit. Incorrect use may disrupt PHY operation even though this header only provides constants.

## Unresolved Cross-Chunk References

- Previous chunk: required for the complete `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MEM_CMN3_B2_R21` definition, specifically the comment and `__DATA__SHIFT` at lines 48875-48876.
- Previous chunks: required for complete coverage of earlier `MEM_CMN3_B0`, `MEM_CMN3_B1`, and the first part of `MEM_CMN3_B2`.
- Next chunk: required for the rest of `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMN_DIG_MPLLB_BW_OVRD_IN`, beginning with `RESERVED_15_12__SHIFT` and the three masks after line 51626.
- Next chunks likely continue the MPLLB SSC override family, mirroring the MPLLA override layout visible here.
- Companion address/register-definition headers are needed to connect these shift/mask macros to numeric register offsets.


### chunk_11b7ad8e003b_0022 lines 51627-54054

# Chunk Research: chunk_11b7ad8e003b_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 51627-54054

## Scope and Role

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for fields in Synopsys DesignWare E12MP PCIe/PHY register groups under the `DWC_E12MP_PHY_X4_NS_X4_0` namespace.

The visible range starts in the tail of the common MPLLB bandwidth override register, then covers common MPLLB SSC override controls, complete per-lane RAWLANE0, RAWLANE1, and RAWLANE2 digital register mask blocks, and ends partway through RAWLANE3 `DIG_PCS_XF_TX_OVRD_IN`. There is no executable code in this chunk; its role is to provide symbolic bit positions and masks used by AMDGPU/NBIO code when composing, updating, or decoding MMIO register values.

## Visible API Surface

- Common PHY macros:
  - `RAWCMN_DIG_MPLLB_BW_OVRD_IN` tail fields expose the reserved high bits plus masks for MPLLB bandwidth override value and enable. The first two shift definitions for this register start before the requested range.
  - `RAWCMN_DIG_MPLLB_SSC_CTL_OVRD_IN` defines SSC range, fractional-N control, SSC clock select, and SSC control override enable fields.
  - `RAWCMN_DIG_MPLLB_SSC_EN_OVRD_IN` defines SSC enable override value, override enable, and reserved bits.
- RAWLANE0, RAWLANE1, and RAWLANE2 each expose the same generated digital lane register family:
  - `DIG_PCS_XF_TX_*` fields model PCS-to-transmit handshakes and overrides: pstate, low-power disable, width, rate, MPLLB select, MPLL enable, master MPLLA/MPLLB state, reset/request/detect-RX request override values/enables, VBOOST enable override, IBOOST level override, ACK, DETRX result, and enable control.
  - `DIG_PCS_XF_RX_*` fields model PCS-to-receive handshakes and overrides: request, reset, rate, width, pstate, low-power disable, CDR VCO low-frequency status, AFE/DFE adaptation enables, adaptation request/continuous controls, off-cancel continuous controls, RX LOS threshold override, reference and VCO load override values, ACK, CDR lock, signal detect, adaptation done/status, figure of merit, and TX precursor/main/post cursor direction values.
  - `DIG_PCS_XF_LANE_NUMBER` exposes the lane number field.
  - `DIG_FSM_*` fields expose per-lane FSM override, memory-address/status monitor, fast RX/TX/SUP step status, startup/adaptation/calibration status, VCO wait/calibration status, TX common mode/RXDET fast flags, and common-calibration status.
  - `DIG_AON_*` fields expose always-on analog/adaptation state: AFE ATT/CTLE/VGA offsets, DFE summer/phase/data/bypass/error offsets, RX phase adjustment linear/map values, MPLLA/MPLLB coarse tune, RX and TX RTUNE values, initial power-up completion, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation done, fast flag bits, slicer controls, lane common-calibration status, and `ADPT_CTL_0` through `ADPT_CTL_7` raw control bytes.
  - `DIG_IRQ_CTL_*` fields expose reset return request, RX reset/request/rate/pstate/adaptation-request/adaptation-disable IRQ status bits, matching clear bits, and an aggregate IRQ mask register for those sources.
  - `DIG_PMA_XF_*` fields expose PMA transfer/control signals: lane MPLLA/MPLLB enable override input/output, supervisor MPLLA/MPLLB state override and PMA input state, TX/RX request/reset override outputs, PMA ACK inputs, and lane RTUNE request.
  - `DIG_TX_CTL_*` fields expose TX FSM timing and RX detect allowance controls, plus TX clock enable and clock select.
  - `DIG_RX_CTL_*` fields expose RX control FSM enable, rate change in P1, RX LOS mask count, RX data enable override count, internal reference tracking count, and continuous off-cancel/adaptation status.
- RAWLANE3 is only partially visible. The chunk includes the comment and first 13 macros for `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`: shift definitions for pstate, LPD, width, rate, MPLLB select, MPLL enable, master MPLLA/MPLLB state, override enable, reserved bits, and masks for pstate, LPD, and width. The remaining masks continue after this range.

Across the requested lines there are 2071 `#define` entries. Most visible register groups define paired `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants, with repeated lane instances differing only in `RAWLANE0`, `RAWLANE1`, `RAWLANE2`, or the partial `RAWLANE3` prefix.

## Control Flow

There is no runtime control flow in this header segment. Consumers include this file and use the macros as compile-time constants in register access expressions.

The implied use pattern is:

1. Select a PHY/NBIO register address from a companion offset/address header.
2. Use this chunk's `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants to pack, isolate, or update a field.
3. Perform the actual read, write, or read-modify-write through AMDGPU/NBIO register helpers outside this file.

Sequencing semantics are visible only through naming. For example, TX/RX PCS handshake groups pair input request/reset fields with output ACK/status fields; IRQ status registers pair with matching `_IRQ_CLR` and `IRQ_MASK` registers; PMA transfer groups pair override outputs with PMA ACK inputs; adaptation-related controls pair with adaptation status and FOM fields.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit locations inside hardware registers, mainly 16-bit field layouts expressed as hexadecimal masks with an `L` suffix.
- The common `RAWCMN` state applies to shared MPLLB controls for the `X4_0` PHY instance, while the `RAWLANE*` state applies per lane.
- RAWLANE0, RAWLANE1, and RAWLANE2 are structurally parallel. This suggests generated register definitions for identical lane-local hardware blocks.
- Visible lane state is organized into protocol-facing PCS fields, PMA-facing transfer fields, always-on analog/adaptation fields, IRQ status/clear/mask fields, FSM monitor/status fields, and TX/RX control fields.
- Override registers consistently encode a value bit or value field plus a corresponding enable bit, such as reset/request overrides, SSC overrides, VCO/reference load overrides, lane MPLL override controls, and PMA TX/RX override outputs.
- Status and monitor registers expose hardware-observed state such as ACK, CDR lock, RX signal detect, adaptation completion, calibration status, fast FSM step completion, and IRQ pending state.
- Reserved fields are explicitly named and masked. Consumers should preserve reserved bits according to the hardware programming model rather than treating them as available storage.

## Dependencies and Integration Points

- This header depends on companion NBIO 6.1 offset/address headers for the actual register addresses. This chunk only defines field shifts and masks.
- Call sites likely combine these masks with AMDGPU register helper macros or inline field helpers that are outside the requested range.
- The `DWC_E12MP_PHY_X4_NS_X4_0` prefix ties this chunk to a specific PHY instance. Similar `X4_1`, `X4_2`, and `X4_3` namespaces appear elsewhere in the same oversized file and are needed for a whole-file view.
- The PCS TX/RX fields integrate with link bring-up, link-width/rate changes, low-power state transitions, RX detect, reset/request handshakes, and adaptation control code.
- The PMA transfer fields integrate with lower-level PHY analog controls for MPLLA/MPLLB state, lane enablement, TX/RX request/reset override, and RTUNE handshakes.
- The AON adaptation and calibration fields integrate with analog calibration, RX equalization/adaptation, DFE/AFE tuning, CDR/VCO/reference load management, and diagnostics.
- The IRQ status, clear, and mask fields integrate with interrupt handling or polling paths that report RX reset/request/rate/pstate/adaptation events.

## Risks and Invariants

- A shift or mask error in this file can silently program or decode the wrong hardware bit. The risk is elevated because the lane blocks are highly repetitive and visually similar.
- RAWLANE0, RAWLANE1, and RAWLANE2 should remain bit-layout identical unless the hardware specification intentionally diverges. Any difference across these generated blocks should be treated as suspicious until checked against the register database.
- Override value and override enable fields must be used together correctly. Setting an override enable with a stale value can force reset, request, adaptation, PLL, VCO, or PMA state unexpectedly.
- IRQ status, clear, and mask registers have similar names but different semantics. Using a status mask when writing a clear register, or using the wrong lane's IRQ clear bit, could drop events or leave interrupts asserted.
- Reserved masks such as `RESERVED_15_1_MASK`, `RESERVED_15_3_MASK`, and `RESERVED_15_13_MASK` are part of the hardware contract. Read-modify-write consumers should avoid changing reserved bits unless the hardware spec requires a fixed value.
- The chunk is bounded mid-register at both ends. Any generated parser or documentation merger must stitch adjacent chunks before making per-register completeness claims for `RAWCMN_DIG_MPLLB_BW_OVRD_IN` or `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`.
- Many masks are narrow 16-bit values represented with a long integer suffix. Consumers should still use unsigned register-sized types to avoid sign or promotion surprises in generic bit helpers.

## Unresolved Cross-Chunk References

- Lines before 51627 contain the start of `RAWCMN_DIG_MPLLB_BW_OVRD_IN`, including the register comment and the `MPLLB_BW_OVRD_VAL__SHIFT` and `MPLLB_BW_OVRD_EN__SHIFT` definitions.
- Lines after 54054 contain the remaining `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` masks and the rest of the RAWLANE3 register family.
- The companion offset/address definitions for these registers are outside this chunk.
- The driver code that consumes these macros for NBIO/PCIe PHY programming, lane bring-up, link training, IRQ handling, adaptation, and calibration is outside this chunk.
- Whole-file comparison is needed to confirm whether the `X4_0` lane groups in this chunk match the corresponding `X4_1`, `X4_2`, and `X4_3` PHY-instance groups elsewhere in the file.


### chunk_93f645726117_0023 lines 54055-56425

# Chunk Research: chunk_93f645726117_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 54055-56425

## Scope

This chunk is a data-only slice of the generated NBIO 6.1 shift/mask header. It defines C preprocessor constants for 16-bit register fields in the DesignWare E12MP PHY X4 namespace, mostly under `DWC_E12MP_PHY_X4_NS_X4_0_*`.

The range starts in the middle of `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, after its shift definitions and after several earlier masks, and continues through complete register-field groups for raw lane 3, supervisor/common PHY controls, generic lane controls, TX/RX power controls, RX VCO calibration, RX CDR/DPLL controls, and the start of RX adaptation control. It ends in the middle of `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, after three shift definitions and before that register's remaining shifts and masks.

There are no structs, functions, enums, inline helpers, includes, include guards, or executable statements in this range. The visible API is entirely `#define` constants shaped as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

## APIs And Data Defined

The public compile-time API is a large collection of bitfield location constants. `__SHIFT` values describe the starting bit position, and `_MASK` values describe the corresponding field mask, almost always as 16-bit hex constants with an `L` suffix.

Major visible macro families include:

- `RAWLANE3_DIG_PCS_XF_*`: PCS/PMA transfer fields for lane 3 TX and RX control, override, status, adaptation acknowledgment, FOM, TX pre/main/post cursor direction, and lane numbering.
- `RAWLANE3_DIG_FSM_*`: override controls, FSM status monitors, common calibration status, and fast-path timing controls for startup, RX adaptation, AFE/DFE calibration, bypass, reference-level calibration, IQ calibration, supervisor, TX common mode, RX detect, RX power-up, VCO wait, and VCO calibration.
- `RAWLANE3_DIG_AON_*`: always-on analog/status fields for IDAC/VDAC offsets, RX phase adjustment, MPLL coarse tune, RTUNE values, power-up done, RX adaptation result fields, fast flags, lane common-calibration status, and adaptation control placeholders.
- `RAWLANE3_DIG_IRQ_CTL_*`: interrupt state, clear, and mask fields for RX reset, request, rate, pstate, adaptation request, and adaptation disable events.
- `RAWLANE3_DIG_PMA_XF_*`: lane/supervisor/TX/RX PMA-facing override, status, PMA input, and RTUNE control fields.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM controls, clock controls, LOS mask count, data-enable override timing, and continuous adaptation/off-cancellation status.
- `SUPX_DIG_*` and `SUPX_ANA_*`: supervisor/global PHY fields for IDCODE, reference clock override, MPLLA/MPLLB override and ASIC inputs, supervisor override/status, analog MPLL output status, RTUNE output status, analog status, MPLL power/calibration controls, SSC phase/frequency controls, analog MPLL/RTUNE/switch/bandgap controls, and digital RTUNE configuration/status/set values.
- `LANEX_DIG_ASIC_*`: generic lane-facing ASIC input/override/output fields for lane, TX, RX, equalization, RX CDR/VCO, and related output state.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*`: TX/RX power-state recipe fields for P0, P0S, P1, and P2 plus power-up timing and control fields.
- `LANEX_DIG_TX_LBERT_*` and `LANEX_DIG_RX_LBERT_*`: loopback/BERT mode, enable, status, sync, and error-count fields.
- `LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields including tune values, calibration enable/reset/done bits, FSM state, counter final value, and VCO correctness/up indicators.
- `LANEX_DIG_RX_CDR_*` and `LANEX_DIG_RX_DPLL_*`: RX alignment mask, CDR phase/frequency detector controls, SSC counters/gains, DPLL frequency value, and upper/lower frequency bounds.
- `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_0` and the beginning of `ADPT_CFG_1`: RX adaptation timing and control fields such as `N_TOP_ASM1`, `N_TGG_ASM1`, `START_ASM1`, `ADPT_CLK_DIV4_EN`, `N_WAIT_ASM1`, `FAST_AFE_DFE_SETTLE`, and `CTLE_POLE_OVRD_VAL`.

## Control Flow

There is no runtime control flow in the chunk. These macros influence control flow indirectly when AMDGPU/NBIO PHY code uses register-access helper macros to compose, extract, or update bitfields.

Typical consuming flow is:

1. Driver code includes this generated `*_sh_mask.h` header together with matching address/offset headers for the NBIO 6.1 register block.
2. A register helper selects a register and field name, then token-pastes or directly references the field's `__SHIFT` and `_MASK` macros.
3. For writes, caller-supplied field values are shifted and masked into a 16-bit register image before MMIO/indirect PHY access.
4. For reads, raw register bits are masked and shifted back into symbolic field values.

This chunk therefore defines the bit-level contract used by later code, but it does not perform reads, writes, branching, polling, locking, or error handling itself.

## State And Data Effects

The chunk has no mutable state. Its constants describe hardware-visible state in the PCIe/NBIO PHY:

- TX/RX link state signals: reset, request, acknowledge, pstate, low-power detect, lane width, rate, PLL selection, MPLL enable, master PLL states, detector request/result, and enable control.
- Override state: many registers pair `*_OVRD_VAL` fields with `*_OVRD_EN` fields, making it possible for consumers to force reset/request/rate/width/power/adaptation/equalization/tuning values instead of using normal ASIC/PCS/PMA inputs.
- Calibration and adaptation state: RX AFE/DFE adaptation controls, continuous adaptation/off-cancellation flags, VCO calibration controls/status, common calibration status, RX equalizer gain/tap values, CTLE/DFE controls, RTUNE values, and fast startup/adaptation/calibration controls.
- Interrupt state: RX request/rate/pstate/adapt/reset interrupt indications, matching clear bits, and masks.
- Power-management state: TX/RX P0/P0S/P1/P2 power-state parameters, PLL/VCO/PCLK timing thresholds, power-up timers, and analog power/calibration controls.
- Diagnostic/test state: LBERT controls/error count, ATB selections, switch measurement controls, status monitors, and DPLL/CDR measurement/status fields.

The values are compile-time data, but incorrect definitions can redirect runtime bit manipulation to the wrong field and alter low-level PHY programming.

## Dependencies

- The chunk depends on consumers preserving the generated naming convention: `<block>__<field>__SHIFT` and `<block>__<field>_MASK`.
- It is meaningful only with the corresponding register-address definitions for NBIO 6.1. This file gives field positions, not register offsets or access paths.
- Consumers are expected to use standard AMDGPU register/bitfield helper patterns that combine masks and shifts when reading or updating MMIO or indirect PHY registers.
- The `DWC_E12MP_PHY_X4_NS_X4_0_*` prefix ties the definitions to a specific E12MP PHY X4 instance/register-map namespace. Adjacent chunks likely define the same field patterns for other raw lanes and the remaining adaptation-control registers.
- Hardware semantics are external to this generated header. The names expose intended concepts, but legal values, sequencing requirements, and reset defaults must come from the ASIC register database or consuming driver code.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit error in a shift or mask can make the driver program a neighboring hardware field while still compiling cleanly.
- Masks and shifts must stay consistent. Most field masks in this slice align with the visible shift widths; consumers assume the mask covers exactly the bits to be shifted.
- Reserved fields are explicitly named and masked. Code should avoid writing non-reset values to `RESERVED_*` masks unless a hardware programming guide specifically requires it.
- Override registers are high risk because `*_OVRD_EN` bits change whether normal ASIC/PCS/PMA control or forced software values drive PHY behavior.
- Interrupt status/clear/mask fields have similar names but different side effects in consumers. Mixing an IRQ status macro with its `_CLR` or `_MSK` counterpart can lose events or leave interrupts disabled.
- Power-state and calibration fields affect link bring-up and stability. Incorrect P-state timing, MPLL/VCO calibration, SSC/CDR/DPLL, or adaptation values can cause link training failures rather than obvious compile-time errors.
- Repeated fields across `MPLLA`/`MPLLB`, TX/RX, P0/P0S/P1/P2, override/ASIC-in/status, and raw-lane/generic-lane namespaces are intentional. Copy/paste or generated-diff tooling must compare the full prefix, not just suffix names.
- Chunk-local completeness checks need boundary awareness: the first register group and last register group are incomplete because the requested line window cuts through them.

## Unresolved Cross-Chunk References

- Lines before 54055 contain the missing comment and shift/mask definitions for the beginning of `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, including fields such as `PSTATE`, `LPD`, and `WIDTH` that are only partially visible here through remaining masks.
- Lines after 56425 contain the rest of `DWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, including remaining shift definitions and all mask definitions for that register.
- Adjacent chunks likely contain the corresponding offset/address definitions and additional `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_*` registers needed to understand the full RX adaptation sequence.
- Runtime users of these macros are outside this chunk, so actual register access order, required delays, polling loops, lock context, and ASIC-specific workarounds cannot be confirmed from this slice alone.
- The authoritative generated source database for NBIO 6.1 is not present in this chunk, so field legality, reset values, and reserved-bit write requirements remain external.


### chunk_46a2403b84b8_0024 lines 56426-59016

# Chunk Research: chunk_46a2403b84b8_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 56426-59016

## Scope

This chunk is a data-only slice of the generated NBIO 6.1 shift/mask header for AMD GPU register fields. It contains C preprocessor constants for bit shifts and masks under the `DWC_E12MP_PHY_X4_NS_X4_0` PHY namespace, mostly for the `LANEX` lane-common register view and then for raw common-memory register windows.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, after that register's first three shift definitions, and ends inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B0_R18`, before that register's `DATA_MASK` line. Within the requested lines there are 2,591 text lines: 631 register comment markers, 1,960 `#define` lines, 979 visible `__SHIFT` macros, and 981 visible `_MASK` macros. The count mismatch is caused by the requested range beginning and ending mid-register.

## APIs And Data Defined

The exported API surface is a set of preprocessor macros with names shaped as:

- `DWC_E12MP_PHY_X4_NS_X4_0_<REGISTER>__<FIELD>__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_0_<REGISTER>__<FIELD>_MASK`

The values are literal bit positions and masks, generally for 16-bit PHY registers. Most masks use an `L` suffix and occupy ranges within `0x0001L` through `0xFFFFL`.

Major visible register groups are:

- RX adaptation control: `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1` through `_9`, `RST_ADPT_CFG`, status registers for ATT/VGA/CTLE/DFE taps, data/error/bypass VDAC offsets, even/odd slicer controls, and error slicer level fields.
- RX statistics and pattern matching: `LANEX_DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, sample counters, statistic counters 0-6, and calibration/comparator clock controls.
- Digital analog override outputs: TX override, TX termination up/down, TX EQ override outputs 0-4, RX control/power/VCO overrides, RX calibration/DAC/AFE/CTLE/scope/slicer/IQ controls, and analog status fields.
- Lane analog registers: TX override/measurement, TX power/alt-bus/ATB/VBOOST/termination/boost/misc fields, RX ATB/DCC/power/CDR/calibration/term/slicer fields.
- Raw common memory registers: `RAWCMNX_DIG_MEM_CMN2_B0_R0` through `CMN2_B7_R31`, `CMN3_B0_R0` through `CMN3_B7_R31`, and `CMN4_B0_R0` through the partial `CMN4_B0_R18`.

The raw common-memory entries are uniform: each `CMN*_B*_R*` register exposes `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`, except the final `CMN4_B0_R18` entry where only `DATA__SHIFT` is inside this chunk.

## Control Flow

There is no executable control flow in this chunk. The header is consumed by compile-time token-pasting and register helper code elsewhere.

The typical consuming flow is:

1. AMDGPU or PowerPlay code includes `nbio_6_1_sh_mask.h` together with matching NBIO offset/default headers.
2. Register access helpers combine a register offset macro from a companion header with field macros from this file.
3. Code masks and shifts hardware register values using these constants before MMIO reads, writes, or read-modify-write updates.

This chunk therefore influences runtime behavior indirectly. A wrong mask or shift can make a later consumer program the wrong bits in PHY adaptation, RX statistics, analog override, calibration, lane power, CDR, slicer, or raw-memory registers.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state layout.

Consumer-visible state includes:

- RX adaptation state, including CTLE/VGA/attenuation/DFE enables, thresholds, step sizes, initial error values, adaptation reset bits, and adaptation-done/status codes.
- RX slicer and VDAC offset state for even/odd data, error, and bypass paths.
- RX statistics state, including pattern match masks, statistic source selection, valid/loss controls, sample counters, and statistic counters.
- Digital-to-analog override state for TX equalization/termination and RX control, power, CDR/VCO, AFE, CTLE, scope, slicer, IQ, and calibration paths.
- Lane analog state for TX/RX measurement, power, calibration, CDR, termination, and slicer controls.
- Raw common memory data words, modeled as full-width 16-bit `DATA` fields.

The companion default header provides reset/default values for many of these registers, for example the visible RX adaptation defaults around `smnDWC_E12MP_PHY_X4_NS_X4_0_LANEX_DIG_RX_ADPTCTL_*_DEFAULT` and raw-memory defaults such as `CMN2_B0_R0`, `CMN3_B0_R0`, and `CMN4_B0_R18`.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, `vega12_inc.h`, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c` include `nbio_6_1_sh_mask.h`.
- The matching default-value header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`; it contains `smn..._DEFAULT` constants for the same register families.
- Register offsets and access paths are outside this chunk. The mask/shift macros here are only meaningful when paired with the matching register-address definitions and AMDGPU MMIO helper macros.
- The naming pattern mirrors other generated AMD ASIC register headers, including nearby lane-instance variants and DPCS PHY headers. Consumers may rely on exact macro spelling for token pasting.

## Risks And Invariants

- Exact bitfield fidelity is the main invariant. Any numeric change can compile cleanly while causing a consumer to update the wrong hardware bit range.
- Shift/mask pairs must remain aligned. For example, fields such as `CTLE_POLE_OVRD_EN` at shift `0xb` and mask `0x0800L`, or full-width raw-memory `DATA` fields at shift `0x0` and mask `0xFFFFL`, are meaningful as pairs.
- Reserved-field masks are still part of the generated interface. Consumers should generally preserve reserved bits during read-modify-write unless hardware documentation says otherwise.
- Many register groups are repeated and regular. Mechanical edits are risky because a single copied prefix, lane index, bank number, or register number can silently point a field at the wrong PHY block.
- The `LANEX` prefix indicates an aggregate or lane-common view distinct from lane-specific `LANE0`-`LANE3` definitions elsewhere in the same generated file. Mixing these namespaces can produce valid C macros with the wrong hardware target.
- Raw common-memory registers expose opaque `DATA` fields only. This chunk does not decode the semantic meaning of individual data words; treating them as ordinary bitfields would be speculative.
- Chunk-local validation will see unmatched pairs at both boundaries: early `ADPT_CFG_1` shifts are before line 56426, and the `CMN4_B0_R18__DATA_MASK` is after line 59016.

## Unresolved Cross-Chunk References

- Lines before 56426 contain the first part of `LANEX_DIG_RX_ADPTCTL_ADPT_CFG_1`, including `N_WAIT_ASM1`, `FAST_AFE_DFE_SETTLE`, and `CTLE_POLE_OVRD_VAL` shift definitions.
- Lines after 59016 contain `DWC_E12MP_PHY_X4_NS_X4_0_RAWCMNX_DIG_MEM_CMN4_B0_R18__DATA_MASK` and the remainder of the `CMN4` raw memory bank definitions.
- The source of truth for these generated constants, including why particular fields are reserved or full-width, is not visible in this chunk.
- The actual register addresses, base indices, and MMIO access helper behavior are outside this line range.
- Runtime code that decides when to program adaptation, statistics, analog override, calibration, or raw common-memory registers is outside this chunk.


### chunk_d1d44cca6f9f_0025 lines 59017-61689

# Chunk Research: chunk_d1d44cca6f9f_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 59017-61689

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header for AMD GPU register fields. It contains C preprocessor constants only: register-field `__SHIFT` and `_MASK` macros for DWC E12MP PHY X4 namespace registers under `DWC_E12MP_PHY_X4_NS_X4_0`.

The range begins inside the field definitions for `RAWCMNX_DIG_MEM_CMN4_B0_R18`, continues through a large block of raw common-memory data registers for `CMN4`, `CMN5`, and `CMN6`, then transitions into common digital control/MPLL override fields, lane PCS transmit/receive handshake fields, lane FSM status/fast-control fields, and AON analog calibration/tuning fields. It ends inside `RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`.

There are no functions, structs, enums, includes, or include guards in this requested range. The visible content has 1,883 `#define` lines and 790 register comment markers; many register definitions are complete three-line groups of one comment plus two macros, but the start and end are both cut through neighboring register groups.

## APIs And Data Defined

- The chunk defines public macro constants consumed by AMDGPU/NBIO register access code and generated register tables.
- Macro names follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The raw common-memory register families `RAWCMNX_DIG_MEM_CMN4_B*_R*`, `RAWCMNX_DIG_MEM_CMN5_B*_R*`, and `RAWCMNX_DIG_MEM_CMN6_B*_R*` expose a single 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- The visible memory-register span starts with the tail of `CMN4_B0_R18`, then covers `CMN4_B0_R19` through all of `CMN4_B7_R31`, all of `CMN5_B0_R0` through `CMN5_B7_R31`, and `CMN6_B0_R0` through `CMN6_B6_R31`.
- Common digital control registers include `RAWCMNX_DIG_CMN_CTL` with `PHY_FUNC_RST`, plus MPLLA/MPLLB bandwidth and spread-spectrum override inputs such as `MPLLA_BW_OVRD_IN`, `MPLLA_SSC_CTL_OVRD_IN`, `MPLLA_SSC_EN_OVRD_IN`, and matching `MPLLB_*` definitions.
- Lane PCS transmit definitions include `RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, `_OVRD_IN_1`, `_PCS_IN`, `_OVRD_OUT`, and `_PCS_OUT`, with fields for reset/request overrides, power state, low-power detect, width, rate, MPLL selection/enables, master MPLL state, detect-RX request/result, boost settings, acknowledge, and output enable control.
- Lane PCS receive definitions include `RAWLANEX_DIG_PCS_XF_RX_OVRD_IN` through `_OVRD_IN_3`, `_PCS_IN` through `_PCS_IN_4`, `_OVRD_OUT`, `_PCS_OUT`, adaptation acknowledge/FOM, directed TX pre/main/post values, and lane-number fields.
- Lane FSM definitions include `RAWLANEX_DIG_FSM_FSM_OVRD_CTL`, memory address and status monitors, fast-step controls for RX startup/adapt/calibration and TX/RX state transitions, and `FSM_CMNCAL_STATUS`.
- AON definitions cover analog offset/tuning fields: AFE attenuator/CTLE/VGA IDAC offsets, DFE summer/phase/data/bypass/error offsets, RX phase adjust, MPLLA/MPLLB coarse tune, and RX/TX termination tuning values.
- Reserved fields are explicitly represented as shift/mask macros, commonly using masks such as `0xFFFEL`, `0xFFFCL`, `0xFF00L`, `0xFC00L`, or `0xE000L`.

## Control Flow

This chunk has no runtime control flow. It contributes compile-time constants used by code that reads, writes, or updates NBIO DWC PHY registers.

The typical consuming flow is:

1. Driver code includes the generated NBIO 6.1 offset and shift/mask headers.
2. A register-access helper chooses a register offset macro from the matching offset header and a field macro from this header.
3. The helper shifts field values by `__SHIFT`, applies `_MASK`, and issues an MMIO or indirect register read/modify/write.
4. Hardware state changes in the DWC PHY common or lane block according to the selected field.

Because this file only supplies masks and shifts, all branching, sequencing, locking, polling, error handling, and register address construction are outside the chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to affect hardware state in NBIO PHY common memory, common PLL control, lane PCS TX/RX handshake, lane FSM sequencing, adaptation/calibration status, and AON analog calibration/tuning registers.
- The `*_MEM_CMN*_*__DATA_MASK 0xFFFFL` fields describe full 16-bit raw data registers. Consumer code can therefore overwrite the complete register value when using these macros.
- The override-enable fields, such as `*_OVRD_EN`, `*_OVRD_VAL`, `MPLL*_BW_OVRD_EN`, `MPLL*_SSC_*_OVRD_EN`, and PCS reset/request override bits, likely gate whether software-provided values supersede hardware/PCS/FSM signals.
- Status and monitor fields such as `FSM_STATUS_MON`, `FSM_CMNCAL_STATUS`, PCS `ACK`, adaptation acknowledge, and FOM fields are read-oriented from the driver's perspective, but this chunk does not encode access direction.
- Reserved masks are present as named macros. Writing reserved bits is risky unless consumers explicitly preserve existing values or follow the hardware programming guide.

## Dependencies

- This header depends on the matching generated NBIO 6.1 offset definitions for actual register addresses, likely in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Consumers depend on AMDGPU register helpers and macros that compose offsets, shifts, and masks, such as read/write/update helpers in the AMD GPU driver tree.
- The macro namespace is tied to the DWC E12MP PHY X4 register map; adjacent chunks in this same header define earlier/later field macros for the same generated register family.
- The numeric semantics of fields such as `PSTATE`, `RATE`, `WIDTH`, `MPLL*_SSC_RANGE`, `FRACN_CTRL`, `RX_LOS_THRSHLD`, `RTUNE_*`, IDAC/VDAC offsets, and FSM fast controls depend on hardware documentation or generator metadata not present in this chunk.
- The raw memory rows and banks are meaningful only with the corresponding register offset map and hardware addressing scheme. This chunk supplies field layout, not bank/row register addresses.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Any change to a shift or mask can silently corrupt MMIO field updates.
- Macro spelling is part of the API because AMDGPU register tables and field helpers often use token pasting. Renaming, abbreviating, or normalizing a generated name can break builds.
- The chunk starts at line 59017 with the `DATA_MASK` for `CMN4_B0_R18`; the comment and shift macro for that register are before the requested range.
- The chunk ends at line 61689 after the `RESERVED_15_10__SHIFT` for `AON_RTUNE_TXUP_VAL`; its value mask, reserved mask, and following register group are outside the requested range.
- Many raw memory registers intentionally repeat identical `DATA` field definitions. Duplicate masks and shifts are normal and should not be flagged as copy/paste errors by themselves.
- Reserved fields are visible and named. Generic field writers must avoid using reserved masks as ordinary writable fields unless the hardware contract explicitly allows it.
- Several register groups encode override value/enable pairs. Setting a value bit without its enable bit, or setting an enable without a valid value, may compile cleanly but produce incorrect PHY behavior.
- PCS/FSM fields represent hardware handshake and calibration state. Misusing masks for `ACK`, `REQ`, `RESET`, adaptation, or fast FSM controls could cause initialization hangs, link-training failures, or unstable PHY calibration.
- Since the file is generated, manual edits are high risk unless regenerated from the authoritative ASIC register database and compared against neighboring ASIC versions.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `RAWCMNX_DIG_MEM_CMN4_B0_R18` and earlier `CMN4_B0` rows.
- The following chunk contains the remaining masks for `RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`, `RAWLANEX_DIG_AON_INIT_PWRUP_DONE`, and later lane/AON field definitions.
- The matching offset header is required to map each field macro here to an addressable register.
- The source generator or ASIC register database is not visible, so field access permissions, reset values, enumerated meanings, and legal programming sequences cannot be verified from this chunk alone.
- Runtime users of these macros are outside the requested source range; a full analysis needs cross-references in the AMDGPU NBIO/PHY initialization and register access code.


### chunk_6008ca9f5d29_0026 lines 61690-64106

# Chunk Research: chunk_6008ca9f5d29_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 61690-64106

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice. It contains only preprocessor constants and grouping comments: 2,153 `#define` lines across 247 visible register/comment groups in the requested range. There are no functions, types, variables, include directives, conditionals, loops, or executable statements.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`, exposing only its two mask definitions. It then covers the tail of the `X4_0` raw-lane digital PHY controls, several PCIe PCS/LCU/KPFIFO/KPNP/PCS core blocks, the PCIe x16 gasket lane coefficient blocks, and the beginning of the `X4_1` PHY supervisor digital block. The range ends inside `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, after the first three shift definitions.

## APIs And Data Contract

The exposed API is a generated macro namespace consumed by AMD register helper code. Symbol names follow the standard shift/mask contract:

- `REGISTER__FIELD__SHIFT`: low-bit position of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: already-positioned bit mask for `FIELD`.

This file supplies bitfield layout metadata only. It does not define MMIO addresses, register accessors, reset sequencing, polling behavior, or field access semantics. Consumers are expected to combine these constants with companion NBIO address headers and token-pasting helpers such as `REG_SET`, `REG_GET`, `REG_SET_FIELD`, `REG_GET_FIELD`, or similar AMDGPU register macros.

Major visible register families include:

- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_*` fields for PHY always-on lane status/control: power-up completion, RX adaptation values, fast calibration flags, slicer controls, common-calibration status, and generic adaptation control words.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_IRQ_CTL_*` fields for RX reset/request/rate/pstate/adaptation interrupts, interrupt clear bits, and IRQ masking.
- `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_PMA_XF_*`, `DIG_TX_CTL_*`, and `DIG_RX_CTL_*` fields for PMA lane/supervisor/TX/RX override paths, RTUNE control, TX/RX FSM controls, clock controls, LOS masking, data-enable override, and adaptation/off-cancel status.
- `DXIO_*`, `PCS_LANEGRP*_MAPPING`, `MAC_CAPABILITIES*`, `PCS_CAPABILITIES`, `PCS_APERTURE*`, `DXIO_CFG_SOFT_RESET`, `KPX_*`, and `PCS_*SOFT_RESET` fields in the `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir` address block.
- `KPFIFO0_*` fields for primary TX FIFO high-speed connection ID and per-lane FIFO controls.
- `KPNP_SNPS0_*` fields for PHY hardware version/info, lane identity, lane request control/status, PMA control, PHY/lane soft reset, and register reset control.
- `PCS_PCIEX16_*` fields for PCIe x16 PCS identity, global controls, per-lane controls, and global status/control registers in the PCS core.
- `PCS_GLOBAL_CONTROL*`, `PCS_STATUS1`, `PCS_LANE*_CNTRL1`, and `PCS_LANE*_COEFF{1,2,3}` fields for the PCIe x16 gasket PCS block, including repeated lane 0-15 coefficient layout.
- `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_*` fields for the next PHY supervisor digital block: ID code, refclock overrides, MPLLA/MPLLB override inputs, supervisor overrides, level overrides, ASIC input mirrors, analog PLL override outputs, RTUNE override output, RX termination, analog status, and the start of MPLLA power-control calibration/override fields.

The constants are compile-time hardware ABI. Token spelling and mask/shift values must match the generated register specification; wrong values can silently compose reads/writes against the wrong bits while still compiling.

## Control Flow

There is no local control flow. Runtime behavior is supplied by driver code that includes this header. The implied external flow is:

1. A NBIO/DXIO/PCS/PHY driver path selects a register address from a companion register-offset header.
2. A register helper expands a register/field token into this chunk's `__SHIFT` and `_MASK` constants.
3. The helper composes, extracts, or read-modify-writes the bitfield.
4. The hardware observes changes in PHY calibration, RX/TX state, interrupt state, PCS reset, lane mapping, FIFO, KPNP, or PCIe x16 PCS/gasket state.

This chunk does not encode ordering constraints, lock requirements, delays, reset completion waits, interrupt acknowledgement rules, or field read/write permissions.

## State And Semantics

The state represented here is hardware register layout, not software storage.

The initial `X4_0_RAWLANEX` section describes a PCIe PHY lane's always-on and digital control/status state. RX adaptation fields expose ATT/VGA/CTLE/DFE tap results, adaptation completion, fast calibration bypass/acceleration flags, even/odd slicer controls, lane common-calibration status, and opaque `ADPT_CTL_0` through `ADPT_CTL_7` 16-bit control words. The adjacent IRQ section exposes individual interrupt latch/status bits and clear bits for RX reset, request, rate, pstate, adaptation request, and adaptation disable events, plus an aggregate IRQ mask with one bit per event.

The PMA/XF and TX/RX control fields describe override and handshake state crossing between digital control and analog PMA logic. Visible fields include lane/reset/request/rate/pstate/adaptation override inputs and outputs, supervisor request/acknowledge state, TX/RX PMA control bits, RTUNE request/acknowledge controls, TX FSM reset/output enable/rate state, RX FSM reset/power/rate/adaptation state, LOS masks, data-enable override, off-cancellation status, and adaptation continuation status.

The PCS prime, LCU, KPFIFO, and KPNP blocks describe link and lane plumbing. Visible state includes DXIO hardware ID and linkage registers, lane-group mappings, MAC/PCS capability and aperture fields, broad soft-reset controls for DXIO/KPX/PMA/PCS/lane data paths, primary TX FIFO per-lane pointer/control fields, KPNP hardware version and PHY info, lane request/acknowledge/status fields, PMA power/rate/pstate controls, and PHY/lane/register reset controls.

The `PCS_PCIEX16_*` PCS core block describes identity, global control, per-lane control, and status/configuration fields for up to 16 lanes. The repeated lane controls and gasket lane coefficient groups indicate a generated schema intended to keep lane 0-15 field names structurally identical. Coefficient registers expose per-lane tuning fields in `COEFF1`, `COEFF2`, and `COEFF3` groups, while `PCS_GLOBAL_CONTROL17` through `PCS_GLOBAL_CONTROL30` and `PCS_STATUS1` carry shared PCS/gasket controls and status.

The final `X4_1_SUP_DIG` section begins the next PHY instance/supervisor namespace. It includes ID code constants, refclock override controls, MPLLA/MPLLB divider and PLL override inputs, supervisor override in/out controls, voltage level controls, ASIC input mirrors for PLL/refclock/supervisor state, analog override outputs for MPLLA/MPLLB, RTUNE override controls, RX termination value, analog comparator status, MPLLA calibration control, and the first shift fields of MPLLA power-control override.

## Dependencies

This chunk depends on the rest of `nbio_6_1_sh_mask.h` for header guards, licensing, generated context, earlier/later portions of split register groups, and adjacent PHY instance definitions. It also depends on companion `nbio_6_1` address/offset headers to map register tokens to actual MMIO offsets or indirect indices.

Visible address-block comments identify these hardware namespaces:

- `nbio_pipe_pcs_lcu_pcie_pcs_prime_phyx4_pcs_prime_dir`
- `nbio_lcu_kpfifo_kpfifo0_kpfifo_dir`
- `nbio_lcu_kpnp_kpnp0_kpnp_dir`
- `nbio_pipe_pcs_pcs_core0_dir`
- `nbio_pipe_pcs_pcs_pciex16_gaskt_pcs_pciex16_gaskt_dir`
- `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns1_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`

The first visible macros continue an address block and register group opened before this range. The final visible macros open a register group whose remaining fields continue after this range.

## Risks And Edge Cases

- The chunk boundaries split register groups. Lines 61690-61691 are only masks for `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL`; its comment and shift definitions are before this chunk. Lines 64103-64106 include only the comment and first three shifts for `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`; the remaining shifts and all masks are after this chunk.
- Generated repetition is dense. Lane 0-15 controls and coefficient groups, repeated soft-reset fields, and mirrored MPLLA/MPLLB or X4_0/X4_1 PHY names can be mistyped while still producing valid-looking symbols for the wrong lane, PLL, or instance.
- The header does not describe whether a field is read-only, write-only, sticky, write-one-to-clear, self-clearing, or reserved-for-zero. Names like `*_IRQ_CLR`, `*_SOFT_RESET`, `*_OVRD`, `*_DONE`, and `*_STATUS` imply different access rules that must be verified in runtime code or hardware documentation.
- Reset, clock, PLL, PMA, RTUNE, RX adaptation, FIFO, lane request, and PCS coefficient fields likely have sequencing constraints. Treating these macros as independent toggles can produce failed link training, stale status, missed interrupts, or invalid PHY calibration.
- Many values are 16-bit masks with an `L` suffix, but several PCS/global fields use wider masks. Consumers must rely on the exact mask width instead of assuming all fields fit a halfword.
- Reserved-bit masks are exposed as normal symbols. Driver code should avoid writing reserved fields unless a documented helper preserves existing values.
- This generated header provides no validation that masks are contiguous, match their shifts, or agree with the hardware XML/specification that produced them.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the full `DWC_E12MP_PHY_X4_NS_X4_0_RAWLANEX_DIG_AON_RTUNE_TXUP_VAL` group, including the register comment and shift definitions.
- Earlier chunks are needed for the address-block context and preceding `X4_0_RAWLANEX` PHY registers before `RTUNE_TXUP_VAL`.
- The next chunk is needed for the rest of `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, including additional shift fields and all masks.
- Companion NBIO 6.1 address headers are needed to resolve the visible register names to offsets/indices.
- Runtime consumers outside this slice define programming order for PHY initialization, RX adaptation, interrupt clear/mask handling, PMA override handshakes, KPFIFO/KPNP lane requests, PCS soft resets, PCIe x16 lane coefficients, and MPLLA/MPLLB calibration.
- The generated source specification is not visible here, so semantic meaning beyond field names and bit positions remains externally defined.


### chunk_d602e95103f6_0027 lines 64107-66460

# Chunk Research: chunk_d602e95103f6_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 64107-66460

## Scope And Role

This chunk is a generated AMDGPU NBIO 6.1 shift/mask header slice. It contains preprocessor constants only; it defines no C functions, structs, enums, storage, branches, loops, or runtime allocation.

The visible API is the bitfield macro namespace for a Synopsys/DesignWare-style E12MP x4 PCIe PHY block instance named `DWC_E12MP_PHY_X4_NS_X4_1`. Downstream AMDGPU register-access code combines these `__SHIFT` and `_MASK` constants with companion address/default headers to compose, update, and decode 16-bit PHY register words.

The line window starts inside `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`, covers a large supervisor/MPLL/RTUNE section and almost all of lane 0 digital/analog PHY control/status fields, then ends at the first shift of `LANE1_DIG_ASIC_RX_OVRD_IN_1`.

## APIs And Exported Constants

The exported names follow the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset used to encode or extract a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask used to isolate, clear, or preserve a field.
- `//<REGISTER>` comments group the following shift/mask definitions.

This chunk has 2,138 `#define` lines across 217 visible register groups: 1,068 shift macros and 1,070 mask macros. Most masks are 16-bit literals with an `L` suffix, matching the narrow PHY-register layout used throughout this section.

Major visible register families:

- `SUP_DIG_MPLLA_*`: tail of MPLLA power-control override, MPLLA power-control status, timing thresholds, coarse-tune/skipcal controls, and spread-spectrum clocking phase/frequency fields.
- `SUP_DIG_MPLLB_*`: complete MPLLB calibration control, override, power-control status, timing thresholds, coarse tune, skip calibration, and SSC fields mirroring the MPLLA layout.
- `SUP_ANA_MPLLA_*` and `SUP_ANA_MPLLB_*`: analog MPLL miscellaneous, override, and ATB measurement/control fields for both PLLs.
- `SUP_ANA_RTUNE_*`, `SUP_ANA_SWITCH_*`, `SUP_ANA_BG`, and `SUP_DIG_RTUNE_*`: RTUNE comparator/control fields, switch power/misc measurement muxing, bandgap controls, RTUNE counters, status, set values, and per-direction status outputs.
- `LANE0_DIG_ASIC_*`: lane 0 ASIC-facing override and mirror fields for lane loopback, TX/RX request/ack, P-state, rate, width, MPLL selection, TX pre/main/post cursor controls, RX VCO/ref load values, CDR/alignment/termination controls, and RX equalizer override/status fields.
- `LANE0_DIG_TX_PWRCTL_*` and `LANE0_DIG_TX_LBERT_CTL`: lane 0 TX P-state programming, TX power-up timing, and loopback/BERT test fields.
- `LANE0_DIG_RX_PWRCTL_*`, `LANE0_DIG_RX_VCOCAL_*`, `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, `LANE0_DIG_RX_ADPTCTL_*`, and `LANE0_DIG_RX_STAT_*`: lane 0 RX P-state programming, timing, VCO calibration, alignment, LBERT, CDR, DPLL frequency bounds, adaptation controller configuration/status, and RX statistics/match counters.
- `LANE0_DIG_ANA_*` and `LANE0_ANA_*`: lane 0 digital-to-analog override outputs plus direct analog TX/RX power, termination, equalization, ATB, DCC, CDR/AFE, slicer, calibration mux, and status fields.
- `LANE1_DIG_ASIC_*`: beginning of lane 1 ASIC-facing override fields through `RX_OVRD_IN_0`, plus the first shift for `RX_OVRD_IN_1`.

## Control Flow

There is no direct runtime control flow in this chunk. It is declarative register metadata.

The structural flow is sequential hardware-block metadata:

1. Finish an MPLLA override register that began before this range.
2. Define MPLLA status/timers/SSC fields, then the corresponding MPLLB control/status/timer/SSC fields.
3. Define common supervisor analog and RTUNE fields.
4. Define lane 0 ASIC override and ASIC mirror fields for TX/RX control paths.
5. Define lane 0 TX power-control and RX power/calibration/CDR/DPLL/adaptation/statistics fields.
6. Define lane 0 digital-analog and direct analog TX/RX control/status fields.
7. Start the repeated lane 1 ASIC override block.

Runtime control flow is expected in callers outside this file: driver code selects an NBIO/PHY register address, builds a value by masking and shifting fields from this header, performs MMIO/SMN register writes or read-modify-writes, then polls status bits such as PLL state, ACK, calibration-ready, CDR status, RTUNE status, VCO status, or RX statistics.

## State And Data

All state described here is hardware state encoded in register bitfields, not software-owned state.

Important state categories:

- PLL and clock state: MPLLA/MPLLB calibration load counters, skip/external calibration flags, coarse tune values, power-control FSM state, PLL lock/power/clock-enable status, VCO/pclk/fbclk timing thresholds, fractional/SSC phase/frequency controls, and ATB measurement selections.
- Supervisor analog state: MPLL analog bias/power/PLL control overrides, RTUNE comparator mode/value, switch measurement selection, bandgap enable/voltage/current test fields, and RTUNE RX/TX up/down set/status values.
- Lane handshake state: lane loopback, TX/RX request and ACK, data enable, reset, low-power detect, rate, width, P-state, MPLL selection, detect-RX request/result, and override-enable bits.
- TX lane state: TX disable/beacon/VBOOST/IBOOST, main/pre/post cursor values and override enables, P0/P0S/P1/P2 power-state contents, analog/digital enable controls, reset/data/serializer controls, RX detect permission, power-up timing, and LBERT trigger/pattern state.
- RX lane state: RX reset/invert/data enable/request, CDR tracking/SSC/alignment, LOS threshold and filters, termination mode, AFE/DFE adaptation enables, VCO/ref load values, P-state power contents, VCO calibration controls/status, CDR gain/counter/status, DPLL frequency/bounds, and adaptation controller thresholds/gains/saturation/error-initialization fields.
- RX statistics and debug state: match masks/values, status sample counters, stat count outputs, calibration comparison clock control, and multiple status-control selector fields.
- Lane analog state: TX term/equalization/boost override outputs, RX power/VCO/calibration/DAC/AFE/CTLE/scope/slicer controls, analog status bits, ATB muxes, DCC override codes, CDR AFE settings, RX termination, and regulator/slicer measurement controls.

Many fields are repeated as value/enable pairs, such as `*_OVRD_*` plus `*_EN`, or register-state mirrors paired with override inputs. Consumers usually must program the value bits and the relevant enable bit together for the intended hardware effect.

## Dependencies

This chunk depends on the generated AMDGPU ASIC-register include ecosystem:

- Companion NBIO 6.1 address headers provide the register offsets or SMN addresses. This `*_sh_mask.h` file only provides field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` contains default values for the same `DWC_E12MP_PHY_X4_NS_X4_1_*` registers, including the MPLLA/MPLLB, lane 0, and lane 1 groups visible here.
- Earlier and later sections of `nbio_6_1_sh_mask.h` provide adjacent fields in the same macro namespace. This chunk begins and ends in the middle of logical register families.
- Downstream register helper macros/functions must preserve the generated spelling exactly. Field names are long and highly repetitive; compile-time checking generally verifies only that a macro exists, not that the caller paired the correct register instance with the correct field.

Repository search in this range primarily finds the generated header and the companion defaults, indicating these exact long PHY field names may be consumed indirectly through generated tables or only by low-level bring-up/debug paths rather than by many hand-written C call sites.

## Risks And Edge Cases

- These macros are hardware ABI data. A wrong shift or mask can compile cleanly while programming the wrong PHY bits, affecting PCIe link training, PLL lock, calibration, equalization, power sequencing, or debug measurements.
- The chunk starts at line 64107 inside `SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD`. The first shifts for `OVRD_SEL`, `MPLL_FBDIGCLK_EN`, and `MPLL_PCLK_EN`, plus the register comment marker, are outside this chunk.
- The chunk ends at line 66460 after only `LANE1_DIG_ASIC_RX_OVRD_IN_1__RX_REF_LD_VAL__SHIFT`. The rest of that lane 1 register and subsequent lane 1 groups are outside this chunk.
- MPLLA and MPLLB groups are near mirrors but not safely interchangeable. Copying an `MPLLA` field into an `MPLLB` register access, or vice versa, can silently target the wrong PLL block.
- Lane 0 and lane 1 ASIC override groups are repeated. Cross-lane copy errors can compile because field layouts are similar and macro names differ only by lane number.
- Reserved fields have explicit masks. Write paths should preserve read values or use known-safe defaults rather than writing arbitrary reserved bits.
- Status, ACK, and override-enable fields have different semantics even when adjacent. Polling an ACK bit with a value mask, or setting an override-enable without first setting the intended override value, can produce stale state or force unintended link behavior.
- Several values span multiple related registers, including TX cursor settings, RX load values, CDR/DPLL/adaptation parameters, and statistics/match controls. Partial updates can leave hardware in an inconsistent tuning state.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_1_SUP_DIG_MPLLA_MPLL_PWR_CTL_MPLL_OVRD` is in the previous chunk, including the comment marker and first three field shifts.
- Earlier supervisor input/mirror registers such as MPLLA/MPLLB reference clock, divider, ASIC input, and broader power/override setup are before this line range.
- The remainder of `DWC_E12MP_PHY_X4_NS_X4_1_LANE1_DIG_ASIC_RX_OVRD_IN_1` and the rest of lane 1 digital, analog, RX/TX power, calibration, and status coverage continue after this chunk.
- Register addresses, register widths, reset/default values, and any higher-level programming sequences are not defined in this shift/mask chunk and must be resolved from companion NBIO generated headers and AMDGPU driver code.


### chunk_75ab60699028_0028 lines 66461-68826

# Chunk Research: chunk_75ab60699028_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 66461-68826

## Scope

This chunk is a generated NBIO 6.1 shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_1` PHY lane registers. It contains C preprocessor constants only; there are no functions, structs, enums, conditionals, loops, allocations, or direct MMIO operations in the chunk itself.

The requested range starts inside the `LANE1_DIG_ASIC_RX_OVRD_IN_1` register field list, covers a large run of Lane1 digital and analog PHY fields, then starts the equivalent Lane2 digital PHY sequence. It ends inside `LANE2_DIG_RX_CDR_CDR_CTL_0`, before that register's final masks.

Within the requested range there are 2,153 `#define` directives: 1,077 `__SHIFT` constants and 1,076 `_MASK` constants. The mismatch is caused by chunk boundaries cutting through registers. There are 213 visible register comment anchors.

## APIs And Data Defined

The exported API is the generated AMD register-field macro convention:

- `DWC_E12MP_PHY_X4_NS_X4_1_<REGISTER>__<FIELD>__SHIFT`: bit offset for a field.
- `DWC_E12MP_PHY_X4_NS_X4_1_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Visible Lane1 register families include:

- `LANE1_DIG_ASIC_*`: lane, TX, RX, RX equalization, RX CDR/VCO, override input/output, ASIC input/output, ACK/status, loss-of-signal, adaptation status, TX/RX request/reset/data/loopback, P-state/rate/width, and TX cursor/equalization fields.
- `LANE1_DIG_TX_*`: TX power-control P-state definitions for P0, P0S, P1, and P2; TX power-up timing registers; and TX LBERT control.
- `LANE1_DIG_RX_PWRCTL_*`: RX power-control P-state definitions for P0, P0S, P1, and P2; RX power-up timing; and RX analog adaptation enable.
- `LANE1_DIG_RX_VCOCAL_*`: RX VCO calibration controls, timing, and status, including frequency tune, reset, continuous calibration, done, counter, and up/correct indications.
- `LANE1_DIG_RX_CDR_*` and `LANE1_DIG_RX_DPLL_*`: CDR phase-detector, SSC count, integral/proportional gain, VCO load reference, CDR state/status, and DPLL frequency/bound fields.
- `LANE1_DIG_RX_ADPTCTL_*`: RX adaptation configuration, resets, attenuator/VGA/CTLE/DFE tap status, slicer controls, VDAC offsets, error/bypass offsets, statistic match/control/sample/counter fields, and calibration comparator clock control.
- `LANE1_DIG_ANA_*`: digital-visible analog override outputs and analog status for TX and RX, including TX term/equalization, RX control/power/VCO/DAC/AFE/CTLE/scope/slicer/IQ/calibration controls.
- `LANE1_ANA_*`: analog TX/RX measurement and override fields for TX power, alternate bus, ATB, VBOOST, termination code, IBOOST, TX clock/misc, RX DCC/power/CDR/term/slicer/ATB/calibration/misc blocks.

Visible Lane2 register families include:

- `LANE2_DIG_ASIC_*`: lane override, TX/RX override, ASIC input/output, equalization, CDR/VCO, ACK/status, LOS, loopback, request/reset/data, rate/width/P-state, and cursor fields.
- `LANE2_DIG_TX_*`: TX P-state, power-up timing, and LBERT control fields.
- `LANE2_DIG_RX_PWRCTL_*`: RX P-state, power-up timing, and RX adaptation enable fields.
- `LANE2_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields.
- `LANE2_DIG_RX_RX_ALIGN_XAUI_COMM_MASK`, `LANE2_DIG_RX_LBERT_*`, and the beginning of `LANE2_DIG_RX_CDR_CDR_CTL_0`.

Most masks are 16-bit-style field masks with an `L` suffix, such as `0x0001L`, `0x00F0L`, `0xFF00L`, or `0xFFFFL`. Reserved and `NC*` fields are defined alongside functional fields, so consumers can preserve or intentionally address full register layouts.

## Control Flow

There is no direct runtime control flow in this chunk. These constants affect control flow indirectly when included by AMDGPU or power-management code and used through register helper macros.

The typical consuming flow is:

1. A source file includes `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and sometimes `nbio_6_1_default.h`.
2. Driver code names a register and field through helpers such as `REG_SET_FIELD`, `WREG32_FIELD15`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, or `WREG32_PCIE`.
3. The preprocessor resolves the generated shift and mask constants for packing, unpacking, or read-modify-writing hardware register values.
4. Hardware state changes or is observed through NBIO, PCIe, BIF, mailbox, doorbell, interrupt, and PHY-related registers.

For this chunk's `DWC_E12MP...` lane fields specifically, the visible source tree does not show direct non-header C references. The definitions still form part of the NBIO 6.1 generated register-field contract and pair with default-value macros in `nbio_6_1_default.h`.

## State And Data Effects

The chunk has no software-owned mutable state. It describes hardware state layouts for a PCIe/PHY lane block.

Important hardware state categories represented here include:

- Lane override state: explicit override values and enable bits for lane, TX, RX, equalization, VCO load, RX CDR, loopback, termination, LOS, and analog controls.
- TX datapath state: reset, invert, data enable, request/ACK, low-power detect, P-state, rate, width, MPLL select, receiver detect, beacon, boost, and pre/main/post cursor fields.
- RX datapath state: reset, invert, data enable, request/ACK, P-state, rate, width, divide clock enable, analog AFE/DFE adaptation, CDR tracking, CDR SSC, alignment, clock shift, LOS threshold/filtering, and termination mode.
- Power sequencing state: TX/RX P-state power-control fields and power-up timing controls for analog blocks, CDR, deserializer, VCO, clocks, and fast/skip wait options.
- Calibration and adaptation state: RX VCO calibration control/status, DPLL frequency and bounds, RX adaptation knobs, DFE tap status, slicer offsets, statistic counters, match controls, and calibration comparator clock controls.
- Analog override/measurement state: TX/RX analog power, termination, equalization, ATB measurement, VBOOST/IBOOST, DAC, CTLE, scope, IQ phase/sense, calibration muxes, and analog status.

Many fields are paired as value-plus-enable or status-plus-control fields. Correct behavior depends on consumers setting the value field and its override/enable bit coherently, and on treating status/ACK fields according to hardware semantics not encoded by this header.

## Dependencies

Direct include sites for `nbio_6_1_sh_mask.h` in this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`

The companion generated headers are:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains defaults for many visible `DWC_E12MP...` lane registers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, which supplies NBIO register offsets for many other NBIO 6.1 registers included by the same C users.

Runtime access depends on AMD register helper conventions and SOC15/PCIE accessors. `nbio_v6_1.c` uses this generated field namespace for NBIO/BIF/PCIE setup such as HDP flush controls, memory-size reads, doorbell aperture/range setup, interrupt control, PCIE clock/power features, LTR, and ordering/configuration fields. `mxgpu_ai.c` uses the same include set for SR-IOV mailbox register access and interrupt enables.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any incorrect shift or mask can compile cleanly while programming the wrong PHY bit.
- The chunk is heavily repetitive across lanes and register families. Generator drift or copy errors between Lane1 and Lane2 would be hard to catch from C compilation alone.
- Reserved and `NC*` masks are present. Consumers should avoid clobbering reserved bits unless an authoritative hardware sequence requires it.
- Override/value pairs are risky: setting a value without its enable bit may have no effect, while leaving an override enabled can force PHY behavior beyond the intended sequence.
- RX CDR, VCO calibration, DPLL, termination, and analog power fields are link-critical. Bad field definitions can cause training failures, unstable links, lost receiver detect, or power-state transition failures.
- Status, ACK, and counter fields need correct directionality. Treating a status bit as writable control, or an ACK/clear bit as passive status, can lose events or leave stale hardware state.
- This file is generated hardware ABI data. Manual edits should be treated as hardware-contract changes and validated against the authoritative register database.

## Unresolved Cross-Chunk References

- Line 66461 starts after the `LANE1_DIG_ASIC_RX_OVRD_IN_1__RX_REF_LD_VAL__SHIFT` field and the register comment at lines 66459-66460, so the first visible register is incomplete.
- The preceding `LANE1_DIG_ASIC_RX_OVRD_IN_0` register and the start of the Lane1 ASIC override sequence are in the previous chunk.
- Line 68826 ends before `LANE2_DIG_RX_CDR_CDR_CTL_0__DTB_SEL_MASK` and `LANE2_DIG_RX_CDR_CDR_CTL_0__RESERVED_15_11_MASK` at lines 68827-68828, so the final visible register is incomplete.
- The next chunk continues with `LANE2_DIG_RX_CDR_CDR_CTL_1` and likely the rest of Lane2 RX CDR, DPLL, adaptation, analog, and later lane/register families.
- Exact address mapping for these `DWC_E12MP...` field names is not visible in `nbio_6_1_offset.h` under the same symbol spelling in this repository slice; address/register access semantics may come from another generated path, indirect register mechanism, firmware tables, or unused generated coverage.
- Reset values are visible in `nbio_6_1_default.h`, but field access permissions, write-one-to-clear behavior, programming order, timing requirements, and side effects are not encoded in this chunk.


### chunk_cd27b4fd5dfa_0029 lines 68827-71203

# Chunk Research: chunk_cd27b4fd5dfa_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 68827-71203

## Scope

This chunk is part of AMD NBIO 6.1 generated register field metadata for the DWC E12MP PHY X4 namespace. It contains C preprocessor macros only: each field is represented by a `__SHIFT` macro giving the least-significant bit position and a matching `_MASK` macro giving the bit mask within a 16-bit register image.

The range starts in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_DIG_RX_CDR_CDR_CTL_0` at its `DTB_SEL_MASK` and `RESERVED_15_11_MASK` definitions, then covers the remainder of the lane 2 RX CDR/adaptation/stat/analog sections. It then transitions into lane 3 and covers ASIC override/input/output fields, TX/RX power control, VCO calibration, RX CDR/adaptation/stat sections, and the start of lane 3 digital analog RX override/calibration fields. The range ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.

## APIs and Data Surface

The public API surface is a flat macro namespace:

- `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_*__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_*_MASK` macros for lane 2 fields.
- `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_*__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_*_MASK` macros for lane 3 fields.
- All values are integer constants with hexadecimal notation and an `L` suffix on masks.
- Register names are documented by generated `//DWC_...` comments immediately before each group.

The macros are consumed by code that constructs, extracts, or updates register bitfields, typically with patterns such as `(value << FIELD__SHIFT) & FIELD_MASK` or `(reg & FIELD_MASK) >> FIELD__SHIFT`. This header does not define register addresses, access functions, structs, enums, or inline helpers.

Major lane 2 register groups visible in this chunk:

- RX CDR and DPLL: `DIG_RX_CDR_CDR_CTL_1` through `_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, `DIG_RX_DPLL_FREQ_BOUND_0/1`.
- RX adaptation control and status: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset controls, ATT/VGA/CTLE/DFE tap status, VDAC offsets, slicer controls, error levels, and bypass offsets.
- RX statistic/pattern matching: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, and `STAT_CNT_0` through `_6`.
- Digital analog overrides/status: TX override, TX termination/equalization, RX control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ controls, and `DIG_ANA_STATUS_0/1`.
- Analog TX/RX controls: TX measurement, power override, alternate bus, ATB, vboost, termination, iboost, clock override, misc, and RX ATB/DCC/power/cal mux/term/slicer/vreg controls.

Major lane 3 register groups visible in this chunk:

- ASIC lane/TX/RX override and raw ASIC input/output groups, including TX main/pre/post cursor control, RX adaptation controls, equalizer fields, RX CDR/VCO inputs, acknowledgements, LOS, valid, and adaptation status.
- TX power control: TX P-states `P0`, `P0S`, `P1`, `P2`, TX power-up timing registers, and TX LBERT control.
- RX power control and VCO calibration: RX P-states `P0`, `P0S`, `P1`, `P2`, RX power-up timing/control, VCO calibration controls/timers/status, RX XAUI comma mask, and RX LBERT status.
- RX CDR/DPLL/adaptation/stat blocks that mirror the lane 2 groups, but under the lane 3 prefix.
- Start of lane 3 digital analog override/calibration: TX override, TX termination/equalization, RX control/power/VCO/calibration, RX DAC control, and the start of RX DAC control override.

## Control Flow

There is no executable control flow in this chunk. The only ordering is generated declaration order:

1. The chunk continues lane 2 RX CDR definitions from a previous chunk.
2. It proceeds through lane 2 RX adaptation, statistic, digital analog, and analog register field groups.
3. It transitions to lane 3 at `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ASIC_LANE_OVRD_IN`.
4. It proceeds through lane 3 ASIC interface, TX/RX power management, RX VCO/CDR/adaptation/stat, and digital analog groups.
5. It stops before completing `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.

Any runtime sequencing, such as how firmware or the DRM driver programs power states, adaptation, CDR, VCO calibration, LBERT, or analog overrides, is outside this header and must be inferred from call sites that include this file and the companion address header.

## State and Bitfield Semantics

The chunk describes hardware state encoded in 16-bit register fields. State categories include:

- Clock/data recovery and spread-spectrum tracking: CDR control/status, DPLL frequency, frequency bounds, PHUG/FRUG gain/status, SSC on/off counters, and DPLL gain overrides.
- RX adaptation state: ATT, VGA, CTLE, DFE tap enable/configuration, adaptation thresholds, adaptation step sizes, reset bits, status done bits, adapted codes, slicer settings, VDAC offsets, and error slicer levels.
- Statistics and pattern matching: sample counters, match patterns/masks, counter enables, statistic/correlation source selectors, valid-loss clear/control bits, and calibration comparator clock controls.
- TX analog state: TX data/clock/refgen/serial/reset enables, data rate, divider enables, RX detect enable, termination code overrides, equalization attenuation/pre/post controls, vboost, iboost, loopback, ATB, and measurement routing.
- RX analog state: LOS/AFE/clock/CDR/deserializer power enables, RX adaptation and DFE tap enables, VCO startup/frequency tuning/override, calibration mux and comparator controls, DAC override, AFE ATT/VGA/CTLE, scope, slicer, IQ phase/sense, DCC, power override, term controls, and ATB/vreg measurement routing.
- Lane 3 ASIC-facing state: override enable bits, raw ASIC in/out mirrors, P-state fields, power-up timings, VCO calibration status, LBERT controls/errors, and RX alignment/mask controls.

Most groups reserve unused upper bits through `RESERVED_*` shift/mask macros. These reserved definitions are part of the generated ABI and allow callers to preserve or explicitly mask reserved bits if they build whole-register values.

## Dependencies

This chunk depends on the broader generated register header set:

- Companion address/offset definitions are expected in the related NBIO 6.1 address header; this file only gives shifts and masks.
- Callers need MMIO/register access helpers elsewhere in the AMDGPU DRM driver to read and write the physical registers.
- The macro naming convention must remain aligned with sibling generated headers and with lane 0/1/2/3 repeated blocks, because call sites may use generated names directly or through token-pasting helpers.
- Hardware semantics come from the DWC E12MP PHY and AMD NBIO register specification, not from this header.

## Risks

- This range is generated and highly repetitive; hand edits are high risk because a one-bit shift or mask typo can silently corrupt hardware programming.
- The chunk includes lane-replicated definitions. Copy/paste or generation mistakes between lane 2 and lane 3 would be difficult to notice by code review alone.
- The line range begins and ends mid-register group, so any standalone analysis of only this chunk is incomplete for the boundary registers.
- Reserved-bit masks are present and may be used by callers. Treating reserved fields as writable feature bits could cause undefined hardware behavior.
- Some field names expose low-level analog controls (`VCO`, `CDR`, `DFE`, `SLICER`, `IBOOST`, `VBOOST`, `ATB`). Incorrect values could affect link training, stability, power sequencing, or diagnostics.
- The macros have no type checking. Misusing a lane 2 mask with a lane 3 address, or using a mask without the corresponding shift, will compile.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_1_LANE2_DIG_RX_CDR_CDR_CTL_0` starts before this range. Lines 68827-68828 contain only its final masks, while the field comments and shift definitions are in the previous chunk.
- `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD` continues after this range. Lines 71200-71203 include the register comment, two shifts, and the `RX_CAL_DAC_CTRL_OVRD_MASK`; the `RESERVED_15_1_MASK` and following lane 3 analog RX groups are in the next chunk.
- The lane 2 section itself likely started in earlier chunks and may have prior ASIC/power/VCO/LBERT definitions not visible here.
- The lane 3 analog RX section continues after this range with DAC selector, AFE, scope, slicer, IQ, status, and analog register groups by analogy with the lane 2 block.
- Actual register offsets, register access paths, and call-site usage are outside this chunk.


### chunk_747daa82abbe_0030 lines 71204-73879

# Chunk Research: chunk_747daa82abbe_0030

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 71204-73879

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains compile-time C preprocessor constants only: no functions, structs, runtime branches, or executable control flow. The public surface is a set of `#define` macros named as:

`DWC_E12MP_PHY_X4_NS_X4_1_<register>__<field>__SHIFT`
`DWC_E12MP_PHY_X4_NS_X4_1_<register>__<field>_MASK`

The chunk has 1,903 macro definitions: 951 `__SHIFT` constants and 952 `_MASK` constants. The one-count mismatch is because line 71204 starts with the final mask of a register whose earlier shift/mask lines are in the previous chunk.

## API Surface

The macros expose bit-field positions and masks for Synopsys DWC E12MP PHY X4 namespace `DWC_E12MP_PHY_X4_NS_X4_1`. Callers use these constants with MMIO register values to pack, extract, or update individual fields, typically by masking with `*_MASK` and shifting by `*__SHIFT`.

The first part of the chunk covers lane 3 analog and digital analog PHY fields:

- `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`: only the trailing `RESERVED_15_1_MASK` appears in this chunk; the rest is in the previous chunk.
- `LANE3_DIG_ANA_RX_DAC_CTRL_SEL`, `RX_AFE_ATT_VGA`, `RX_AFE_CTLE`, `RX_SCOPE`, `RX_SLICER_CTRL`, `RX_ANA_IQ_PHASE_ADJUST`, `RX_ANA_IQ_SENSE_EN`, `RX_ANA_CAL_DAC_CTRL_EN`, `RX_ANA_SIGNALS_CHANGES_ENABLE`, and `RX_ANA_PHASE_ADJUST_CLK`: RX analog calibration, AFE, CTLE, scope, slicer, IQ phase, update-enable, and self-clear-disable fields.
- `LANE3_DIG_ANA_STATUS_0` and `LANE3_DIG_ANA_STATUS_1`: status/readback fields for clock-shift acknowledge, RX detect results, loopback state, loss-of-signal, calibration result, scope data, and VCO counter.
- `LANE3_ANA_TX_*`: TX override, power, alternate bus, analog test bus, voltage boost, termination code, iboost, clock override, and miscellaneous fields.
- `LANE3_ANA_RX_*`: RX analog test bus, DCC override, power controls, CDR/AFE observation, loopback/deserializer/DFE overrides, calibration muxes, termination, slicer control, and regulator/ATB observation fields.

The second, much larger part is raw common digital memory:

- `RAWCMN_DIG_MEM_CMN2_B0_R0` through `RAWCMN_DIG_MEM_CMN2_B7_R31`: 256 register blocks.
- `RAWCMN_DIG_MEM_CMN3_B0_R0` through `RAWCMN_DIG_MEM_CMN3_B7_R31`: 256 register blocks.
- `RAWCMN_DIG_MEM_CMN4_B0_R0` through `RAWCMN_DIG_MEM_CMN4_B6_R31`: 224 register blocks in this chunk.

Each raw memory register in this range exposes a single `DATA` field with `DATA__SHIFT` equal to `0x0` and `DATA_MASK` equal to `0xFFFFL`, so each represents a full 16-bit word.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual grouping:

1. A partial carry-over line for `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD`.
2. Complete lane 3 digital analog RX and status register field definitions.
3. Complete lane 3 analog TX/RX override, power, ATB, calibration, and status-related field definitions.
4. Uniform raw common digital memory word definitions for CMN2, CMN3, and part of CMN4.

Consumer code supplies all control flow by deciding when to read/write the corresponding MMIO registers and how to compose these masks and shifts.

## State Model

This file does not own runtime state. It describes hardware register layout for state held in the NBIO PHY hardware. Visible state categories include:

- RX calibration/control state: DAC selection and enable bits, AFE attenuation/VGA/CTLE settings, slicer controls, IQ phase adjustment, and analog signal update strobes.
- RX/TX override state: explicit override bits paired with register-value bits for loopback, clocks, power enables, DCC/AFE enable, DFE/deserializer enable, termination, boost, and slicer settings.
- Observation/status state: RX loss-of-signal, calibration result, scope data, RX detect result, VCO counter, analog test bus selections, and measurement mux selectors.
- Raw memory state: 16-bit data words in common digital memory banks CMN2, CMN3, and CMN4.

Many fields named `RESERVED_*`, `NC*`, or similar are included as masks/shifts. These should be treated as hardware-defined reserved or not-connected bits unless another source establishes valid write semantics.

## Dependencies

The chunk depends on the broader generated register header convention used by AMDGPU ASIC register headers:

- Register address macros are expected elsewhere, likely in the paired `nbio_6_1_offset.h` or adjacent sections of this same generated family. This chunk supplies only field masks and shifts.
- Consumers must include this header through the AMDGPU/NBIO register access layer and combine these constants with the matching register offsets.
- Correct use depends on the underlying hardware register specification for DWC E12MP PHY X4 NBIO 6.1. The macros do not encode access permissions, reset values, side effects, or timing requirements.

The raw common memory definitions are formulaic but still depend on exact generated naming. Code that derives names or expects contiguous bank/register numbering must account for this chunk boundary ending at `CMN4_B6_R31`.

## Risks

- Because this is generated hardware-layout data, a single wrong shift or mask silently corrupts MMIO field programming. The chunk contains no type checking or runtime validation.
- Reserved masks are exposed like ordinary fields. Callers writing whole registers must avoid unintentionally setting reserved or not-connected bits unless the hardware programming guide explicitly permits it.
- Several fields are override-enable/value pairs. Programming the value bit without the corresponding override bit, or leaving an override enabled after a transient operation, can change PHY behavior in ways not obvious from the macro names alone.
- Self-clearing controls appear in the digital analog RX calibration/update/phase-adjust area. Callers need hardware-specific sequencing; the macros only name `*_SELF_CLEAR_DISABLE` bits.
- Raw memory registers expose full 16-bit `DATA` fields, but the semantic content of each word is not visible here. Treating these as generic storage without the relevant microcode/table layout is risky.
- The line range is split at both ends. Automated analysis that assumes each chunk begins and ends on register-block boundaries will miss context for the first partial register and the next CMN4 bank.

## Unresolved Cross-Chunk References

- Previous chunk context is required for the full `LANE3_DIG_ANA_RX_DAC_CTRL_OVRD` register. This chunk contains only `DWC_E12MP_PHY_X4_NS_X4_1_LANE3_DIG_ANA_RX_DAC_CTRL_OVRD__RESERVED_15_1_MASK` at line 71204; its comment and other field definitions are immediately before this range.
- Earlier lane 3 digital analog RX registers such as `LANE3_DIG_ANA_RX_CAL` and `LANE3_DIG_ANA_RX_DAC_CTRL` are visible immediately before this chunk and likely belong to the same programming sequence as the calibration/DAC/select fields here.
- Next chunk context is required for the continuation of `RAWCMN_DIG_MEM_CMN4`: this chunk ends at `CMN4_B6_R31`, while `CMN4_B7_R0` begins at line 73880.
- Register offsets, reset values, access widths, and read/write side effects are not present in this `*_sh_mask.h` chunk and must be resolved from sibling generated headers or hardware documentation.


### chunk_19bb355e6459_0031 lines 73880-76483

# Chunk Research: chunk_19bb355e6459_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 73880-76483

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header slice for a Synopsys `DWC_E12MP_PHY_X4_NS_X4_1` PHY instance. It contains only comment labels and C preprocessor `#define` constants for register field shifts and masks. There are no functions, structs, variables, conditionals, or executable statements in this range.

The range starts exactly at `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMN_DIG_MEM_CMN4_B7_R0` and ends exactly at `DWC_E12MP_PHY_X4_NS_X4_1_RAWLANE1_DIG_PCS_XF_RX_TXPRE_DIR`. It covers 1,948 macro definitions: 974 `__SHIFT` values and 974 matching `_MASK` values.

## APIs And Data Defined

The "API" exposed by this chunk is a set of preprocessor symbols consumed by AMD register access code. Each field normally has a pair:

- `...__FIELD__SHIFT`, the bit offset of the field inside the register.
- `...__FIELD_MASK`, the corresponding field mask, written as an `L`-suffixed hexadecimal literal.

The main register families visible here are:

- Raw common digital memory windows: `RAWCMN_DIG_MEM_CMN4_B7_R0` through `R31`, `RAWCMN_DIG_MEM_CMN5_B0` through `B7_R31`, and `RAWCMN_DIG_MEM_CMN6_B0` through `B6_R31`. Each register exposes a full 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- Common digital control and MPLL override registers: `RAWCMN_DIG_CMN_CTL`, `MPLLA_*_OVRD_IN`, and `MPLLB_*_OVRD_IN`. These define PHY functional reset, MPLL bandwidth override value/enable fields, SSC range, fractional-N control, SSC clock select, and SSC enable override bits.
- Lane 0 PCS transfer registers: `RAWLANE0_DIG_PCS_XF_TX_*` and `RAWLANE0_DIG_PCS_XF_RX_*`. These include TX/RX override inputs, PCS inputs, override outputs, PCS acknowledgements, RX adaptation acknowledgement/FOM, TX pre/main/post direction feedback, and lane number.
- Lane 0 FSM and always-on status/configuration registers: `RAWLANE0_DIG_FSM_*` and `RAWLANE0_DIG_AON_*`. These define FSM override and status bits, fast calibration flags, analog front-end and DFE offset fields, RX phase/IQ/RTUNE values, adaptation results, adaptation control words, and lane common-calibration status.
- Lane 0 interrupt, PMA, TX control, and RX control registers: `RAWLANE0_DIG_IRQ_CTL_*`, `RAWLANE0_DIG_PMA_XF_*`, `RAWLANE0_DIG_TX_CTL_*`, and `RAWLANE0_DIG_RX_CTL_*`. These define IRQ status/clear/mask bits, PMA lane and supervisor override handshakes, PMA TX/RX request/reset override bits, lane retune request, TX FSM/clock controls, RX FSM controls, LOS mask count, RX data-enable override counts, and continuous adaptation/off-cancellation status bits.
- Beginning of lane 1 PCS transfer registers: `RAWLANE1_DIG_PCS_XF_TX_*` and `RAWLANE1_DIG_PCS_XF_RX_*` through `RX_TXPRE_DIR`. These mirror the lane 0 PCS TX/RX control and status layout for the visible subset.

## Control Flow

There is no runtime control flow in this chunk. The only operations are compile-time macro substitutions.

The implied control flow is external: driver code includes this header, reads or writes MMIO/indirect PHY registers named in a companion address header, then uses these `_MASK` and `__SHIFT` constants to compose fields, extract fields, or poll hardware status. For example, external code may enable an override bit, program a matching override value, then poll an `ACK`, `DONE`, or status bit described by one of these masks.

## State And Data Effects

This chunk mutates no software state by itself. The constants describe mutable hardware state in the NBIO PHY:

- Common PHY state: functional reset, MPLLA/MPLLB bandwidth overrides, spread-spectrum control, fractional-N control, SSC clock selection, and SSC enable override.
- Common memory-backed register state: the large `RAWCMN_DIG_MEM_*` region exposes full-width 16-bit data words, likely firmware, microcode, tuning, or sequencer memory/register windows whose semantic meaning is not visible in this mask-only header slice.
- Lane PCS state: TX/RX reset and request signaling, P-state, low-power detect, width, rate, MPLL selection/enable, master MPLL state, detect-RX request/result, override enable, vboost/iboost, RX adaptation controls, VCO/reference load values, CDR low-frequency state, equalization inputs, and handshake acknowledgements.
- Lane FSM state: FSM jump address, command start, override enable, monitored memory address, current state, command-ready flag, ALU flags, wait-count status, read/write mask disable state, fast-path calibration indicators, and common-calibration init/done flags.
- Lane AON analog/adaptation state: AFE/DFE offsets, RX phase adjustment, IQ phase adjustment, MPLL coarse tune values, RTUNE values, RX adaptation output values for ATT/VGA/CTLE/DFE taps, slicer controls, and packed fast flags.
- Lane interrupt/PMA/control state: RX reset/request/rate/P-state/adaptation IRQ bits and clear bits, IRQ masks, PMA lane/supervisor override inputs and outputs, PMA request/reset override outputs, retune request, TX clock/FSM controls, and RX LOS/data-enable/continuous-status controls.

All visible masks fit 16-bit register fields, with reserved masks covering unused high bits such as `0xFFFEL`, `0xF000L`, `0xFC00L`, or `0x8000L`.

## Dependencies

This chunk depends on surrounding generated AMD ASIC register headers for complete use:

- The companion NBIO 6.1 offset/address header provides register addresses or indices. This `_sh_mask` header only defines field positions and masks.
- AMD GPU register helpers provide the macros or inline functions that combine address constants with these shift/mask symbols for MMIO or indirect register access.
- The field names and layouts are generated from the NBIO 6.1 hardware register database for the `DWC_E12MP_PHY_X4_NS_X4_1` PHY block.
- Runtime meaning depends on hardware-level PCIe/PHY concepts: PCS, PMA, MPLLA/MPLLB, spread-spectrum clocking, RX adaptation, equalization, DFE/AFE calibration, RTUNE, lane FSM sequencing, and interrupt clear/mask semantics.

No local includes, conditional compilation, helper macros, or type definitions appear in the requested range.

## Risks And Invariants

- The chunk is generated register data. Manual changes to field names, shifts, masks, or suffixes would compile but could silently program or decode the wrong hardware bits.
- Shift/mask pairs must remain aligned. Many fields share common names across lane 0 and lane 1, so endpoint/lane prefix mistakes are especially easy to miss in review.
- Reserved masks are present as first-class definitions. Driver code should avoid treating reserved fields as writable configuration unless the hardware specification explicitly requires preserving or setting them.
- The repeated `RAWCMN_DIG_MEM_*` registers all expose a full `DATA` field. Their individual semantic meaning is not recoverable from this chunk; consumers need the register database or higher-level code to know which memory word is safe to write.
- Override registers usually pair a value bitfield with an enable bitfield. Programming the value without the matching enable, or leaving an enable asserted after a sequence, can change PHY behavior outside this header's visibility.
- Handshake/status fields such as `ACK`, `CMD_RDY`, `*_DONE`, IRQ clear bits, and adaptation flags imply ordering, polling, and clear semantics that are not documented here. The masks alone do not describe whether bits are sticky, write-one-to-clear, read-only, or self-clearing.
- All constants are `L`-suffixed literals. They are intended as register bit patterns; consumers should apply them to unsigned register values rather than signed arithmetic paths.
- The line range cuts through a repeated lane schema. Symmetry with lane 0 is visible for lane 1 PCS fields through `RX_TXPRE_DIR`, but later lane 1 fields are outside this chunk.

## Unresolved Cross-Chunk References

- Lines before this chunk contain earlier common memory blocks, ending with `RAWCMN_DIG_MEM_CMN4_B6_R31`; this chunk starts at `CMN4_B7_R0`.
- Lines after this chunk continue lane 1 PCS and likely lane 1 FSM/AON/IRQ/PMA/TX/RX control definitions. The visible range ends after `RAWLANE1_DIG_PCS_XF_RX_TXPRE_DIR`, so `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`, and later lane 1 control/status blocks are not visible here.
- Companion register address definitions for these masks are outside this file range.
- Runtime accessor code, sequencing rules, locking, polling timeouts, and hardware side effects are in driver source files outside this chunk.
- The source register database that generated this file is not present in this chunk, so field reset values, access modes, and reserved-bit write requirements remain unresolved.


### chunk_c187f096ef6d_0032 lines 76484-78913

# Chunk Research: chunk_c187f096ef6d_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 76484-78913

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, types, storage objects, inline helpers, or runtime control flow. The constants define `__SHIFT` bit positions and `_MASK` values for Synopsys DWC E12MP PHY x4, namespace `DWC_E12MP_PHY_X4_NS_X4_1`, covering late RAWLANE1 fields, complete RAWLANE2 and most RAWLANE3 digital lane blocks, then the beginning of the shared `SUPX_DIG` block.

The visible registers are 16-bit field layouts for PCIe/SerDes PHY control and status. Most lane-local blocks repeat the same layouts across RAWLANE1, RAWLANE2, and RAWLANE3, while the `SUPX_DIG` section models shared reference clock, PLL, RTUNE, reset, level, and analog override interfaces.

## APIs And Constants

The exported API surface is a large set of macros named:

`DWC_E12MP_PHY_X4_NS_X4_1_<BLOCK>__<FIELD>__SHIFT`
`DWC_E12MP_PHY_X4_NS_X4_1_<BLOCK>__<FIELD>_MASK`

Consumers combine these constants with the companion register-address header and AMDGPU register access helpers to extract, construct, or update individual fields.

Major register families visible here:

- RAWLANE1 tail: PCS receive direction fields `RX_TXMAIN_DIR`, `RX_TXPOST_DIR`, `LANE_NUMBER`; FSM override/status/fast-calibration flags; AON analog offset, adaptation, RTUNE, slicer, common calibration, IRQ, PMA transfer, TX control, and RX control fields.
- RAWLANE2 complete visible block: PCS TX/RX override and PCS input/output fields, RX adaptation status/FOM, TX pre/main/post direction, lane number, FSM control/status/fast flags, AON offset/adaptation state, IRQ status/clear/mask, PMA override/handshake, TX clock/FSM control, and RX FSM/LOS/data-enable/continuous-status controls.
- RAWLANE3 parallel block: the same PCS, FSM, AON, IRQ, PMA, TX control, and RX control macro families as RAWLANE2 through `RX_CTL_ADAPT_CONT_STATUS`.
- Shared `SUPX_DIG`: ID code low/high, reference clock override input, MPLLA/B divider-clock override, MPLLA/B override inputs, supervisor RTUNE/resistance override input/output, level override, MPLLA/B ASIC input mirrors, shared ASIC input, level ASIC input, and the beginning of analog MPLLA override output.

Representative fields include `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLL_EN`, `MPLLB_SEL`, master MPLL states, TX/RX reset and request overrides, `DETRX_REQ` and `DETRX_RESULT`, RX VCO/ref load override fields, LOS threshold, adaptation request/continuous controls, equalization values, FSM command/jump/status bits, AFE/DFE offset/adapt values, IRQ latch/clear/mask bits, lane/supervisor RTUNE handshakes, PLL enable/multiplier/bandwidth/SSC fields, reference-clock source controls, PHY reset, bandgap enable, and analog MPLLA output controls.

## Control Flow

There is no executable control flow in this chunk. The only ordering is declarative and generated:

- A `//<REGISTER>` comment introduces each hardware register layout.
- `__SHIFT` definitions list each field's bit offset.
- `_MASK` definitions then list the corresponding field masks.
- Lane-local layouts are repeated with only the `RAWLANE<N>` prefix changing.

The conceptual hardware flow implied by the names is a PHY bring-up/control flow: PCS requests and overrides feed PMA handshakes; FSM status and fast flags describe calibration progress; AON registers expose analog/adaptation state; IRQ registers latch and clear RX events; shared `SUPX_DIG` registers coordinate reference clock, PLL, RTUNE, reset, and level controls. This header only names fields for those operations; it does not implement sequencing, polling, barriers, or read/modify/write behavior.

## State Model

The macros do not hold state. They describe bit positions for hardware state held in NBIO/DWC PHY registers.

State modeled in this chunk includes:

- Lane PCS state for TX/RX request, reset, power state, low-power detect, width, rate, adaptation enables, VCO/ref load values, equalizer controls, and lane numbering.
- Lane FSM state and controls, including jump address/enable, command start, override enable, current state, command-ready, ALU flags, wait counter state, read/write mask disable flags, and fast-path calibration/adaptation flags.
- Lane AON analog state, including AFE/DFE IDAC/VDAC offsets, phase adjustment, coarse PLL tuning, RTUNE values, initial power-up done, RX adaptation results, DFE taps, slicer controls, and common calibration status.
- Lane IRQ state for reset, request, rate, pstate, adaptation request, adaptation disable, associated clear bits, and interrupt masks.
- Lane PMA/PCS handshake state for MPLLA/MPLLB enable/state, TX/RX request/reset override, ACKs, RTUNE request, and supervisor input/output handshakes.
- Shared SUPX state for ID code, reference clock enable/source/divide, PHY reset, burn-in/powerdown tests, RTUNE/resistance request/ack handshakes, MPLLA/MPLLB state, bandgap enable, PLL configuration, level controls, and analog PLL output override state.

## Dependencies

This header depends only on the C preprocessor, but it is useful only when paired with:

- Companion AMDGPU ASIC register address headers that define the offsets for the same `DWC_E12MP_PHY_X4_NS_X4_1_*` registers.
- AMDGPU/NBIO register access helpers that know the access path, register width, locking, and ordering rules for these PHY registers.
- Hardware documentation or generated register database semantics for reset values, read-only/write-only status, write-one-to-clear IRQ bits, calibration timing, and side effects.

The semantic dependencies are the Synopsys DWC E12MP PCIe PHY register model and AMD NBIO 6.1 integration. This chunk does not show the C call sites that consume the masks.

## Risks And Edge Cases

- Boundary risk: line 76484 starts after RAWLANE1 `RX_TXPRE_DIR`; complete RAWLANE1 PCS RX output/adaptation direction analysis needs the previous chunk.
- Boundary risk: line 78913 stops inside `SUPX_DIG_ANA_MPLLA_OVRD_OUT`; the remaining masks for MPLLA analog override and the following MPLLB analog override register are outside this chunk.
- Generated repetition drift is high impact. RAWLANE2 and RAWLANE3 are expected to mirror each other closely, and RAWLANE1 mirrors the same later subfamilies. A single wrong shift or mask can silently corrupt PHY register programming.
- Many fields are single-bit enables or write-sensitive override selectors. Incorrect writes to reset, request, PLL, RTUNE, reference-clock, adaptation, or IRQ-clear fields can disrupt link bring-up, calibration, power transitions, or interrupt behavior.
- The `_MASK` constants use `L` suffixes and assume consumers apply the matching shift/mask pair with the correct register width. Treating these as wider unrelated fields or mixing lane prefixes can produce valid C expressions with wrong hardware behavior.
- Reserved masks are exposed for many registers. Driver code should preserve reserved bits according to the access protocol rather than blindly writing the mask values from this header.
- IRQ clear fields are named separately from IRQ status and mask fields, but the header does not state clear semantics. Consumers must know whether fields are write-one-to-clear, self-clearing, or require ordered reads/writes.
- PLL and analog calibration fields may have timing or sequencing constraints not visible here; this header cannot validate safe ordering.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of the RAWLANE1 PCS RX block, including `RX_PCS_OUT`, `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, and `RX_TXPRE_DIR` immediately before line 76484.
- Next chunk: needed to finish `SUPX_DIG_ANA_MPLLA_OVRD_OUT` masks and continue into `SUPX_DIG_ANA_MPLLB_OVRD_OUT` and later shared PHY definitions.
- Companion address header: required to map these shift/mask names to actual register offsets.
- Consumer code: not visible in this chunk, so the concrete AMDGPU paths for PHY initialization, PLL programming, RX adaptation, interrupt handling, reset, and power management remain unresolved.


### chunk_941ab6397473_0033 lines 78914-81270

# Chunk Research: chunk_941ab6397473_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 78914-81270

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header. It defines C preprocessor constants for 16-bit bitfields in the `DWC_E12MP_PHY_X4_NS_X4_1` PCIe/PHY register namespace. The range is data-only: it contains no functions, structs, enums, inline helpers, or executable statements.

The slice starts inside the `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_DIG_ANA_MPLLA_OVRD_OUT` register definition, after that register's early `__SHIFT` macros and at the first visible `MPLLA_CAL_MASK`. It then covers the rest of supervisor/common PHY fields, lane-X digital/analog fields, and ends at the `RAWCMNX_DIG_MEM_CMN2_B0_R8__DATA_MASK` definition. The next `RAWCMNX_DIG_MEM_CMN2_B0_R9` register is outside this requested range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants describe field bit positions and masks for 16-bit register values. Mask values in this chunk are consistently `0x....L`; many reserved fields cover the unused high bits.
- The requested range contains 2,133 `#define` directives: 1,061 visible `__SHIFT` definitions and 1,072 visible `_MASK` definitions. The count is intentionally unbalanced because the chunk begins in the middle of `MPLLA_OVRD_OUT` after several shift definitions from the prior chunk.
- Most names are under `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_*` for supervisor/common PHY registers, `DWC_E12MP_PHY_X4_NS_X4_1_LANEX_*` for a lane template, and `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_*` for raw common memory-window words.

Major visible register families include:

- Supervisor digital/analog PLL and RTUNE controls: MPLLA/MPLLB override outputs, RTUNE override/output/status fields, RX termination override, MPLL power-control calibration, PLL override/status, stabilization and power timing thresholds, coarse tune values, skip-calibration tune values, and spread-spectrum phase/frequency registers.
- Supervisor analog measurement and override controls: MPLLA/MPLLB misc, override, ATB, RTUNE, switch power/misc measurement, bandgap, and digital RTUNE set/stat values for RX/TX up/down paths.
- Lane-X ASIC override and direct ASIC interfaces: lane loopback, TX override inputs and outputs, RX override inputs and outputs, RX EQ override fields, direct TX/RX ASIC input/output fields, RX CDR/VCO ASIC inputs, equalizer controls, pstate fields, LBERT control, and RX/TX detect/ack/status fields.
- TX and RX power-control and calibration state: TX pstate P0/P0S/P1/P2 enable/reset/data fields, TX power-up timers, RX pstate P0/P0S/P1/P2 enable/reset/clock/CDR/deserializer fields, RX power-up timers, VCO calibration controls, VCO calibration timing, and VCO status outputs.
- RX alignment, CDR, DPLL, adaptation, and statistics: XAUI comma mask, RX LBERT count/sync, CDR phase/frequency detector and spread-spectrum controls, DPLL frequency bounds, adaptation configuration and reset controls, ATT/VGA/CTLE/DFE status fields, DFE/slicer offset fields, pattern match controls, sample/stat counters, and statistic control fields.
- Lane digital-to-analog override outputs and analog lane controls: TX analog override, TX termination code override, TX equalization override, RX control/power/VCO override, RX calibration DAC/control/select fields, AFE/CTLE/scope/slicer/IQ controls, analog status, TX/RX ATB and power override registers, CDR/AFE measurement fields, RX calibration muxes, RX termination/slicer/vreg controls.
- Raw common memory window words: `RAWCMNX_DIG_MEM_CMN2_B0_R0` through `R8`, each exposing a full-width `DATA` field at shift `0x0` with mask `0xFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated bitfield contract consumed through macro expansion by AMDGPU/NBIO code and related power-management or display resource code.

The typical consuming flow is:

1. A C file includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
2. The register offset macro selects an MMIO/SMN register address, while the matching `__SHIFT` and `_MASK` macros isolate or build a field value.
3. Register helper macros or direct bit operations use `(value & FIELD_MASK) >> FIELD__SHIFT` for reads, or `(field << FIELD__SHIFT) & FIELD_MASK` for writes.
4. The resulting register value programs PHY PLLs, lane TX/RX behavior, calibration, equalization, status collection, or debug/measurement paths.

This chunk therefore affects control flow indirectly. A wrong mask or shift can make later code program a different bitfield while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants are compile-time data used to interpret and construct hardware register values.
- Hardware state reached by consumers includes MPLLA/MPLLB enable/reset/calibration/output controls, RTUNE and RX termination calibration, lane TX/RX reset/data/rate/pstate/width controls, TX EQ and termination settings, RX AFE/CTLE/DFE/slicer settings, VCO calibration state, CDR/DPLL controls, LBERT counters, analog test bus selections, and raw memory-window data.
- Several fields are explicit status fields rather than controls, such as MPLL FSM/calibration readiness, RTUNE status, TX/RX ACK/LOS/VALID/adaptation status, VCO calibration done/correct/up flags, CDR gain status, RX analog status, and stat-counter completion bits.
- Override-enable fields are common. They are stateful hardware gates that decide whether the corresponding register bits drive the PHY or whether normal controller logic owns the signal.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `mxgpu_ai.c`, `psp_v3_1.c`, `pm/powerplay/hwmgr/vega10_inc.h`, `pm/powerplay/hwmgr/vega12_inc.h`, and `display/dc/resource/dce120/dce120_resource.c` include NBIO 6.1 offset and/or shift-mask headers in this tree.
- The matching register-address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`; this chunk only supplies field positions and masks.
- The matching reset/default-value dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains default values for many of the same `DWC_E12MP_PHY_X4_NS_X4_1` registers.
- Runtime access depends on AMDGPU register helpers and SMN/MMIO access macros outside this chunk. Those helpers provide read/write/update behavior; this header supplies only constants.
- Hardware semantics depend on the generated NBIO 6.1 register database. The file itself does not explain legal values, sequencing requirements, or units for timing fields.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can silently corrupt PHY programming while preserving C syntax and macro names.
- Shift/mask pairs must stay synchronized. The mask should cover the bit range implied by the shift and field width; reserved masks should continue to cover unused bits.
- The visible range begins mid-register. Local validators must not report the extra visible `MPLLA_*_MASK` macros as orphaned just because their earlier `__SHIFT` partners are in the previous chunk.
- Repeated MPLLA/MPLLB and TX/RX pstate blocks are intentionally similar. Copy errors can compile but swap PLL A/B behavior, TX/RX behavior, or P0/P0S/P1/P2 state programming.
- `LANEX` is a template-style lane namespace rather than a specific numbered lane in this chunk. Consumers or generators must bind it consistently to concrete lane instances elsewhere.
- Reserved and `NC*` fields are still part of the generated ABI. Consumers should not repurpose or write arbitrary values to these fields without hardware documentation.
- Override bits are high risk because setting them can bypass normal controller ownership of PLL, TX, RX, calibration, or analog signals.
- Raw common memory window `DATA` fields are full-width masks. They require the corresponding offset/header context to know which memory word is being accessed.

## Unresolved Cross-Chunk References

- Lines before 78914 contain the start of `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_DIG_ANA_MPLLA_OVRD_OUT`, including its comment and early `__SHIFT` definitions.
- Lines after 81270 continue the raw common memory block with `RAWCMNX_DIG_MEM_CMN2_B0_R9` and later PHY register masks, so this chunk does not close the larger generated section.
- The matching `nbio_6_1_offset.h` entries are outside this chunk and are required to map these field definitions to actual register addresses.
- The matching `nbio_6_1_default.h` entries are outside this chunk and are required to compare these field masks against reset/default values.
- Runtime users that sequence PLL, RTUNE, lane pstate, VCO calibration, RX adaptation, and analog measurement operations are outside this header; the chunk only exposes field-level constants.
- The generator source and hardware register database are not visible, so legal value ranges beyond mask widths, timing units, and reserved-field policies remain external.


### chunk_a597755bb024_0034 lines 81271-84013

# Chunk Research: chunk_a597755bb024_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 81271-84013

## Scope

This chunk is a generated-style register field mask section for AMD NBIO 6.1 ASIC register definitions. It contains C preprocessor macros for `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*` registers, specifically common digital memory register banks across `CMN2`, `CMN3`, `CMN4`, and the beginning of `CMN5`.

The visible register span is:

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN2_B0_R8` through `CMN2_B7_R31`, with the chunk starting on the `CMN2_B0_R8__DATA_MASK` line rather than at that register's comment or shift macro.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN3_B0_R0` through `CMN3_B7_R31`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN4_B0_R0` through `CMN4_B7_R31`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B0_R0` through `CMN5_B4_R26`, with continuation expected after the chunk.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

Each complete register entry follows the same three-line pattern:

- A comment naming the register, for example `//DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN3_B0_R0`.
- A `__DATA__SHIFT` macro with value `0x0`.
- A `__DATA_MASK` macro with value `0xFFFFL`.

The macros expose a single field named `DATA` per register. Because every visible field has shift `0` and mask `0xFFFFL`, consumers can treat these as 16-bit low-word fields when constructing or extracting values, subject to the corresponding address macros from adjacent register-header files or other sections of this generated header set.

Approximate visible counts from the line range:

- 915 unique register names are visible.
- 914 `__DATA__SHIFT` macros are visible.
- 915 `__DATA_MASK` macros are visible.
- The extra mask relative to shifts is caused by the chunk beginning at `CMN2_B0_R8__DATA_MASK`; its comment and shift are immediately before this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering by common-memory group, bank, and row:

- Common-memory group increases from `CMN2` to `CMN5`.
- Within complete groups, bank indices run `B0` through `B7`.
- Within each bank, row/register indices run `R0` through `R31`.

For `CMN2`, the chunk begins after `B0_R8__DATA__SHIFT`, so `CMN2_B0_R8` is only partially visible. For `CMN5`, the chunk ends after `B4_R26`, so the remainder of `CMN5_B4` and later banks are outside this chunk.

## State And Data Model

This chunk defines immutable compile-time constants only. It does not allocate or mutate state.

The logical data model is a regular register map:

- Prefix: `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM`.
- Common memory segment: `CMN2`, `CMN3`, `CMN4`, or `CMN5`.
- Bank: `B0` through `B7` for complete groups in this chunk.
- Register row: `R0` through `R31`.
- Field: `DATA`.
- Field placement: bits 15:0, represented by `__DATA__SHIFT == 0x0` and `__DATA_MASK == 0xFFFFL`.

The chunk does not define register addresses. These macros are field metadata that must be paired with address/register-offset definitions from other generated AMD NBIO register headers or earlier/later sections.

## Dependencies

Direct dependencies are minimal because the file fragment is pure macro data. Practical consumers depend on:

- The matching register address macros for the same `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*` names, likely in a paired offset/header file for NBIO 6.1.
- Driver register access helpers elsewhere in AMDGPU/DRM code that combine address macros with `*_SHIFT` and `*_MASK` macros.
- Naming consistency with adjacent generated chunks in this same header, since tools and driver code may derive related shift/mask symbols by concatenating register and field names.

No local include directives or external symbols are introduced in this line range.

## Risks

- Boundary incompleteness: the chunk starts on a mask macro for `CMN2_B0_R8`, so analyzing this chunk alone would make that register look missing its comment and shift. The preceding lines show those exist outside the requested range.
- Boundary continuation: the chunk ends at `CMN5_B4_R26`; `CMN5_B4_R27` and following registers continue after the requested range.
- Generated-name fragility: the long macro names encode hardware topology. Any typo in `CMN`, bank, row, `SHIFT`, or `MASK` suffixes would silently break compile-time consumers that use exact macro names.
- Uniform-field assumption: every visible `DATA` mask is `0xFFFFL`. That regularity is useful, but consumers must still use the macros rather than assuming all related registers outside this chunk are identical.
- Type-width assumptions: masks use the `L` suffix. On Linux-supported C targets this is normally fine for these 16-bit masks, but generated mask constants should still be consumed through the driver's established bitfield helpers to avoid ad hoc type handling.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN2_B0_R8__DATA__SHIFT` and its register comment are before line 81271. This chunk contains only its `__DATA_MASK`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B4_R27` through at least the rest of `CMN5_B4` continue after line 84013.
- Register address definitions for the same logical register names are not visible here and must be resolved in sibling generated headers or other chunks.
- Any semantic meaning of the raw common-memory rows (`R0` through `R31`) is not documented in this chunk; it only exposes low-level field positions.


### chunk_f5abaa2bca57_0035 lines 84014-86535

# Chunk Research: chunk_f5abaa2bca57_0035

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 84014-86535

## Scope

This chunk is a generated register-field mask/shift slice for AMD NBIO 6.1 ASIC register definitions. It contains no executable functions, types, inline helpers, or control statements. Its public surface is a large set of C preprocessor constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`, consumed by driver code that assembles or decodes MMIO register values.

The visible register families are:

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*`: tail of common PHY memory tables, line 84014 through 84986.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_*`: common digital reset and MPLL A/B bandwidth or spread-spectrum override fields, line 84989 through 85039.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWLANEX_DIG_*`: per-lane PCS, FSM, AON calibration/adaptation, IRQ, PMA, TX control, and RX control fields, line 85040 through 85837.
- `KPFIFO1_*`: KPFIFO primary TX FIFO and PCS/PMA soft reset fields, line 85840 through 85942.
- `KPNP_SNPS1_*`: KPNP hardware identity, lane request/status, PMA controls, soft resets, and reset control fields, line 85945 through 86058.
- `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_*`: start of the next PHY x4 supervisor digital block, line 86059 through 86535.

## APIs And Exports

The chunk exports only macros. Each field generally has two constants:

- `__SHIFT`: bit offset of the field inside the register.
- `_MASK`: bit mask for the field before or after shifting, depending on local register access helper convention.

Most `DWC_E12MP_PHY_*` masks are 16-bit values ending in `L`, such as `0xFFFFL`, `0x0001L`, or `0xFC00L`. The `KPFIFO1_*` and `KPNP_SNPS1_*` blocks use 32-bit masks for wider control/status registers, such as lane FIFO controls and PHY identity fields.

Notable exported fields include:

- Common PHY memory data registers: every visible `RAWCMNX_DIG_MEM_CMN5_*` and `RAWCMNX_DIG_MEM_CMN6_*` register maps the whole low 16 bits as `DATA`, with `DATA__SHIFT 0x0` and `DATA_MASK 0xFFFFL`.
- Common reset and PLL override fields: `PHY_FUNC_RST`, `MPLLA_BW_OVRD_VAL/EN`, `MPLLB_BW_OVRD_VAL/EN`, `MPLLA/MPLLB_SSC_RANGE`, `FRACN_CTRL`, `SSC_CLK_SEL`, and `SSC_*_OVRD_EN`.
- PCS TX/RX handshake and override fields: `PSTATE`, `LPD`, `WIDTH`, `RATE`, `MPLLB_SEL`, `MPLL_EN`, master MPLL state bits, reset/request override pairs, adapt enable bits, VCO load/low-frequency override fields, direction fields for TX pre/main/post settings, lane number, and PCS/PMA ack/status fields.
- FSM and calibration fields: override control fields, memory address/status monitor fields, fast-state flags for RX startup/adapt/AFE/DFE/bypass/reference-level/IQ/VCO stages, TX common-mode and RX-detect stages, supervisor fast state, and common calibration status.
- AON calibration/adaptation fields: analog and DFE offset registers, phase adjust maps, MPLL coarse tune values, RTUNE values, power-up/adaptation done state, RX adaptation values for ATT/VGA/CTLE/DFE taps, slicer controls, and lane common-calibration status.
- IRQ fields: reset-return request, RX reset/request/rate/pstate/adapt request/adapt disable IRQ bits, matching clear bits, and the aggregate IRQ mask register.
- PMA and TX/RX control fields: lane MPLL enable override paths, supervisor state override, PMA TX/RX request/reset override and acknowledge fields, lane RTUNE request, TX FSM timing/allow flags, TX clock control, RX FSM enable/rate-change behavior, LOS/data-enable timing, and continuous status enables.
- KPFIFO/KPNP fields: FIFO link ID/read pointer/depth/bypass/init/standalone/debug bits for lanes 0-3, soft reset bits, hardware version/PHY identity, lane request/ack bits for four lanes, PMA lane disables, lane/full resets, and reset-control flags.
- X4_2 supervisor fields: ID code, reference clock override, MPLLA/B override and ASIC input mappings, supervisor override out, analog override outputs, calibration control, MPLL power state/status fields, timing thresholds, coarse tune, skip-cal tune, and spread-spectrum phase/frequency fields.

## Control Flow

There is no runtime control flow in this chunk. The implied usage pattern is data-driven:

1. Driver code includes this header and a companion address-definition header for the same ASIC block.
2. Callers use `*_MASK` and `*__SHIFT` pairs to compose field values for writes or to decode field values from reads.
3. Hardware implements the actual sequencing: reset handshakes, TX/RX request/ack transitions, MPLL calibration, spread-spectrum control, RX adaptation, FIFO behavior, IRQ latching/clearing, and PMA/PCS state transitions.

The only ordering in this chunk is register-map ordering. Related registers are grouped in contiguous address blocks and often come in input/override/output/status triplets, for example PCS TX/RX override-in, PCS-in, override-out, and PCS-out groups.

## State Model

The macros describe hardware register state rather than software state:

- Common memory tables expose opaque 16-bit `DATA` fields for PHY common memory banks. This chunk starts mid-bank at `CMN5_B4_R27` and continues through `CMN6_B6_R31`.
- Reset and request fields represent control state for PHY function reset, lane TX/RX requests, soft resets, and reset-return requests.
- Handshake state appears in paired request and acknowledge/status fields, such as PCS/PMA `REQ`/`ACK`, KPNP lane `Ln*TxReq` and `Ln*TxAck`, and KPNP lane `Ln*RxReq` and `Ln*RxAck`.
- PLL state includes override enable/value pairs, power-up/lock shortcuts, calibration-ready/done bits, VCO stabilization and clock-enable timing thresholds, coarse-tune values, skip-calibration controls, and spread-spectrum phase/frequency parameters.
- RX adaptation state includes enable bits, fast FSM phase flags, AON adaptation values, slicer controls, and adaptation-done/status fields.
- Interrupt state uses separate event, clear, and mask registers for RX reset, RX request, rate, pstate, adaptation request, and adaptation disable events.

Reserved fields are explicitly named and masked throughout. Consumers should preserve reserved bits when updating partial fields unless the hardware programming model explicitly says otherwise.

## Dependencies

Visible dependencies are structural rather than include-level:

- The macro names depend on the register address/name definitions elsewhere in the NBIO 6.1 generated ASIC headers. This file gives field positions only; it does not define MMIO addresses or accessors.
- The DWC E12MP PHY blocks depend on Synopsys DesignWare PHY naming conventions. Fields describe PCS/PMA, MPLL, SSC, AON, FSM, RTUNE, and RX adaptation concepts that must match the corresponding hardware programming guide.
- Driver code must pair these constants with DRM/AMD register read-modify-write helpers or generated `RREG`/`WREG` style macros. This chunk does not define any helper for applying a mask or shift.
- The `KPFIFO1` and `KPNP_SNPS1` blocks switch to 32-bit field layouts, so consumers must not assume the 16-bit DWC field width used by most surrounding `DWC_E12MP_PHY_*` registers.

## Risks

- The chunk boundary splits logical register families. It begins at `RAWCMNX_DIG_MEM_CMN5_B4_R27`, so earlier `CMN5_B4_R0` through `R26` fields are outside this report. It ends after only the first mask for `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT`; the remaining fields for that status register are likely in the next chunk.
- Because the file is generated and repetitive, small generation errors in a bit offset or mask can be hard to spot by review. A wrong mask would silently corrupt MMIO field programming or decode the wrong status bit.
- Many registers have value/enable override pairs. Setting a value field without the matching override-enable bit may have no effect; setting override-enable bits without matching value bits can force unintended PHY behavior.
- Reserved masks cover large portions of many registers. Direct writes using these masks without preserving existing reserved bits may violate hardware programming requirements.
- The DWC PHY blocks use dense 16-bit layouts, while KPFIFO/KPNP use 32-bit layouts. Generic helper code that truncates masks or assumes `u16`-sized fields would break the KPFIFO/KPNP registers.
- IRQ clear registers are separate from IRQ status and mask registers. Treating `*_IRQ_CLR` as a normal status bit could acknowledge or clear hardware events unexpectedly.
- PLL calibration and timing threshold fields affect link bring-up and clock stability. Incorrect programming can cause hangs, link training failures, or unstable PHY operation.

## Unresolved Cross-Chunk References

- Previous chunk: the current line range starts in the middle of `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B4_*`; earlier rows `B4_R0` through `B4_R26` are outside this chunk and must be merged with this range for a complete common memory-bank view.
- Previous chunks likely define the beginning of `DWC_E12MP_PHY_X4_NS_X4_1` address blocks and may include the corresponding register address macros or earlier field groups for the same PHY instance.
- Next chunk: `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT` is cut off at line 86535 after `FSM_STATE_MASK`. The remaining status masks for `MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane flags, clocks, calibration, reset, analog enable, and reserved bit are expected immediately after the chunk boundary.
- Next chunks should continue the `X4_2_SUP_DIG` supervisor definitions and may add the rest of MPLLB timing, coarse tune, SSC, and lane-level definitions for the second PHY x4 instance.
- The companion register-address header is not visible in this chunk, so final merged research should tie these field macros to address macros and concrete consumers elsewhere in the AMD DRM driver.


### chunk_8c3c6a084f5b_0036 lines 86536-88896

# Chunk Research: chunk_8c3c6a084f5b_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 86536-88896

## Scope

This chunk is a generated-style AMDGPU NBIO 6.1 shift/mask header segment for the `DWC_E12MP_PHY_X4_NS_X4_2` DesignWare E12MP PHY X4 instance. It contains 2,147 C preprocessor `#define` constants across 214 commented register blocks. Each exposed constant is either a register-field bit shift (`__SHIFT`) or register-field bit mask (`_MASK`) for 16-bit PHY-side register fields.

There are no functions, structs, enums, runtime variables, branches, loops, or preprocessor conditionals in this range. The chunk is compile-time register-layout API used by driver code that includes this header and combines these field constants with companion register offsets and values.

The requested line range begins inside the mask half of `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT` and ends inside the mask half of `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0`.

## APIs and Exposed Constants

The API surface is a flat macro namespace. Macro names encode register path, field name, and whether the constant is a shift or mask:

- `DWC_E12MP_PHY_X4_NS_X4_2_...__FIELD__SHIFT`: bit position for `FIELD`.
- `DWC_E12MP_PHY_X4_NS_X4_2_...__FIELD_MASK`: bit mask for `FIELD`.

The main register groups visible in this chunk are:

- `SUP_DIG_MPLLB_MPLL_PWR_CTL_*`: starts with remaining status masks for MPLLB power-control state (`MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane ownership, output clock enables, reset, analog enable), then defines timing threshold, coarse-tune, skip-calibration, and spread-spectrum clocking fields. These model MPLLB bring-up, calibration, feedback clock, PCLK, VCO stabilization, and SSC frequency/phase controls.
- `SUP_ANA_MPLLA_*` and `SUP_ANA_MPLLB_*`: analog supervisor fields for MPLLA/MPLLB miscellaneous low-power regulator controls, override enables/register bits for enable/calibration/feedback/reset, and ATB measurement or force/override selection bits.
- `SUP_ANA_RTUNE_CTRL`, `SUP_ANA_SWITCH_*`, and `SUP_ANA_BG`: analog supervisor fields for resistor tuning, switch power/misc measurement muxes, and bandgap/reference settings.
- `SUP_DIG_RTUNE_*`: digital RTUNE configuration, status, set-value, and status-value fields for RX, TX down, and TX up termination tuning. These include timeout/done/status bits, override enable, lane selectors, fine/coarse tune selection, and value fields.
- `LANE0_DIG_ASIC_*`: lane 0 digital ASIC-facing override and mirror fields. These cover lane loopbacks, TX and RX override input fields, TX/RX acknowledgement/status outputs, and ASIC input mirrors for reset, invert, data enable, request, low-power detect, pstate, rate, width, MPLLB selection, detect-RX request, RX CDR/VCO load values, CDR/SSC/align/LOS/termination controls, and RX equalization controls.
- `LANE0_DIG_TX_PWRCTL_*` and `LANE0_DIG_RX_PWRCTL_*`: lane 0 TX/RX pstate encoding and power-up sequencing fields. These include pstate P0/P0S/P1/P2 fields, power-up timing thresholds, reset pulse widths, and RX power-up control bits.
- `LANE0_DIG_TX_LBERT_CTL`, `LANE0_DIG_RX_LBERT_CTL`, and `LANE0_DIG_RX_LBERT_ERR`: lane 0 loopback/BERT controls and error-counter fields.
- `LANE0_DIG_RX_VCOCAL_*`: RX VCO calibration controls, calibration timing, and status fields such as calibration enable, mode, load/ref values, calibration thresholds, done/timeout status, and state indicators.
- `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, and `LANE0_DIG_RX_RX_ALIGN_XAUI_COMM_MASK`: lane 0 CDR/DPLL and RX alignment controls/status. Fields include CDR enable, gain/track settings, SSC-related controls, accumulator/frequency fields, DPLL frequency bounds, and XAUI comma-mask bits.
- `LANE0_DIG_RX_ADPTCTL_*`: lane 0 RX adaptation configuration and status fields. These include adaptation enables, manual/override controls, update timers, lock/power-status indications, ATT/VGA/CTLE/DFE tap status fields, slicer controls, VDAC offsets, and DFE bypass/error-slicer settings.
- `LANE0_DIG_RX_STAT_*`: lane 0 RX statistics/match controls. Fields define data masks, match controls, statistic controls, sample counts, statistic counters, match controls 2-5, and calibration compare clock controls.
- `LANE0_DIG_ANA_*`: lane 0 digital-to-analog override output fields for TX/RX controls, term codes, equalization, RX power/VCO, RX calibration, DAC controls/selectors, AFE/CTLE/scope/slicer settings, IQ phase/sense, analog signal-change enables, phase-adjust clock, and analog status.
- `LANE0_ANA_TX_*` and `LANE0_ANA_RX_*`: lane 0 analog TX/RX fields for TX override measurements, TX power override, alternate bus, ATB controls, VBOOST, termination-code fields, IBOOST, TX override clock/misc, RX ATB/IQ skew, DCC override, RX power controls, register reference, CDR AFE, RX misc override, calibration muxes, termination, slicer control, and VREG ATB.
- `LANE1_DIG_ASIC_*`: the beginning of lane 1 digital ASIC-facing definitions. This chunk covers lane loopback override, TX override input/output, RX override input/output and equalization override, ASIC lane input, TX ASIC input/output, and starts RX ASIC input 0.

Representative field patterns are repeated across lane 0 and the start of lane 1: single-bit control/status masks (`0x0001L`, `0x0002L`, etc.), small multi-bit pstate/rate/width fields, 8-bit or wider calibration/load/count fields, and high-bit reserved masks such as `RESERVED_15_*`.

## Control Flow

There is no executable control flow in this chunk. The declaration order is generated hardware-register order:

1. Finish the previous MPLLB supervisor status register.
2. Define MPLLB supervisor timing, calibration, SSC, analog, and RTUNE field layouts.
3. Define a complete lane 0 field-layout sequence, moving from ASIC overrides through power, calibration, CDR/DPLL, adaptation/statistics, digital analog-output controls, and lane analog controls.
4. Begin the corresponding lane 1 ASIC-facing field-layout sequence.

Runtime control flow lives in consumers of this header. Such code typically reads or writes hardware registers by using companion offset macros, then extracts fields with `MASK` and `SHIFT` constants or constructs register values by shifting a field value and masking it.

## State and Data Model

The software state represented here is compile-time metadata only: a mapping from named hardware fields to bit positions and masks. Mutable state is the underlying NBIO/DWC PHY hardware register state.

The modeled hardware state includes:

- MPLLB power, clock, calibration, and spread-spectrum state.
- Supervisor analog measurement, override, bandgap, and RTUNE state.
- Per-lane TX/RX request, acknowledgement, reset, power-state, width/rate, and loopback state.
- Per-lane TX/RX power sequencing and pstate timing.
- RX VCO calibration, CDR tracking, DPLL frequency, adaptation, equalization, slicer, VDAC, and statistics state.
- Digital-to-analog override outputs and analog TX/RX measurement/control state.

The constants use a 16-bit field layout convention in this slice: masks are suffixed with `L` and mostly fit within `0x0000L`-`0xFFFFL`; reserved fields explicitly preserve unused bit ranges. Consumers must treat the reserved masks as layout information, not as fields to program arbitrarily.

## Dependencies

This chunk depends on companion generated AMDGPU NBIO headers for a complete register programming contract:

- Offset/address macros from the matching NBIO 6.1 register-offset header identify which MMIO/SMN register each field layout applies to.
- Default-value macros from `nbio_6_1_default.h` provide reset/default register values for the same register names; for example the MPLLB timing register in this chunk has a matching `_DEFAULT` macro in that file.
- Runtime users include AMDGPU NBIO and power-management code that include `nbio_6_1_sh_mask.h`, such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and Vega include aggregators under `pm/powerplay/hwmgr/`.

The generated naming must remain synchronized across headers. A `MASK`/`SHIFT` constant from this file is only meaningful with the matching register offset and hardware generation. The lane-specific groups also depend on consumers choosing the correct concrete lane prefix (`LANE0`, `LANE1`, etc.) instead of mixing fields across lanes.

## Risks

Because these are untyped preprocessor macros, the compiler cannot verify that a field mask is used with the correct register address, lane, PHY instance, or register generation. A valid-looking macro from this chunk can silently produce a bad register access if paired with a mismatched offset or default.

High-risk fields are those that affect link bring-up and analog behavior rather than passive status reporting: MPLLB power/calibration/timing fields, SSC settings, RTUNE controls, TX/RX pstate and power-up timing, reset/disable bits, CDR/DPLL tuning, VCO calibration controls, RX adaptation/equalization settings, slicer/VDAC offsets, termination controls, and analog override/measurement muxes. Incorrect programming can affect PCIe/PCS link training, clock stability, lane power transitions, signal integrity, calibration completion, or diagnostics.

Reserved masks are explicitly present throughout the chunk. Write paths that build full register values must preserve reserved bits according to the hardware programming model; blindly writing generated values over full 16-bit registers can be risky if reserved bits are not documented as write-safe.

The lane 0 and lane 1 ASIC-facing definitions are highly repetitive. Copy/paste or generation drift could produce hard-to-review errors where a `LANE0` field is used for `LANE1`, or where matching `__SHIFT` and `_MASK` constants no longer agree.

## Unresolved Cross-Chunk References

The first complete register context is outside this range. Lines 86536-86547 contain only the trailing masks for `DWC_E12MP_PHY_X4_NS_X4_2_SUP_DIG_MPLLB_MPLL_PWR_CTL_STAT`; the corresponding comment, shifts, and first mask (`FSM_STATE_MASK`) appear immediately before the requested chunk.

The line range ends before `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0` is complete. Lines 88880-88896 include the end of its shifts and most masks through `CDR_TRACK_EN_MASK`; the remaining `RESERVED_15_15_MASK` and the following lane 1 RX ASIC input/equalization/register groups continue after the chunk.

The source does not show register addresses, default values, or runtime register-access helpers in this slice. The merged per-file research should cross-reference the adjacent offset/default headers and runtime NBIO/PM include users to determine exactly where these field layouts are consumed.


### chunk_56c455d0c379_0037 lines 88897-91265

# Chunk Research: chunk_56c455d0c379_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 88897-91265

## Scope

This chunk is a generated-style AMD NBIO 6.1 shift/mask header slice. It defines C preprocessor constants for bit positions and bit masks for `DWC_E12MP_PHY_X4_NS_X4_2` PCIe/PHY lane registers.

The range is not a standalone header section. It starts at the final mask macro for `LANE1_DIG_ASIC_RX_ASIC_IN_0`, then covers a large contiguous portion of lane 1, switches to lane 2 at line 90417, and ends after the first three shift macros for `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`.

Major visible register groups include:

- Lane 1 ASIC RX input/output, RX EQ, CDR/VCO, TX and RX power-control states/timing, LBERT, RX VCO calibration, RX CDR/DPLL, adaptation control/status, RX statistic counters, digital analog override/status, and analog TX/RX control/measurement fields.
- Lane 2 ASIC lane/TX/RX override and ASIC input/output fields, TX/RX power-control states/timing, LBERT, RX VCO calibration, RX CDR/DPLL, and the beginning of RX adaptation configuration.

The requested range contains 2,369 lines: 219 register-comment lines, 1,076 `__SHIFT` macros, and 1,074 visible `_MASK` macros. The count imbalance is caused by chunk boundaries that split register definitions.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, typedefs, inline helpers, or executable statements in this range.

Each complete register block follows the generated convention:

- A comment line naming the register, such as `//DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_RX_CDR_CDR_CTL_0`.
- One `__FIELD__SHIFT` macro per bitfield.
- One matching `__FIELD_MASK` macro per bitfield.

The macros encode 16-bit register fields. Many masks are single-bit enables or status flags, while others describe packed multi-bit values such as power state, rate, width, equalizer gain, CTLE/DFE values, CDR counters, VCO load values, statistic counters, analog override codes, and adaptation thresholds.

Important visible API families are:

- `DIG_ASIC_*`: lane loopback, TX/RX override, ASIC-facing input/output, request/ack/valid/loss-of-signal, width/rate/pstate, RX EQ, and RX CDR/VCO controls.
- `DIG_TX_PWRCTL_*` and `DIG_RX_PWRCTL_*`: per-P-state power sequencing enables and timing fields for P0, P0S, P1, and P2.
- `DIG_RX_VCOCAL_*`, `DIG_RX_CDR_*`, and `DIG_RX_DPLL_*`: VCO calibration control/status, CDR gain/SSC controls, DPLL frequency values, and frequency bounds.
- `DIG_RX_ADPTCTL_*`: RX adaptation setup, CTLE/VGA/ATT/DFE controls, tap status fields, slicer offsets, reset controls, and adaptation status.
- `DIG_RX_STAT_*`: match controls, statistic controls, sample/counter fields, and calibration comparison clock control.
- `DIG_ANA_*` and `ANA_*`: digital-to-analog override outputs and analog TX/RX control/status/measurement fields.

## Control Flow

There is no runtime control flow. The only ordering is generated register-map ordering:

1. Complete the lane 1 `DIG_ASIC_RX_ASIC_IN_0` field list with the final reserved mask.
2. Continue through lane 1 digital ASIC, power, RX calibration, RX adaptation, statistics, digital analog override/status, and analog TX/RX registers.
3. Start lane 2 at `DIG_ASIC_LANE_OVRD_IN`.
4. Proceed through lane 2 digital ASIC, TX/RX power, RX calibration, CDR/DPLL, and RX adaptation configuration through part of `ADPT_CFG_8`.

Consumers use these constants indirectly through register-access macros or helpers. Typical code combines an address macro from `nbio_6_1_offset.h` or an SMN macro from `nbio_6_1_smn.h` with this file's `*_SHIFT` and `*_MASK` constants to pack, update, or extract hardware bitfields.

## State And Data Model

This chunk defines immutable compile-time metadata only. It performs no memory access and has no local state.

The represented state is hardware state in NBIO PHY lane registers:

- Link/lane control state: reset, invert, data enable, low-power detect, request/ack, pstate, rate, width, loopback, and enable bits.
- TX state: P-state analog reference/clock/reset/serial/data enables, RX detect permission, TX power-up timing, LBERT mode/trigger, termination/equalization/boost override values, and analog bus/test controls.
- RX state: P-state analog/digital clocking, AFE/DFE adaptation enables, VCO calibration, loss-of-signal, CDR/DPLL parameters, equalizer settings, CTLE/VGA/ATT/DFE adaptation thresholds and statuses, slicer controls, and statistic counters.
- Analog/test state: override-select bits, ATB measurement selectors, calibration muxes, DAC controls, regulator/reference selections, and status fields.

Because these are only shift and mask definitions, they must stay aligned with matching register address/default definitions. A correct mask with a wrong address macro, or a correct address with a wrong field macro, would still compile but program the wrong hardware bits.

## Dependencies

Directly visible dependencies are naming and generated-header conventions rather than C symbol dependencies.

Practical consumers include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, which includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, which includes the same NBIO 6.1 offset and shift/mask headers.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h` and `vega12_inc.h`, which include the NBIO 6.1 generated offset and shift/mask headers for powerplay code.
- Sibling generated headers: `nbio_6_1_offset.h` for register offsets, `nbio_6_1_smn.h` for SMN names/addresses, and `nbio_6_1_default.h` for reset/default values matching many of these register names.

The macros depend on exact token spelling. AMDGPU helper macros and register-table code often derive `SHIFT` and `MASK` symbol names from a register/field token pair, so the long `DWC_E12MP_PHY_X4_NS_X4_2_LANE*...` prefixes and suffix conventions are part of the API.

## Risks And Invariants

- Boundary incompleteness: line 88897 is only `LANE1_DIG_ASIC_RX_ASIC_IN_0__RESERVED_15_15_MASK`; that register's comment, shifts, and earlier masks are before the requested range.
- Boundary continuation: line 91265 ends inside `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`; later shifts and all masks for that register are after the requested range.
- Generated map fidelity is the main invariant. Bit positions and masks must match the ASIC register database exactly; a one-bit error could alter link training, power sequencing, calibration, or analog override behavior.
- Shift/mask pairs must remain coherent. For complete fields, the mask width and shift imply the valid packed value range; consumers may rely on this for `REG_SET_FIELD`-style operations.
- Reserved fields are explicitly named and masked. Code should avoid writing arbitrary values through reserved masks unless the hardware programming sequence requires preserving or setting documented reset values.
- Lane numbering is semantically significant. Lane 1 and lane 2 blocks have similar field layouts, so copy/paste or generation errors can compile while targeting the wrong lane.
- Some field names use lowercase analog-register names, such as `rx_slicer_ctrl_o_reg`, while most are uppercase. Consumers that construct macro names must preserve exact case.
- The `L` suffix on masks is part of the generated style. The values are 16-bit here, but callers should continue using established AMDGPU bitfield helpers rather than ad hoc signed arithmetic.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_2_LANE1_DIG_ASIC_RX_ASIC_IN_0` is before line 88897. This chunk only sees its final reserved mask.
- The rest of `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` is after line 91265, including `DFE4_MU`, `DFE5_MU`, reserved shift, and all masks.
- The remainder of lane 2 adaptation/status/statistic/analog definitions continues after this chunk.
- Earlier lane 1 definitions before `RX_ASIC_IN_0` are outside this chunk, as are any lane 0 or common PHY definitions needed for a full per-PHY comparison.
- Register offsets, SMN addresses, and default values for these field macros are not present in this chunk; they must be resolved through `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, `nbio_6_1_default.h`, or adjacent generated chunks.
- Runtime programming sequences that interpret these fields are outside this header slice, primarily in AMDGPU NBIO, virtualization, and power-management code.


### chunk_8194778fd1fb_0038 lines 91266-93641

# Chunk Research: chunk_8194778fd1fb_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 91266-93641

## Scope

This chunk is a generated register bitfield header fragment for AMD NBIO 6.1. It contains only preprocessor constants: `#define` entries for field shifts and masks. There are no functions, types, inline helpers, storage declarations, branches, loops, or direct hardware accesses in this range.

The active address block was opened earlier at line 86059 as `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns2_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`; the next address block is not visible until line 108127. This chunk therefore belongs to the DWC E12MP PHY x4 NS register-map area.

## APIs and Exports

The exported API surface is a large set of macro names following the local convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.

The chunk contains 2,140 `#define` lines, mostly paired as 1,071 shift constants and 1,072 mask constants. One extra mask is caused by the chunk beginning and ending in the middle of register definitions. Consumers are expected to combine these with register offsets defined elsewhere, usually through AMDGPU register access macros or generated register descriptor tables.

Main register families covered here:

- Tail of lane 2 RX adaptation control: `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_*`.
- Lane 2 RX statistics and match/count controls: `LANE2_DIG_RX_STAT_*`.
- Lane 2 digital-to-analog override/status fields: `LANE2_DIG_ANA_*`.
- Lane 2 analog TX/RX controls: `LANE2_ANA_TX_*` and `LANE2_ANA_RX_*`.
- Start and broad middle of lane 3 ASIC override/ASIC signal fields: `LANE3_DIG_ASIC_*`.
- Lane 3 TX/RX power-state, power-up, loopback BERT, VCO calibration, CDR, DPLL, adaptation, statistics, and digital analog-control fields: `LANE3_DIG_TX_*`, `LANE3_DIG_RX_*`, `LANE3_DIG_ANA_*`.
- Start of lane 3 analog TX override controls: `LANE3_ANA_TX_OVRD_MEAS`, `LANE3_ANA_TX_PWR_OVRD`, and partial `LANE3_ANA_TX_ALT_BUS`.

## Control Flow

There is no executable control flow. The effective usage flow is compile-time substitution:

1. Driver code includes this header, directly or through ASIC register wrapper headers.
2. Register access code selects a register offset from another generated header.
3. These `_SHIFT` and `_MASK` macros are used to isolate, encode, or decode individual fields in MMIO register values.

Because this is generated constant data, correctness depends on the names and numeric values matching the hardware register specification and the companion offset header.

## State and Hardware Semantics

No C state is stored in this chunk. The constants describe stateful hardware fields in the PCIe/PHY block:

- RX adaptation settings and status include CTLE, VGA, attenuation, DFE tap, slicer level, bypass, reset, and done/status bits.
- RX statistics registers expose pattern matching, sample/count windows, comparator clock controls, and several statistic counters.
- TX analog override fields cover clock shifting, power gating, loopback, termination, equalization, boost, alternate bus, and test/measurement bits.
- RX analog override fields cover power controls, VCO/CDR calibration, DAC control, AFE settings, scope, slicer, IQ phase/sense, ATB measurement, termination, and calibration muxes.
- Lane 3 repeats many lane 2 patterns with a different lane namespace, so driver code may be table-driven across lane instances.

Many fields are named `RESERVED_*`. They are still given masks and shifts, but normal driver code should preserve or ignore reserved bits according to the hardware programming guide rather than writing arbitrary values into them.

## Dependencies

Visible dependencies are structural rather than include-level:

- Depends on the file-level include guard and license/header material outside this chunk.
- Depends on companion register-offset definitions for `nbio_6_1`, likely in adjacent generated `*_d.h` or register-offset headers, because this chunk supplies field metadata but not register addresses.
- Depends on AMDGPU/NBIO code using consistent generated naming conventions for register read/modify/write operations.
- Depends on the generator or source register database preserving field widths and lane numbering consistently across lane 2 and lane 3.

No local includes, enums, structs, or helper macros are declared in this chunk.

## Risks

- Boundary fragmentation: the chunk starts inside `LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8` and ends inside `LANE3_ANA_TX_ALT_BUS`, so a merged report must recover the missing companion shift/mask lines from adjacent chunks.
- Reserved-bit masks are exported like normal fields. Misuse by hand-written code could alter undocumented hardware behavior.
- The lane 2/lane 3 macro families are highly repetitive; copy-generation or database errors can be hard to spot by review and may affect only one lane instance.
- Field-width assumptions are encoded only by mask literals. Any consumer that shifts without masking, or masks without the matching shift, can write invalid values.
- These constants have no compile-time self-validation against hardware offsets or field widths unless external generator checks exist.

## Unresolved Cross-Chunk References

- Lines before 91266 contain the comment and earlier shift fields for `DWC_E12MP_PHY_X4_NS_X4_2_LANE2_DIG_RX_ADPTCTL_ADPT_CFG_8`, including at least `DFE1_MU`, `DFE2_MU`, and `DFE3_MU`.
- Lines after 93641 contain the remaining mask definitions for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`, including fields after `osc_vph`.
- The source register offsets, include guard close, and any later address blocks are outside this chunk.
- Whole-file consumers and any actual read/write behavior must be found in driver source files or companion generated offset headers, not in this mask-only fragment.


### chunk_956e8942f2b6_0039 lines 93642-96341

# Chunk Research: chunk_956e8942f2b6_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 93642-96341

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header. It contains only C preprocessor `#define` constants and register comment anchors for the `DWC_E12MP_PHY_X4_NS_X4_2` PHY register family. There are no functions, structs, enums, inline helpers, executable statements, or local include directives in this range.

The range starts inside the tail of `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`: only the final mask macros for `osc_vptx`, `osc_vp_lvt`, `osc_vp`, `jtag_data_reg`, and `RESERVED_15_8` are visible. It then covers a contiguous set of lane 3 analog TX/RX field macros and a large repeated block of raw common digital memory data-register macros. The range ends on the comment anchor for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMN_DIG_MEM_CMN5_B0_R26`; that register's actual `DATA` shift and mask definitions are outside this chunk.

## APIs And Data Defined

- The exported API surface is generated macro data. Field macros follow the pattern `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>_MASK`.
- This chunk contains 1,883 visible `#define` lines: 939 shift macros and 944 mask macros. The imbalance is from the range starting with mask-only `LANE3_ANA_TX_ALT_BUS` fields and ending with a comment-only next register.
- Lane 3 analog TX macros cover `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_VBOOST`, `ANA_TX_TERM_CODE_DN`, `ANA_TX_TERM_CODE_UP`, `ANA_TX_IBOOST_CODE`, `ANA_TX_OVRD_CLK`, and `ANA_TX_MISC`. Field names describe analog test bus selection, VBOOST enable/override, TX termination code override/register values, IBOOST code, loopback/MPLL/word clock overrides, oscillator controls, and RX-detect reference override.
- Lane 3 analog RX macros cover `ANA_RX_ATB_IQSKEW`, `ANA_RX_DCC_OVRD`, `ANA_RX_PWR_CTRL1`, `ANA_RX_ATB_REGREF`, `ANA_RX_CDR_AFE`, `ANA_RX_PWR_CTRL2`, `ANA_RX_MISC_OVRD`, `ANA_RX_CAL_MUXA`, `ANA_RX_ATB_MEAS1`, `ANA_RX_ATB_MEAS2`, `ANA_RX_CAL_MUXB`, `ANA_RX_TERM`, `ANA_RX_SLC_CTRL`, and `ANA_RX_ATB_VREG`. Field names describe IQ phase adjustment, DCC/data-rate controls, RX power enables, ATB/regref measurement muxes, CDR/AFE phase detector controls, DFE/deserializer/loopback enable overrides, LOS/LFPS/short detection overrides, calibration muxes, RX termination, slicer controls, and VREG measurement/override points.
- Analog registers in this chunk are mostly 16-bit layouts. Many use low byte fields plus a `RESERVED_15_8` mask of `0xFF00L`; several multi-bit fields use packed masks such as `0x00FEL`, `0x00F0L`, `0x001FL`, `0x000CL`, `0x00E0L`, `0x007CL`, and `0x007EL`.
- Raw common digital memory macros begin at `RAWCMN_DIG_MEM_CMN2_B0_R0`. Each visible raw-memory register has exactly two macros: `__DATA__SHIFT` set to `0x0` and `__DATA_MASK` set to `0xFFFFL`.
- The raw-memory coverage is regular: complete `CMN2`, `CMN3`, and `CMN4` banks `B0` through `B7`, registers `R0` through `R31`, followed by `CMN5_B0_R0` through `CMN5_B0_R25`. The final `CMN5_B0_R26` anchor has no visible field macros in this chunk.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence runtime behavior only through code that includes this header and performs register reads, writes, or read-modify-write operations.

The typical consuming flow is:

1. A source file includes NBIO 6.1 offset/default/shift-mask headers.
2. Code selects a register address from the matching offset header, commonly through `smn...`, `mm...`, `SOC15_REG_OFFSET(...)`, `RREG32*`, or `WREG32*` access paths.
3. AMDGPU field helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or related register access helpers paste register and field tokens into the `__SHIFT` and `_MASK` names defined here.
4. The resulting bit operations isolate, test, or update PCIe PHY lane 3 analog control/status fields or raw common memory data words.

Because this is generated macro data, compile-time success only proves that the token names exist. It does not validate that a shift/mask pair is correct for the hardware register being accessed.

## State And Data Effects

- The chunk has no mutable state and performs no I/O by itself.
- Its constants describe packed hardware state for NBIO 6.1's DesignWare `E12MP` x4 PHY instance `X4_2`, especially lane 3 analog TX/RX control and diagnostic registers plus common raw digital memory windows.
- Consumer-visible state affected through these macros includes analog test bus routing, TX VBOOST and termination values, TX/RX loopback clocks, MPLL and word-clock enables, RX data-rate/DCC settings, AFE/LOS/clock/DFE/deserializer enable overrides, calibration mux selection, RX termination enables, slicer controls, and ATB/VREG measurement points.
- The raw common memory `DATA` fields expose full 16-bit payload words. They likely represent indexed or table-like PHY common digital memory/register RAM; this chunk does not reveal the higher-level meaning of each bank/register location.
- Reserved and `NC*` fields are part of the published bit layout. Consumers should preserve them during read-modify-write unless hardware documentation or generated defaults explicitly allow writes.

## Dependencies

- Register address definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`; reset/default values are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`.
- Visible include users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- Consumers depend on exact macro spelling. The `DWC_E12MP_PHY_X4_NS_X4_2` prefix, the `LANE3` lane selector, bank/register suffixes such as `CMN4_B7_R31`, and field suffixes such as `__DATA__SHIFT` are all part of the compile-time API.
- The file-level include guard and any surrounding generated-header metadata are outside this line range.
- Hardware access semantics, including read-only/read-write status, write-one-to-clear behavior, required delays, and ordering rules, are not encoded in these shift/mask macros.

## Risks And Invariants

- Bit exactness is the core invariant. A wrong shift or mask can update the wrong analog PHY control bit while still compiling cleanly.
- Shift/mask pairs must remain aligned. Automated validation needs to account for chunk boundaries because this range begins with mask-only macros for `LANE3_ANA_TX_ALT_BUS` and ends before the shift/mask pair for `RAWCMN_DIG_MEM_CMN5_B0_R26`.
- Lane identity is significant. These macros are for `LANE3`; accidental substitution with neighboring lane 0/1/2 macro families would target the wrong PHY lane.
- Repeated raw-memory blocks are easy to corrupt mechanically. The `DATA` shift and mask values intentionally repeat, but the `CMN*`, `B*`, and `R*` names must advance exactly.
- Analog override fields are potentially sensitive. Fields named `ovrd_*`, `*_en_reg`, `loopback`, `term_code`, `vboost`, `dcc`, `dfe`, `deserial`, `los`, and calibration mux fields can affect link stability, diagnostics, or PHY bring-up if consumed incorrectly.
- Reserved and `NC*` masks indicate bit positions that should not be casually repurposed. Write paths should preserve unknown bits unless the hardware contract says otherwise.
- The raw common memory `DATA` fields use full-width `0xFFFFL` masks. Any consumer-side address selection mistake would not be constrained by narrower field masks.

## Unresolved Cross-Chunk References

- Lines before 93642 contain the comment anchor and shift macros for `DWC_E12MP_PHY_X4_NS_X4_2_LANE3_ANA_TX_ALT_BUS`, plus its earlier masks for `drv_source_reg`, `ovrd_alt_bus`, and `osc_vph`.
- Lines after 96341 contain the `RAWCMN_DIG_MEM_CMN5_B0_R26__DATA__SHIFT` and `__DATA_MASK` definitions, plus the rest of the `CMN5` raw common memory block and later register families.
- Absolute register addresses must be resolved through `nbio_6_1_offset.h`; reset values and intended default programming must be resolved through `nbio_6_1_default.h`.
- The C code that decides when to program these fields is outside this chunk, especially NBIO initialization, PCIe/PHY setup, virtualization paths in `mxgpu_ai`, and power-management include users.
- The semantic meaning of each raw common memory bank/register index is not visible here and likely requires generated register database context or hardware documentation.


### chunk_4faff8a8d478_0040 lines 96342-98926

# Chunk Research: chunk_4faff8a8d478_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 96342-98926

## Scope and Role

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment for Synopsys/DWC `E12MP_PHY_X4_NS_X4_2` PHY registers. It contains only C preprocessor constants: `__SHIFT` bit positions and matching `_MASK` values for 16-bit hardware register fields.

The visible range starts inside the `RAWCMN_DIG_MEM_CMN5_B0_R26` definition, covers the tail of common memory-bank `CMN5`, most of common memory-bank `CMN6`, common PHY reset and MPLL override controls, all visible lane 0 digital PCS/FSM/AON/IRQ/PMA/TX/RX control groups, and the beginning of the equivalent lane 1 PCS/FSM/AON groups. It ends mid-register at `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST`, before that register's masks and before the remaining lane 1 AON/PMA/control groups.

This file does not implement executable logic. Its role is to provide stable symbolic masks and shifts used by AMDGPU NBIO/PCIe/PHY code when composing or decoding register values for this PHY block.

## Visible API Surface

- The chunk exposes 1,960 macro definitions under the naming convention `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<REGISTER>__<FIELD>_MASK`.
- `RAWCMN_DIG_MEM_CMN5_B0_R26` through `RAWCMN_DIG_MEM_CMN5_B7_R31` define common-memory data slots. Each visible register has a single full-register 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`; the chunk begins after the comment for `B0_R26`, so the comment anchor for the first visible register is in the previous lines.
- `RAWCMN_DIG_MEM_CMN6_B0_R0` through `RAWCMN_DIG_MEM_CMN6_B6_R31` define the same single-field `DATA` view for common-memory bank `CMN6`. The `CMN6_B7_*` continuation is not visible in this chunk.
- `RAWCMN_DIG_CMN_CTL` exposes `PHY_FUNC_RST`, a common PHY functional-reset bit.
- `RAWCMN_DIG_MPLLA_*` and `RAWCMN_DIG_MPLLB_*` expose PLL override inputs:
  - bandwidth override value and enable fields,
  - spread-spectrum range, fractional-N control, SSC clock select, and SSC control override enable,
  - SSC enable override value and override enable.
- `RAWLANE0_DIG_PCS_XF_TX_*` exposes lane 0 TX PCS and override controls: power state, low-power detect, data width, rate, MPLL selection/enables, master MPLL states, reset/request override values, detect-RX request, voltage/current boost override fields, ACK/result/status outputs, and TX request/state inputs.
- `RAWLANE0_DIG_PCS_XF_RX_*` exposes lane 0 RX PCS and override controls: rate, width, power state, low-power detect, reset/request override values, VCO/reference load overrides, LOS threshold override, adaptation request/continuous controls, CDR low-frequency state, AFE/DFE adaptation enables, RX equalizer settings, ACK/status outputs, adaptation ACK/FOM, TX pre/main/post direction feedback, and lane number.
- `RAWLANE0_DIG_FSM_*` defines lane 0 firmware/state-machine controls and monitors: FSM jump address and enable, command start, override enable, memory address monitor, status bits (`STATE`, `CMD_RDY`, ALU and wait flags, read/write-mask disabled flags), fast calibration/adaptation bypass bits, fast TX/RX power-up and VCO steps, and common-calibration status.
- `RAWLANE0_DIG_AON_*` defines lane 0 always-on analog/DFE observable or trim fields: AFE IDAC offsets, DFE summer/phase/data/bypass/error VDAC offsets for even/odd paths, RX phase-adjust linear/map controls, MPLL coarse tuning, RX/TX resistor tuning values, initial power-up done, RX adaptation ATT/VGA/CTLE/DFE tap values, adaptation-done flags, fast flag status, slicer controls, lane common-calibration status, and eight `ADPT_CTL_*` full 16-bit control registers.
- `RAWLANE0_DIG_IRQ_CTL_*` defines lane 0 interrupt request/status/clear/mask groups for reset-return request, RX reset/request/rate/pstate/adaptation request/adaptation disable events, corresponding clear bits, and an IRQ mask register with per-event mask fields.
- `RAWLANE0_DIG_PMA_XF_*` exposes lane 0 PMA transfer/override controls for lane power state, lane reset/request, supervisor power state and rates, TX/RX request and analog fields, return/status ACKs, PMA-side RX/TX state, and lane retune control.
- `RAWLANE0_DIG_TX_CTL_*` and `RAWLANE0_DIG_RX_CTL_*` expose lane 0 TX/RX finite-state-machine and clock controls, including override enables, TX/RX enable masks, clock ready flags, LOS mask control, RX data-enable override, and off-cancellation/adaptation continuous status bits.
- `RAWLANE1_DIG_PCS_XF_TX_*`, `RAWLANE1_DIG_PCS_XF_RX_*`, and `RAWLANE1_DIG_FSM_*` repeat the same PCS and FSM surface for lane 1 as lane 0, through `RAWLANE1_DIG_FSM_CMNCAL_STATUS`.
- The lane 1 AON section begins with AFE/DFE offset registers: `AFE_ATT_IDAC_OFST`, `AFE_CTLE_IDAC_OFST`, `AFE_VGA1_IDAC_OFST`, `DFE_SUMMER_EVEN_IDAC_OFST`, `DFE_SUMMER_ODD_IDAC_OFST`, and the first two shift definitions of `DFE_PHASE_EVEN_VDAC_OFST`.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register access expressions.

The implied hardware-control sequence is visible through register naming:

1. Common PHY code can manipulate `PHY_FUNC_RST` and MPLLA/MPLLB override controls.
2. Lane bring-up or debug code can program PCS/PMA TX and RX override inputs, then observe ACK, detect-RX, request, rate, state, and adaptation status outputs.
3. Calibration or diagnostic code can use the FSM override/jump/command registers and read back FSM status and memory address monitors.
4. Always-on lane code can read or override analog adaptation values, IDAC/VDAC offsets, DFE tap values, slicer state, retune values, and adaptation-complete/fast-path flags.
5. Interrupt handling can read lane IRQ event bits, write corresponding clear bits, and apply per-event masks.

The macros themselves do not enforce sequencing, locking, polling, or write-one-to-clear behavior; those rules must be supplied by the consuming driver code and the hardware programming guide.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions inside 16-bit PHY register words, even though they are expressed as C integer constants with an `L` suffix.
- Most common-memory registers are opaque 16-bit `DATA` words. Their semantic layout is not decoded in this chunk; the address/register name carries the bank/row identity.
- Common control state includes a functional reset bit and PLL override state for MPLLA and MPLLB. Override registers consistently pair value fields with enable bits.
- Lane state is split across PCS transfer registers, FSM registers, AON analog/adaptation registers, IRQ registers, PMA transfer registers, and TX/RX control registers.
- Lane 0 is complete within this chunk from its PCS TX start through RX adaptation-continuous status. Lane 1 starts the same pattern but is only visible through the early AON offset registers.
- The field layout is mostly 16-bit and contiguous. Examples include full-width `DATA`, `MEM_ADDR`, and `ADPT_CTL_*` fields; low-bit status or enable fields; and reserved high-bit masks such as `RESERVED_15_1`, `RESERVED_15_8`, or `RESERVED_15_13`.
- Reserved fields are explicitly exposed as masks and shifts. Consumers should preserve reserved bits unless hardware documentation states that writing them is safe.

## Dependencies and Integration Points

- This header depends on companion NBIO 6.1 register offset/address headers for actual register addresses. This chunk supplies bit shifts and masks only.
- Driver call sites likely combine these constants with AMDGPU register helpers for field packing, field extraction, read-modify-write updates, and indirect PHY register access.
- The common-memory `CMN5` and `CMN6` entries likely integrate with generated or table-driven PHY firmware/microcode access paths. Their meaning cannot be inferred from the single `DATA` field in this chunk.
- PLL override fields integrate with link-rate programming, spread-spectrum clocking, and PHY bring-up or debug paths.
- PCS/PMA TX/RX fields integrate with lane power-state changes, rate/width negotiation, reset/request handshakes, detect-RX, CDR/VCO/reference-load programming, and equalization/adaptation.
- FSM override and monitor fields integrate with calibration/diagnostic routines that need to inspect or force the PHY internal state machine.
- AON fields integrate with analog front-end calibration and RX equalization/adaptation code, including CTLE, VGA, DFE taps, slicers, phase/data offsets, resistor tuning, and fast-calibration flags.
- IRQ status/clear/mask fields integrate with lane-level interrupt handlers. The status and clear registers are separate named groups in this chunk, so consumers must not confuse event observation with event acknowledgement.

## Risks and Invariants

- Because this file encodes hardware bit positions, a one-bit mask or shift error can silently program the wrong PHY field. The risk is amplified by repeated lane groups and near-identical MPLLA/MPLLB and lane0/lane1 definitions.
- The line range begins in the middle of `RAWCMN_DIG_MEM_CMN5_B0_R26`: its register comment appears just before the requested range. Any merged report should treat the first two visible macros as the tail of that prior register group.
- The line range ends in the middle of `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST`: only shift definitions are visible here; the matching masks are in the following chunk.
- Common-memory `DATA` fields are opaque. A compiler or parser should not infer higher-level semantics from the uniform `0xFFFFL` mask.
- Override value/enable pairs must be handled atomically enough for the hardware protocol. Setting an enable with stale value bits, or changing value bits while override is active, could perturb a live PHY lane.
- Reset, request, ACK, clear, and mask fields likely have side effects beyond plain storage. Generic read-modify-write helpers must respect hardware semantics such as write-one-to-clear, latched status, or handshake-driven updates.
- Reserved masks are present and should remain named as generated. Tooling must preserve names such as `RESERVED_15_13_MASK` and must not drop reserved-field definitions if consumers rely on them for full-register masking.
- All masks in this chunk are 16-bit-wide or narrower despite using long constants. Consumers should treat values as unsigned hardware fields and avoid sign-extension assumptions.
- Lane 0 and lane 1 groups share many field names but are distinct hardware instances. Automated transformations must preserve the `RAWLANE0` versus `RAWLANE1` prefix exactly.

## Unresolved Cross-Chunk References

- Lines before 96342 contain the comment anchor and preceding fields for `RAWCMN_DIG_MEM_CMN5_B0_R26`, plus earlier `CMN5_B0` rows.
- The continuation of `RAWCMN_DIG_MEM_CMN6` after `B6_R31`, if any, is outside this chunk.
- The code that consumes these macros for NBIO/PCIe PHY programming, lane bring-up, calibration, interrupt handling, and diagnostics is outside this chunk.
- The actual register offsets and access mechanism for `DWC_E12MP_PHY_X4_NS_X4_2_*` registers are not visible here and must be resolved from companion `nbio_6_1` offset/header files.
- The lane 1 AON section continues after line 98926, starting with the masks for `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` and likely the remaining lane 1 AON, IRQ, PMA, TX, and RX control groups.


### chunk_eac7edc5e641_0041 lines 98927-101341

# Chunk Research: chunk_eac7edc5e641_0041

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 98927-101341

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header for the Synopsys `DWC_E12MP_PHY_X4_NS_X4_2` PCIe/PHY register map. It contains C preprocessor constants only: each visible hardware register field is represented by a `__SHIFT` macro and a matching `_MASK` macro.

The range starts inside the `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` register's mask definitions, then covers the rest of RAWLANE1 receive/adaptation/control fields, complete RAWLANE2 and RAWLANE3 field groups, and the beginning of the shared `SUPX_DIG` group. It ends inside `SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, before all fields for that register are visible.

The chunk has 2,074 `#define` lines across 342 register-name groups. It has no include guard lines, structs, functions, enums, conditionals, or executable C.

## APIs And Data Defined

- The public API surface is generated macros named like `DWC_E12MP_PHY_X4_NS_X4_2_<block>__<field>__SHIFT` and `DWC_E12MP_PHY_X4_NS_X4_2_<block>__<field>_MASK`.
- All visible masks are 16-bit register masks with `L` suffixes, for example `0x0001L`, `0x00FFL`, `0x1FFFL`, `0xFC00L`, and `0xFFFFL`.
- The macros define field layout, not register offsets. Register addresses must come from the matching `nbio_6_1_offset.h` or other generated offset/base headers.
- RAWLANE1 coverage is partial in this chunk. Visible RAWLANE1 groups include AON DFE/AFE calibration offsets, RX phase adjustment, adaptation result fields, fast flags, IRQ status/clear/mask fields, PMA transfer controls, TX/RX control timing, and RX continuous-status bits.
- RAWLANE2 and RAWLANE3 repeat a lane-local register shape. Each has PCS transfer fields, FSM control/status/fast-path flags, AON calibration/adaptation fields, IRQ controls, PMA transfer fields, and TX/RX control fields.
- SUPX coverage begins at shared PHY-level fields: ID code words, reference clock override, MPLLA/MPLLB override inputs, supervisor override and ASIC input views, level override/input fields, analog override outputs/status, and part of the MPLLA power-control/timing block.

Major visible register families:

- `RAWLANE*_DIG_PCS_XF_*`: PCS-facing TX/RX request, reset, P-state, low-power detect, width, rate, MPLL selection/enable, adaptation, VCO/ref load, equalizer, ACK, FOM, and lane-number fields.
- `RAWLANE*_DIG_FSM_*`: per-lane firmware/FSM jump command control, memory address monitor, status monitor, fast-mode one-bit controls, and common calibration status.
- `RAWLANE*_DIG_AON_*`: always-on analog adaptation and calibration values, including IDAC/VDAC offsets, RX phase map/linear controls, MPLLA/MPLLB coarse tune results, RTUNE values, RX adaptation values, slicer controls, common calibration status, and eight `ADPT_CTL_*` 16-bit registers.
- `RAWLANE*_DIG_IRQ_CTL_*`: one-bit IRQ status registers for RX reset/request/rate/P-state/adaptation events, matching clear registers, and an IRQ mask register with six event mask bits.
- `RAWLANE*_DIG_PMA_XF_*`: PMA-facing lane/supervisor override and status fields, TX/RX request/reset override fields, PMA ACK bits, and lane RTUNE request.
- `RAWLANE*_DIG_TX_CTL_*` and `RAWLANE*_DIG_RX_CTL_*`: TX wait/clock controls and RX FSM/LOS/data-enable timing or continuous adaptation status.
- `SUPX_DIG_*`: shared reference clock, MPLLA/MPLLB clocking and spread-spectrum inputs, RTUNE/resume handshakes, ASIC input mirrors, analog override outputs, MPLL calibration/status, and threshold timer fields.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by driver code through preprocessor token pasting and register helper macros.

The typical consuming flow is:

1. NBIO or PCIe PHY code includes this shift/mask header with the matching offset header.
2. A register access helper reads or writes a 16-bit PHY register selected by an offset macro from another header.
3. The helper uses these `__SHIFT` and `_MASK` constants to pack or extract individual fields.
4. Hardware state changes happen through MMIO/register writes performed by the consumer, not by this header.

This chunk can still affect driver control indirectly. Incorrect masks or shifts can make later code poll the wrong DONE/ACK bit, clear the wrong IRQ bit, program a wrong lane rate/width/P-state field, or assert a wrong analog override.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to manipulate hardware state in RAWLANE1/2/3 and shared SUPX PHY registers.
- Lane-local state represented here includes RX/TX request/reset handshakes, P-state/rate/width settings, RX adaptation requests and results, DFE/AFE calibration values, CDR/VCO/ref-load values, common calibration status, IRQ status/clear/mask bits, and PMA/PCS ACK fields.
- Shared SUPX state represented here includes reference clock enable/divider/source/range/reset/bandgap controls, MPLLA/MPLLB enable/divider/multiplier/SSC/bandwidth controls, supervisor RTUNE/resume handshakes, RX VREF and TX VBOOST level controls, analog MPLL output/reset/calibration overrides, RTUNE override values, and MPLLA power FSM status/timing thresholds.
- Reserved fields are explicitly exposed as masks and shifts. Consumers should preserve them unless hardware documentation or generated programming sequences say otherwise.

## Dependencies

- This file depends on C preprocessor inclusion; it does not include other files in this slice.
- Address-level access depends on matching generated NBIO 6.1 offset/base definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`.
- Field use depends on AMDGPU/NBIO register helpers that combine register offsets with these shift/mask macros for MMIO or indirect PHY register access.
- The macro naming convention is part of the API. Register-table and field helper macros typically paste register and field tokens to form names with `__SHIFT` and `_MASK`.
- The field semantics are tied to the external ASIC register database/generator for `DWC_E12MP_PHY_X4_NS_X4_2`; this header is generated output rather than handwritten logic.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently program a different PHY field while still compiling cleanly.
- RAWLANE2 and RAWLANE3 are highly repetitive. Copy/paste or regeneration errors that mix lane numbers can compile but operate on the wrong lane.
- RAWLANE1 is only partially present in this chunk. It begins after earlier RAWLANE1 PCS/FSM/AON definitions, so chunk-local completeness checks must account for previous chunks.
- Many registers expose reserved high bits. Write paths should avoid using reserved masks as writable fields unless a generated sequence intentionally does so.
- IRQ clear/status/mask registers have similar names but different semantics. Mixing `*_IRQ`, `*_IRQ_CLR`, and `IRQ_MASK` fields could miss interrupts or clear latched events unexpectedly.
- Override fields often pair a value bit with an enable bit, such as reset/request overrides and analog override selectors. Programming value fields without corresponding enable fields may have no effect; programming enables with stale values can force unintended hardware state.
- Several status bits are likely polled by driver initialization or link-management paths, including `INIT_PWRUP_DONE`, `RX_ADAPT_DONE`, `CMNCAL_DONE`, `RT_ANA_COMP_RESULT`, `MPLL_CAL_RDY`, and ACK/status fields. Wrong masks can cause timeouts or false readiness.
- The chunk ends mid-register for the MPLLA FBCLK/FBDIGCLK timing threshold group. Any automated check for complete shift/mask pairs must include the next chunk.

## Unresolved Cross-Chunk References

- Lines before 98927 contain the start of `RAWLANE1_DIG_AON_DFE_PHASE_EVEN_VDAC_OFST` and earlier RAWLANE1 register groups; this chunk starts with only the tail mask lines for that register.
- Lines after 101341 contain the rest of `SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, including at least the reserved-field mask, and likely additional MPLLA SSC/timing fields.
- Register offsets and base-address mapping are outside this chunk, so absolute MMIO/PHY addresses cannot be resolved here.
- Consumer code paths that use these fields are outside this generated header; this chunk alone does not show which fields are read-only, write-only, write-one-to-clear, or sequence-sensitive.
- The authoritative generator/input database for NBIO 6.1 is not visible here, so field meanings beyond names and bit positions remain inferred from macro names.


### chunk_05b686f542ff_0042 lines 101342-103731

# Chunk Research: chunk_05b686f542ff_0042

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 101342-103731

## Scope

This chunk is a generated, data-only slice of the NBIO 6.1 shift/mask header. It defines C preprocessor constants for 16-bit fields in the DesignWare E12MP PHY X4 namespace, specifically the `DWC_E12MP_PHY_X4_NS_X4_2_*` instance.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_2_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`: only the final two mask macros for `MPLL_FBDIGCLK_DIS_TIME_THRESHOLD` and `RESERVED_15_8` are visible here. It then covers the rest of the supervisor/common `SUPX` MPLL/SSC/analog/RTUNE field definitions, a large generic-lane `LANEX` field surface for ASIC, TX/RX power, VCO calibration, CDR/DPLL, RX adaptation, statistics, digital analog bridge, analog TX, and analog RX controls, and the start of wildcard common-memory `RAWCMNX_DIG_MEM_CMN2` table field definitions. The range ends inside `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2`, after its `DATA__SHIFT` macro but before its `DATA_MASK` macro.

There are no functions, structs, enums, typedefs, includes, inline helpers, storage definitions, or executable statements in this range. The visible API is entirely generated `#define` constants with the usual forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This line range contains 2,390 lines total, with 2,119 `#define` lines and 271 register comment markers.

## APIs And Data Defined

The public compile-time API consists of bitfield location constants. `__SHIFT` macros define the starting bit position of a field. `_MASK` macros define the bit mask for that field, almost always as a 16-bit hexadecimal literal with an `L` suffix.

Major visible macro families:

- `SUPX_DIG_MPLLA_*`: the tail of MPLLA feedback-clock/FBDIGCLK timing fields, then complete visible definitions for MPLL coarse tune, skip-calibration coarse tune, and SSC phase/frequency registers. Fields include `MPLL_COARSE_TUNE_VAL`, `MPLL_SKIPCAL_COARSE_TUNE`, SSC `DTHR`, `VAL`, `ZERO_FREQ`, `FRACN_CTRL_DIV`, `FREQ_CNT_INIT`, `FREQ_PK`, and frequency override bits.
- `SUPX_DIG_MPLLB_*`: MPLLB calibration, override, status, timing-threshold, coarse-tune, skip-calibration, and SSC fields. Control/status names include `LOAD_CNT`, `MPLL_SKIPCAL`, `MPLL_EXTCAL`, `EXT_CHKFRQ_EN`, `EXT_COARSE_TUNE`, `EXT_CAL_DONE`, `OVRD_SEL`, `MPLL_FBDIGCLK_EN`, `MPLL_PCLK_EN`, `FAST_MPLL_PWRUP`, `FAST_MPLL_LOCK`, `DTB_SEL`, `FSM_STATE`, `MPLL_TOOSLOW`, `CHKFRQ_DONE`, `MPLL_CAL_RDY`, lane select/status bits, clock enable bits, calibration/reset/analog-enable bits, and timing thresholds for VCO stabilization, PCLK enable/disable, VCO power-down, analog power-up, FBCLK enable, and FBDIGCLK disable.
- `SUPX_ANA_MPLLA_*` and `SUPX_ANA_MPLLB_*`: analog MPLL miscellaneous, override, and ATB fields for both PLLs. These expose override-enable/value pairs for analog enable, calibration, feedback clock, reset, ATB measurement selections, scope controls, comparator controls, charge-pump ATB controls, and reserved ranges.
- `SUPX_ANA_RTUNE_*`, `SUPX_ANA_SWITCH_*`, `SUPX_ANA_BG`, and `SUPX_DIG_RTUNE_*`: common RTUNE, switch measurement, bandgap, digital RTUNE configuration/status/set-value fields. Names include calibration compare outputs, calibration-start controls, reference or measurement selections, impedance-setting values, `DONE`, `TOOLOW`, and `TOOHIGH` status bits.
- `LANEX_DIG_ASIC_*`: generic lane ASIC override/input/output fields for lane-level, TX, RX, RX equalization, and RX CDR/VCO interfaces. These contain many `*_OVRD_VAL` and `*_OVRD_EN` pairs for resets, requests, P-states, low-power detect, rate, width, TX main/pre/post cursor, TX enable, RX adaptation, RX termination, CDR/VCO, and detected/status outputs.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_RX_PWRCTL_*`: TX/RX power-state recipe fields for P0, P0S, P1, and P2, plus TX/RX power-up timing and RX power-up control fields. These define PLL selection, MPLL enable, TX/RX power state, reset behaviors, request timing, VCO wait or data-enable timing, lane-detection, calibration enable, and related reserved fields.
- `LANEX_DIG_TX_LBERT_*` and `LANEX_DIG_RX_LBERT_*`: loopback/BERT fields for mode selection, enable, sync/status, and error counting.
- `LANEX_DIG_RX_VCOCAL_*`: RX VCO calibration control, timing, and status fields, including tune value, calibration enable/reset, fine/coarse modes, done/status bits, FSM state, calibration counter/final values, and VCO correctness indicators.
- `LANEX_DIG_RX_CDR_*` and `LANEX_DIG_RX_DPLL_*`: RX alignment mask, CDR controls, SSC counters/gains, CDR status, DPLL frequency value, and DPLL frequency bounds.
- `LANEX_DIG_RX_ADPTCTL_*`: RX adaptation-control configuration fields `ADPT_CFG_0` through `ADPT_CFG_9`, reset adaptation configuration, adaptation status fields for ATT/VGA/CTLE/DFE taps, even/odd VDAC offset controls, slicer controls, bypass/error-slicer levels, statistics load/match/control/sample/count registers, and calibration-compensation clock control.
- `LANEX_DIG_ANA_*`: digital-to-analog bridge output fields for TX override, TX termination code, TX EQ override, RX control override, RX power override, RX VCO override, RX calibration, DAC controls, RX AFE ATT/VGA/CTLE, RX scope, slicer control, IQ phase/sense controls, calibration DAC control, analog signal-change enables, phase-adjust clock controls, and analog status.
- `LANEX_ANA_TX_*` and `LANEX_ANA_RX_*`: direct analog TX/RX field definitions for override measurement, TX power override, alternate bus, ATB selections, VBOOST, termination codes, IBOOST, override clock, miscellaneous TX controls, RX IQ skew ATB, DCC override, RX power controls, ATB reference, CDR AFE, miscellaneous override, calibration muxes, measurement controls, RX termination, slicer control, and RX ATB voltage-regulator fields.
- `RAWCMNX_DIG_MEM_CMN2_B*_R*`: beginning of wildcard/common memory table entries. Each visible table register has a single `DATA` field at shift `0x0` with an expected full-width mask `0xFFFFL`. In this chunk the visible sequence starts at `B0_R0`, includes all `B0_R0` through `B0_R31`, all `B1_R0` through `B1_R31`, and starts `B2_R0` through the `DATA__SHIFT` macro for `B2_R2`.

## Control Flow

There is no runtime control flow in this chunk. It has no branches, loops, calls, returns, polling, locking, or error paths.

The indirect consuming flow is the normal AMDGPU generated-register pattern:

1. Driver or generated table code includes `nbio_6_1_sh_mask.h` together with matching NBIO 6.1 offset/address/default headers.
2. A register helper, direct macro reference, or token-pasting pattern selects a register field.
3. For writes, the caller shifts a value by `__SHIFT`, constrains it with `_MASK`, and merges it into a register image for MMIO, SMN, or indirect PHY access implemented elsewhere.
4. For reads, the caller masks raw register bits and shifts them back into a symbolic field value.

This chunk therefore controls bit placement for hardware register access, but it does not itself access hardware or decide sequencing.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants describe hardware-visible state fields for the `X4_2` PCIe/NBIO PHY instance.

State represented by the macros includes:

- Supervisor/common PLL state: MPLLA/MPLLB calibration controls, coarse-tune values, SSC phase/frequency controls, PCLK/FBCLK/FBDIGCLK timing thresholds, reset/analog enable/status bits, and PLL FSM/status indicators.
- Supervisor analog state: MPLL analog override controls, ATB measurement selections, RTUNE calibration values/status, switch measurement state, and bandgap control/status.
- Generic lane ASIC state: lane/TX/RX request, rate, pstate, reset, width, low-power detect, enable, adaptation, equalization, CDR/VCO, and status/acknowledgement fields.
- TX/RX power-management state: P0/P0S/P1/P2 recipes, PLL selection, MPLL enable, power-up/down timing, reset timing, lane-detect behavior, and calibration triggers.
- RX signal-processing state: VCO calibration, CDR, DPLL, RX adaptation configuration, ATT/VGA/CTLE/DFE tap status, VDAC offsets, slicer levels, and RX statistics controls/counters.
- Diagnostic/test state: LBERT controls and error count, analog test-bus selections, scope/measurement controls, ATB voltage-regulator controls, and analog status mirrors.
- Common memory table state: `RAWCMNX_DIG_MEM_CMN2` data entries exposed as 16-bit `DATA` fields.

Incorrect definitions here do not mutate software state directly, but they can cause consumers to program or read the wrong hardware bitfield while still compiling cleanly.

## Dependencies

- The header-level include guard, license, and earlier definitions are outside this range. This chunk assumes the surrounding generated header context.
- These field definitions are meaningful only with matching generated address/default headers, especially `nbio_6_1_offset.h`, `nbio_6_1_default.h`, and `nbio_6_1_smn.h`.
- Consumers depend on the exact generated naming convention: full register path, double-underscore field separator, `__SHIFT` suffix for shifts, and `_MASK` suffix for masks.
- The `DWC_E12MP_PHY_X4_NS_X4_2_*` prefix ties this chunk to PHY X4 instance `2`; analogous chunks for `X4_0`, `X4_1`, and later/nearby `X4_2` ranges are needed for cross-instance consistency.
- Field legality, reset values, side effects of writes, reserved-bit requirements, and required register access ordering are not present in this chunk. Those semantics must come from the AMD register database, hardware programming guides, or the consuming AMDGPU/NBIO code.
- Runtime access paths are external. This file gives bit positions and masks, not MMIO/SMN addresses, indirect indexing rules, locking, delays, or polling behavior.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can silently redirect register writes into adjacent PHY fields.
- Every non-reserved field's mask must align with its shift and width. Consumers generally trust these generated pairs without independent validation.
- `RESERVED_*` fields are explicitly exposed. Code should avoid writing arbitrary values through reserved masks unless a hardware guide or generated sequence requires it.
- Override registers are high risk because many fields are paired `*_OVRD_VAL` and `*_OVRD_EN`; setting the enable bit changes whether normal ASIC/PCS/PMA control or a forced software value drives the PHY.
- Status, clear, mask, and control names can be visually similar in adjacent blocks. Mixing status-like fields with control/override fields can break link training, lose diagnostic information, or leave interrupts/statistics disabled.
- Power, PLL, VCO, CDR, DPLL, and adaptation timing fields affect link bring-up and stability. Bad constants may appear only as PCIe training instability or device bring-up failures.
- Repeated suffixes across MPLLA/MPLLB, TX/RX, P0/P0S/P1/P2, digital/analog, and ASIC/override/status namespaces are intentional. Any tooling must compare the full macro prefix, not only the final field name.
- `RAWCMNX_DIG_MEM_CMN2` is a dense generated table. Missing, reordered, or duplicate `B<n>_R<n>` entries can be hard to detect if handwritten consumers reference only selected entries.
- The line range is not register-group aligned at either boundary, so local completeness checks must explicitly account for partial first and last registers.

## Unresolved Cross-Chunk References

- Lines before 101342 contain the comment and first four macros for `DWC_E12MP_PHY_X4_NS_X4_2_SUPX_DIG_MPLLA_MPLL_PWR_CTL_MPLL_FBCLK_EN_AND_MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, including the shifts for `MPLL_FBCLK_EN_TIME_THRESHOLD`, `MPLL_FBDIGCLK_DIS_TIME_THRESHOLD`, `RESERVED_15_8`, and the `MPLL_FBCLK_EN_TIME_THRESHOLD_MASK` macro.
- Lines before this chunk also contain earlier `X4_2_SUPX` MPLLA power-control groups, so the visible MPLLA portion here is not the complete MPLLA register surface.
- Lines after 103731 contain `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2__DATA_MASK` and the continuation of `RAWCMNX_DIG_MEM_CMN2` through later banks/rows. This chunk alone cannot verify the full `CMN2` table.
- Adjacent chunks are needed to determine where the `X4_2` instance begins and ends, and to compare this `LANEX` wildcard surface against concrete lane-specific `LANE0`-`LANE3` or `RAWLANE*` definitions.
- Actual users of these macros are outside this chunk. The order of hardware programming, required delays, access method, and ASIC-specific workaround context cannot be inferred from these generated defines alone.


### chunk_25537345f31a_0043 lines 103732-106474

# Chunk Research: chunk_25537345f31a_0043

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 103732-106474

## Scope

This chunk is a generated NBIO 6.1 shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_*` registers. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, structs, enums, conditionals, storage definitions, loops, or executable statements.

The range starts on the `_MASK` half of `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2`; that register's comment and `__DATA__SHIFT` are in the previous chunk. It then covers contiguous `DATA` field definitions through `CMN2_B2_R3` and onward across common-memory groups `CMN2`, `CMN3`, `CMN4`, and `CMN5`. The range ends on the `_MASK` half of `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R20`; the following `CMN5_B6_R21` entry begins in the next chunk.

Within the requested range there are 1,829 visible `#define` lines and 914 visible register comments. The local pattern is highly regular:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN<n>_B<b>_R<r>__DATA__SHIFT` is always `0x0`.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN<n>_B<b>_R<r>__DATA_MASK` is always `0xFFFFL`.
- Each commented register name marks one 16-bit data word in a common-memory/bank/row style namespace.

## APIs And Data Defined

The public API surface is the macro namespace exported by this header. Consumers include the header and use these constants to encode or decode the `DATA` field of NBIO DWC E12MP PHY common-memory registers.

Visible register ranges include:

- Tail of `CMN2_B2`: `R2` mask only, then complete entries for `R3` through `R31`.
- Complete `CMN2_B3` through `CMN2_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN3_B0` through `CMN3_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN4_B0` through `CMN4_B7`: rows `R0` through `R31` for each bank.
- Complete `CMN5_B0` through `CMN5_B5`: rows `R0` through `R31` for each bank.
- Partial `CMN5_B6`: rows `R0` through `R20`, ending at the `R20` mask.

These macros define field layout only, not register addresses. The matching NBIO 6.1 address/default headers provide related symbols such as `smnDWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R20_DEFAULT`; the chunk itself only states that each register exposes a low-16-bit `DATA` field.

## Control Flow

There is no direct runtime control flow in this chunk. Its behavior is compile-time substitution:

1. AMDGPU or power-management code includes `nbio_6_1_sh_mask.h` with the matching NBIO 6.1 address/default headers.
2. Driver code selects a DWC E12MP PHY common-memory register address from companion generated headers.
3. Register access helpers or raw bit operations use `__DATA__SHIFT` and `__DATA_MASK` to pack, preserve, or extract the 16-bit data payload.
4. Hardware-visible effects occur only when external code reads or writes the selected MMIO/SMN register.

Because every visible field starts at bit 0 and uses mask `0xFFFFL`, these constants describe a uniform 16-bit payload register family rather than complex multi-field packed registers.

## State And Invariants

- The chunk defines no mutable C state. It encodes hardware register layout as preprocessor integer literals.
- Every complete visible register entry has exactly one field, `DATA`, with shift `0x0` and mask `0xFFFFL`.
- The common-memory naming hierarchy appears to be `CMN` instance, bank `B`, and row/register `R`; those indices are part of the hardware ABI and should not be treated as interchangeable aliases.
- The constants imply that bits 15:0 contain meaningful data and upper bits are outside the `DATA` field. Consumers performing read-modify-write operations should not assume the upper bits are writable or irrelevant without hardware documentation.
- The repeated values are intentional generated data. Deduplicating them into one shared macro would change the exported token API that downstream code may reference by exact register name.
- The first and last entries are split by chunk boundaries, so local pair-validation over this chunk alone will report one orphan mask at the start and will not see the next row after the ending register.

## Dependencies

- `nbio_6_1_sh_mask.h` provides the surrounding include guard and the rest of the generated NBIO field namespace.
- Matching NBIO 6.1 address and default headers, especially `nbio_6_1_d.h` and `nbio_6_1_default.h`, are needed to bind these field layouts to actual register offsets and reset/default values.
- Direct in-tree include users found for this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, and PowerPlay include wrappers under `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/`.
- Runtime use depends on AMDGPU/NBIO register access helpers and SMN/MMIO access paths outside this chunk.
- The true semantic meaning of each memory word, valid data values, reset behavior, and access permissions are not present in this sh/mask slice; they must come from generated register databases, default headers, hardware documentation, or established driver programming sequences.

## Risks

- Numeric fidelity is the main invariant. A changed shift or mask would compile cleanly but could cause the driver to read, write, or preserve the wrong bits in PHY common-memory registers.
- The section is generated and extremely repetitive, making manual review prone to boundary and copy/paste mistakes. Index tokens such as `CMN3_B7_R31` and `CMN4_B0_R0` differ only in small substrings.
- Consumers can combine a valid `DATA_MASK` macro with the wrong register address without compiler errors. The macro names and matching address-header symbols are the only local guardrails.
- The chunk does not indicate whether these memory rows are read-only, write-only, latch-on-read, require indirect access sequencing, or have side effects. Treating them as ordinary writable data words could be unsafe without the programming model.
- Upper 16 bits are not described by the `DATA` mask. Code that writes full 32-bit values should preserve or intentionally set upper bits according to external documentation.
- The chunk starts and ends mid-series. Automated completeness checks must include neighboring chunks to avoid false reports around `CMN2_B2_R2` and `CMN5_B6_R21`.

## Unresolved Cross-Chunk References

- Lines before 103732 contain the comment and shift for `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN2_B2_R2` and earlier `CMN2_B2_R0`/`R1` entries.
- Lines after 106474 continue `CMN5_B6` starting at `R21` and likely complete the remaining rows/banks in the same generated memory table.
- Register address macros, base indices, and default values are outside this chunk, so this report cannot map any visible field to an actual SMN/MMIO address or reset value.
- Runtime users of the specific `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_*` macros are not visible in this chunk. Any access ordering, locking, indirect-index protocol, or PHY initialization sequence must be reconstructed from driver code and neighboring generated headers.


### chunk_eddcd66ae321_0044 lines 106475-108964

# Chunk Research: chunk_eddcd66ae321_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 106475-108964

## Scope

This chunk is a generated AMD NBIO ASIC register field mask header section. It contains preprocessor-only register field metadata: each register comment is followed by `#define` symbols for field `__SHIFT` offsets and matching `_MASK` constants. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The chunk defines about 2,016 macro lines across 468 register-comment groups. Most DWC PHY macros use 16-bit masks with an `L` suffix, while the KPFIFO/KPNP blocks in the middle use 32-bit masks.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register-access code and generated register helpers. The primary macro forms are:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a named hardware field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or composing the field.

Major macro families visible in this line range:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6_R21` through `...CMN5_B6_R31`, then `...CMN5_B7_R0` through `...CMN5_B7_R31`, and `...CMN6_B0_R0` through `...CMN6_B6_R31`: common memory data registers. Each exposes only `DATA` at shift `0x0` with mask `0xFFFFL`.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_*`: common control and PLL override fields for PHY instance `X4_2`, including `CMN_CTL`, MPLLA/MPLLB bandwidth override, SSC control override, and SSC enable override.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_PCS_XF_*`: lane PCS transmit/receive override, PCS input/output, reset/request, link power-state, rate/width, master MPLL state, detect-RX, RX adaptation, RX LOS threshold, VCO/ref load, and TX preset/main/post direction fields.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_FSM_*`: lane FSM override, memory/status monitor, fast-path calibration/adaptation/power-up controls, and common-calibration status fields.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_AON_*`: always-on analog/digital lane state, including AFE/CTLE/VGA/DFE offset readbacks, phase adjustment, MPLL coarse tune, RTUNE values, adaptation results, fast flags, slicer controls, common-calibration status, and adaptation control registers.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_IRQ_CTL_*`: RX interrupt status, clear, and mask fields for reset, request, rate, pstate, adaptation request, and adaptation disable events.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_PMA_XF_*`: PMA lane/supervisor override input/output and PMA-side ACK/status fields, plus lane RTUNE request.
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWLANEX_DIG_TX_CTL_*` and `RX_CTL_*`: TX/RX control FSM, clock, LOS-mask, RX data-enable override, off-cancel continuous status, and adaptation continuous status fields.
- `KPFIFO2_*`: address block `nbio_lcu_kpfifo_kpfifo2_kpfifo_dir`, including hardware revision ID, four per-lane primary TX FIFO control registers, and PCS/PMA soft reset.
- `KPNP_SNPS2_*`: address block `nbio_lcu_kpnp_kpnp2_kpnp_dir`, including hardware version/PHY info, lane ID, lane request/ack status, PMA control, PHY/lane soft reset, and reset-register behavior under DXIO PHY reset.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_DIG_*`: start of the `X4_3` PHY supervisor digital address block, including IDCODE, refclk override, MPLLA/MPLLB override/ASIC input, supervisor override and status, level override, analog override outputs, MPLL power-control/calibration/status/timing/coarse-tune, and SSC phase/frequency macros.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_*`: start of supervisor analog MPLLA macros for misc, override, ATB1, ATB2, and the beginning of ATB3.

## Control Flow

There is no executable control flow in this chunk. The effective control behavior comes from downstream code that reads/writes hardware registers with these masks and shifts.

The register groups imply several hardware flows:

- PLL override/configuration flow: common MPLLA/MPLLB bandwidth and SSC override macros in `X4_2`, and the more complete `X4_3_SUP_DIG_MPLLA/MPLLB_*` override, ASIC input, power-control, calibration, status, timing, coarse-tune, and SSC macros.
- Lane request/ack flow: PCS/PMA TX/RX request, reset, pstate, rate, width, ACK, and detrx fields define the bit-level interface between PCS, PMA, and lane FSMs.
- RX adaptation/calibration flow: RX override/input fields, FSM fast RX calibration/adaptation registers, AON adaptation result registers, and IRQ status/clear/mask macros expose a flow for requesting, observing, and acknowledging RX adaptation.
- Reset flow: `PHY_FUNC_RST`, KPFIFO PCS/PMA reset, KPNP PHY/lane soft reset, and reset-on-DXIO-PHY-reset fields provide multiple reset controls across different address blocks.

## State

No state is allocated by this header. The macros describe hardware state fields in MMIO/register space.

Important state categories represented here:

- Data-table state: common memory `DATA` fields for CMN5/CMN6 register banks.
- PLL and clock state: MPLLA/MPLLB enable, multiplier, bandwidth, divider clocks, SSC parameters, calibration, lock/power, and status fields.
- Lane link state: pstate, LPD, width, rate, MPLL selection/enables, reset/request/ack, detrx result, and lane number.
- RX analog/adaptation state: AFE/CTLE/VGA/DFE offsets, phase maps, adaptation tap values, slicer controls, RX LOS threshold, VCO/ref load values, FOM, and adaptation done flags.
- Interrupt state: RX IRQ latched status, clear bits, and mask bits.
- KPFIFO/KPNP state: FIFO lane setup, link IDs, FIFO depths/pointers/bypass/init/debug fields, lane request/ack bits, lane disable bits, PMA tuning controls, and reset controls.

## Dependencies

This chunk depends on the surrounding generated ASIC register header conventions:

- Register address macros are expected to be defined elsewhere, likely in the paired `nbio_6_1_d.h` or earlier/later sections of this same generated include tree. This chunk provides masks/shifts only.
- Downstream users must include this header before referencing the exact macro names.
- Register helper macros in AMDGPU typically combine a register field value with the corresponding `_MASK` and `__SHIFT`; this chunk assumes that convention but does not define helper APIs itself.
- Hardware interpretation depends on NBIO 6.1 and the Synopsys/DWC E12MP PHY register map. The comments preserve address-block boundaries for KPFIFO, KPNP, and the `X4_3` PHY supervisor map.

## Risks

- The line range begins inside a generated common-memory table at `...CMN5_B6_R21`; definitions for `R0` through `R20` are outside this chunk. Any per-bank summary must merge with the previous chunk to avoid presenting this bank as complete.
- The line range ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`; only `force_fine_high` and `force_fine_low` shifts are visible here. Its remaining shifts and all masks are in the next chunk.
- Macro names are long and highly similar. Manual edits or consumers using string generation are vulnerable to off-by-one lane/register-bank errors, especially in CMN memory banks, KPFIFO lane 0-3 controls, KPNP lane 0-3 request/status/reset fields, and paired MPLLA/MPLLB blocks.
- Most DWC PHY masks in this chunk are 16-bit (`0xFFFFL` or narrower), but KPFIFO/KPNP masks are 32-bit. Consumers must not assume a uniform field width across the chunk.
- Several macros expose reserved bits. Downstream write paths should preserve reserved fields unless the hardware documentation says otherwise.
- Override enable/value pairs appear repeatedly, such as reset/request/adaptation/SSC/MPLL controls. Using a value bit without the corresponding override-enable bit, or vice versa, can produce no-op writes or force unintended hardware behavior.
- Status and clear registers are distinct in the IRQ block. Confusing `*_IRQ` with `*_IRQ_CLR` may either fail to clear an interrupt or clear it unexpectedly.

## Unresolved Cross-Chunk References

- Previous chunk: completes the earlier part of the `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN5_B6` table, at least `R0` through `R20`, before this chunk starts at `R21`.
- Next chunk: completes `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3` and likely continues the `SUP_ANA_MPLLA` analog register family.
- Register address definitions for all mask/shift macros are not in this chunk and must be resolved in the matching generated address header or adjacent generated source sections.
- Behavioral meaning of field values, valid enumerations, timing units, and reset side effects are not encoded here; those require hardware documentation or driver call sites that use these macros.


### chunk_af158b2de079_0045 lines 108965-111332

# Chunk Research: chunk_af158b2de079_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 108965-111332

## Scope

This chunk is a generated-style AMD NBIO 6.1 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comment markers; it defines no functions, structs, enums, storage, or executable logic.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`, covers the rest of the visible `SUP_ANA`/`SUP_DIG_RTUNE` support-register fields, covers a large complete `LANE0` PHY field block, and then starts the corresponding `LANE1` block through the beginning of `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2`.

Major visible areas:

- Tail of supervisor analog MPLLA ATB3 fields, then complete supervisor analog MPLLB, RTUNE, switch measurement, miscellaneous measurement, and bandgap field definitions.
- Supervisor digital RTUNE configuration, set-value, and status fields for RX, TX down, and TX up calibration/termination paths.
- `LANE0_DIG_ASIC_*` override and live ASIC-facing TX/RX fields, including lane loopback, TX/RX request/reset/rate/width/P-state, TX coefficients, RX equalization, CDR/VCO load values, status, and override outputs.
- `LANE0_DIG_TX_PWRCTL_*`, `LANE0_DIG_RX_PWRCTL_*`, `LANE0_DIG_RX_VCOCAL_*`, `LANE0_DIG_RX_CDR_*`, `LANE0_DIG_RX_DPLL_*`, `LANE0_DIG_RX_ADPTCTL_*`, and `LANE0_DIG_RX_STAT_*` fields for lane power sequencing, VCO calibration, clock/data recovery, DPLL bounds, receiver adaptation, and RX statistic collection.
- `LANE0_DIG_ANA_*` and `LANE0_ANA_*` fields that bridge digital control/status with analog TX/RX override, calibration, ATB measurement, DAC, AFE, slicer, phase, termination, and power-control registers.
- Beginning of `LANE1_DIG_ASIC_*` and `LANE1_DIG_TX_PWRCTL_*`, largely mirroring the earlier lane-0 ASIC and TX power-state definitions until the chunk ends mid-register.

## APIs And Macro Surface

The public surface is macro-only. Each hardware field is exposed through the generated convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk has 2,156 `#define` entries under 212 register comment markers. Consumers use these constants with matching NBIO 6.1 register address/offset macros from sibling generated headers and with AMDGPU bitfield helpers or equivalent read-modify-write code.

Important macro families in this range include:

- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_*`: analog support controls and observation points for MPLLB enable/calibration/fb-clock/reset override, ATB voltage/current measurement selection, RTUNE DAC/mode/frc controls, switch measurement paths, and bandgap/vref/chop controls.
- `DWC_E12MP_PHY_X4_NS_X4_3_SUP_DIG_RTUNE_*`: digital RTUNE skip/configuration, current status, RX/TX set values, and RX/TX status readbacks.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_ASIC_*` and `LANE1_DIG_ASIC_*`: ASIC-facing lane control, override, and status fields. These cover TX/RX reset, request, low-power detect, data enable, invert, P-state, rate, width, PLL select, RX detect, TX coefficients, beacon/VBOOST/IBOOST, RX CDR/VCO load values, equalizer fields, ACK/LOS/VALID/adaptation status, and loopback bits.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_TX_PWRCTL_*` and `LANE1_DIG_TX_PWRCTL_*`: TX power-state and power-up timing controls for P0/P0S/P1/P2, analog refgen, VCM hold, clock, word clock, reset, serial enable, digital clock, data enable, RX-detect allowance, and TX startup timing.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_PWRCTL_*`: RX power-state and power-up control/timing fields for analog/digital clocks, reset, CDR, AFE/DFE adaptation, data enable, request, termination, phase, VCO wait, and reference-load timing.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_VCOCAL_*`, `RX_CDR_*`, and `RX_DPLL_*`: VCO calibration controls/status, CDR hold/lock/lane-mode configuration, CDR status, DPLL frequency, and DPLL frequency-bound fields.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_ADPTCTL_*`: receiver adaptation control and status fields for ATT/VGA/CTLE/DFE taps, bypass modes, adaptation intervals, slicer offsets, status latches, and reset configuration.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_RX_STAT_*`: RX statistic match/control/sample/count fields and comparator clock controls.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE0_DIG_ANA_*` and `LANE0_ANA_*`: digital-to-analog override outputs and analog TX/RX controls for TX term/EQ/VBOOST/IBOOST/ATB, RX power, DCC, CDR AFE, calibration muxing, ATB measurement, termination, slicer, DAC, IQ phase/sense, and analog status.

## Control Flow

There is no runtime control flow in this chunk. It is declarative register metadata.

The implied hardware flows are visible from the register grouping:

- Supervisor RTUNE and analog support fields let external code configure or inspect shared PHY analog resources before or during lane operation.
- Lane ASIC override/input/output groups support link bring-up and debug flows where software may force request/reset/rate/width/P-state, TX coefficients, loopback, VBOOST/IBOOST, RX equalizer, and CDR/VCO parameters, then observe ACK/LOS/VALID/adaptation status.
- TX and RX power-control groups encode power-state sequencing and timing. External code can program per-state enables and delays, then rely on hardware sequencing around refgen, VCM hold, clocking, reset, serial/data enable, RX detect, CDR, AFE/DFE adaptation, and termination.
- RX VCO, CDR, DPLL, and adaptation blocks provide calibration and tracking control/status surfaces likely polled or programmed by PHY initialization, retraining, diagnostics, or recovery paths.
- RX statistic blocks imply a measurement flow: configure masks/match criteria and sample counts, then read accumulated statistic counters or done bits.
- Analog override and ATB measurement fields expose manufacturing/debug/calibration paths that can force analog controls or select measurement nodes.

## State Represented

The chunk models bit-level hardware state for one DWC E12MP X4 PHY instance and its lane registers:

- Shared analog state: MPLLB enable/calibration/reset override, regulator and voltage measurement selections, RTUNE DAC/mode/frc state, switch measurement muxes, bandgap and vref controls, and reserved high-bit fields.
- Shared digital RTUNE state: skip-calibration control, raw RTUNE status, RX/TX set values, and RX/TX status readbacks.
- Lane control state: loopback, TX/RX reset/request, low-power detect, data enable, invert, rate, width, P-state, PLL selection, RX-detect request, beacon, disable, and termination mode.
- TX state: per-power-state enable bits, TX main/pre/post cursor values, IBOOST/VBOOST controls, TX analog/digital clocks, refgen, VCM hold, reset, serial enable, data enable, RX-detect allowance, term-code override, and power-up timing.
- RX state: power-state enable bits, CDR/DFE/AFE/adaptation controls, VCO calibration values/status, CDR lock and lane-mode controls, DPLL frequency bounds, equalizer and DFE tap settings/status, slicer offsets, RX data/valid/LOS/adaptation status, and statistic counters.
- Analog/debug state: ATB muxing/measurement, DAC controls, IQ phase/sense, DCC override, calibration muxes, RX/TX power overrides, analog status words, and multiple reserved fields.

Most masks indicate 16-bit register fields. Many registers include explicit `RESERVED_*` macros for unused bits, which callers should preserve rather than write with arbitrary values.

## Dependencies

This header segment depends on the broader generated AMD ASIC register ecosystem:

- Matching NBIO 6.1 register offset/address definitions are required to turn these field masks into actual MMIO accesses.
- AMDGPU code must use the same macro naming convention and bitfield helper expectations when composing, updating, or extracting field values.
- Correctness depends on the hardware specification and the generator inputs that produced both this `*_sh_mask.h` file and its matching address headers.
- Adjacent chunks are required for complete register definitions at both boundaries because this range starts and ends inside individual register blocks.

No local include, type, function, global variable, or runtime dependency is introduced by this chunk itself.

## Risks

- The chunk begins mid-register at `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3__override_amp_atb__SHIFT`; the register comment and earlier `force_fine_high`/`force_fine_low` shift definitions are outside this range, while their masks are inside it.
- The chunk ends mid-register after `DWC_E12MP_PHY_X4_NS_X4_3_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2__TX_P2_ANA_VCM_HOLD_MASK`; the remaining P2 masks and following lane-1 power/timing definitions are outside this range.
- Lane-0 and lane-1 blocks are mechanically similar but not completely visible in one chunk. A generator mismatch or lane-number copy error would compile cleanly while programming the wrong hardware field.
- The header does not encode access semantics. Names such as `*_STAT`, `*_ACK`, `*_DONE`, `*_OVRD`, `*_EN`, `*_RESET`, and timing fields imply read-only, writeable, sticky, self-clearing, or sequencing-sensitive behavior that must be confirmed in the register spec or consumers.
- The exposed analog, ATB, ATE-like, DAC, DCC, slicer, and calibration fields can disturb PHY bring-up or signal quality if used outside controlled initialization/debug paths.
- Multi-bit fields provide placement only, not valid encodings or ranges. Examples include `RATE`, `WIDTH`, `PSTATE`, TX cursor values, VCO load values, DPLL frequency bounds, adaptation intervals, DFE tap values, slicer offsets, and RTUNE set/status values.
- Reserved masks are visible and may tempt full-register writes. Consumers should preserve reserved bits during read-modify-write sequences unless the hardware specification explicitly says otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `DWC_E12MP_PHY_X4_NS_X4_3_SUP_ANA_MPLLA_ATB3`, including its register marker and the missing leading shift definitions.
- Previous chunk: needed to understand the preceding MPLLA supervisor analog block and compare MPLLA/MPLLB field symmetry.
- Next chunk: needed to complete `DWC_E12MP_PHY_X4_NS_X4_3_LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2` and continue lane-1 TX/RX power, calibration, analog, and adaptation definitions.
- Next chunk: needed to determine whether lane-1 fully mirrors the lane-0 register families covered here and where lane-2 definitions begin.
- External consumers: needed to identify which fields are actively used by driver code, which are debug-only, which are read-only status, and which require special write-one-to-clear or timing-sensitive sequencing.


### chunk_2a345cfb148d_0046 lines 111333-113705

# Chunk Research: chunk_2a345cfb148d_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 111333-113705

## Scope

This chunk is a generated bitfield macro slice from the NBIO 6.1 shift/mask header. It contains only C preprocessor definitions and register-name comments for Synopsys/AMD `DWC_E12MP_PHY_X4_NS_X4_3` PCIe PHY lane registers. There are no structs, functions, enums, inline helpers, or executable statements.

The range starts inside the `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2` register group, at its mask definitions, and ends inside the `LANE2_DIG_RX_STAT_MATCH_CTL0` register group, before the matching masks for that register. Most of the chunk covers the end of lane 1 and the start/middle of lane 2:

- Lane 1 TX power timing and TX LBERT masks.
- Lane 1 RX power-state, RX VCO calibration, CDR/DPLL, adaptation, statistic, digital analog-override, and analog TX/RX control/status masks.
- Lane 2 digital ASIC override/input/output masks, TX/RX power-control masks, RX VCO/CDR/DPLL/adaptation masks, and the beginning of lane 2 RX statistic masks.

The visible slice has 2,142 `#define` lines and 231 register-comment anchors. It contains approximately balanced `__SHIFT` and `_MASK` constants, except where the requested range cuts through register groups at the beginning and end.

## APIs And Data Defined

The public API surface is a set of register-field macros named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The macros expose bit positions and bit masks for 16-bit register fields. Consumers combine these constants with the corresponding register offsets from `nbio_6_1_offset.h` and default values from `nbio_6_1_default.h` when programming NBIO/PCIe PHY registers.

Major visible register families include:

- `LANE1_DIG_TX_PWRCTL_*`: tail of TX P-state P2 masks, TX power-up timing fields, and TX LBERT pattern/error-control fields.
- `LANE1_DIG_RX_PWRCTL_*`: RX P-state P0/P0S/P1/P2 fields for LOS, AFE, clock regulator, dividers, DCC, deserializer, CDR, VCO reset/calibration, continuous calibration, and digital clock enable; plus RX power-up timing and control fields.
- `LANE1_DIG_RX_VCOCAL_*`: VCO calibration control, timing, and status fields including calibration reference selections, load/start bits, frequency bounds, done/fail indicators, and status readbacks.
- `LANE1_DIG_RX_CDR_*` and `LANE1_DIG_RX_DPLL_*`: CDR control/status and DPLL frequency/bound fields used for receive clock/data recovery behavior.
- `LANE1_DIG_RX_ADPTCTL_*`: adaptation configuration, reset, status, DFE tap status, slicer controls, VDAC offsets, error slicer levels, and DFE bypass offsets.
- `LANE1_DIG_RX_STAT_*`: statistic load, masks, pattern match controls, statistic/correlation controls, sample/count registers, and calibration comparison clock control.
- `LANE1_DIG_ANA_*` and `LANE1_ANA_*`: digital outputs that override analog TX/RX controls, TX termination/equalization controls, RX calibration and DAC selection, AFE/CTLE/scope/slicer controls, analog status readbacks, ATB measurement controls, power overrides, CDR/AFE controls, termination controls, and VREG/REGREF measurement selections.
- `LANE2_DIG_ASIC_*`: lane 2 ASIC-facing override and normal input/output register masks for TX, RX, RX equalization, CDR/VCO, loopback, power-state, rate, width, request/ack, EQ cursor, and adaptation signals.
- `LANE2_DIG_TX_PWRCTL_*`, `LANE2_DIG_RX_PWRCTL_*`, `LANE2_DIG_RX_VCOCAL_*`, `LANE2_DIG_RX_CDR_*`, `LANE2_DIG_RX_DPLL_*`, and `LANE2_DIG_RX_ADPTCTL_*`: lane 2 equivalents for the same PHY power, calibration, clock recovery, frequency, adaptation, slicer, VDAC, and status fields.
- `LANE2_DIG_RX_STAT_*`: the visible beginning of lane 2 RX statistic support, including `LD_VAL_1`, `DATA_MSK`, and partial `MATCH_CTL0` shift definitions.

## Control Flow

There is no runtime control flow in this chunk. The macros influence control flow only indirectly through register access paths compiled elsewhere.

The typical consuming flow is:

1. A driver source includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
2. Register helper macros or direct MMIO code select a register offset such as an `smnDWC_E12MP...` constant from the offset header.
3. The code uses the `__SHIFT` and `_MASK` macros from this header to compose, extract, or update individual hardware fields.
4. The resulting value is written to, or read from, the NBIO/PCIe PHY register through AMDGPU MMIO/SMN access helpers.

Within the visible chunk, control semantics are represented by field names rather than executable branches. Examples include enable bits (`*_EN`, `*_OVRD_EN`, `*_CLK_EN`), reset bits (`*_RST`, `*_RESET`), power-state selectors (`PSTATE`, `P0`, `P0S`, `P1`, `P2`), status/done/fail bits (`*_DONE`, `*_FAIL`, `*_LOCK`, `*_ACK`), and pattern/statistic controls (`LBERT`, `MATCH_CTL`, `STAT_CTL`).

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants define how other code interprets and modifies hardware state.

Hardware state covered by the visible fields includes:

- TX and RX PHY power sequencing: reference generator, VCM hold, clock enables, analog resets, serial/data enables, RX detect, LOS, AFE, deserializer, CDR, and VCO control.
- Power-up and calibration timing: wait/skip fields for TX/RX clock, VCM, VBOOST, RX detect, LOS, DCC, VREG, CDR, deserializer, VCO calibration, and related fast-path controls.
- RX VCO/CDR/DPLL state: calibration commands, frequency-tune settings, boundaries, lock/done/fail/status readbacks, and phase detector controls.
- Link BERT/test and statistic state: LBERT modes/patterns/error counters, pattern masks, statistic sample/count registers, correlation source controls, and calibration comparison clocks.
- Equalization and adaptation state: ATT/VGA/CTLE/DFE coefficients, adaptation thresholds, adaptation reset bits, DFE tap status, slicer levels, VDAC offsets, and bypass/error controls.
- Analog override and measurement state: TX/RX override outputs, termination/equalization override values, RX DAC/calibration controls, ATB measurement muxes, VREG/REGREF selection, analog status, and loopback/measurement controls.
- Lane 2 ASIC interface state: override input fields, normal ASIC input/output fields, TX/RX request/ack/status pins, EQ cursor controls, CDR/VCO input fields, loopback controls, and adaptation interface signals.

Because these are field masks, incorrect constants can corrupt adjacent bits in the same hardware register even if the selected register offset is correct.

## Dependencies

- Direct includes of this header appear in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c` include the matching `nbio_6_1_offset.h`; consumers may rely on both generated offset and mask headers through shared include layers.
- The companion offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the register addresses for the same `DWC_E12MP_PHY_X4_NS_X4_3_*` names.
- The companion default header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` provides reset/default values for matching registers, including visible families such as lane 1 RX P-state registers and lane 2 ASIC override registers.
- Register access depends on AMDGPU NBIO, SMN, powerplay, and display helper code outside this chunk. This file supplies only symbolic field layout constants.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. A one-bit shift or mask error can write the wrong PHY field while still compiling cleanly.
- Every complete field normally has a matching `__SHIFT` and `_MASK` macro under the same register prefix. This chunk intentionally violates that local pattern at the boundaries because it starts after some lane 1 P2 shift/mask fields and ends before lane 2 `RX_STAT_MATCH_CTL0` masks.
- Register-comment anchors define logical grouping. Moving a macro across groups or changing the prefix would break token-pasting users and make generated headers disagree with offset/default headers.
- Reserved masks such as `RESERVED_15_*` and `NC*` fields are visible throughout the chunk. Consumers should avoid blindly writing reserved bits unless preserving a documented default or read-modify-write value.
- Lane 1 and lane 2 blocks are structurally similar. Copy/paste edits that keep a lane 1 prefix with a lane 2 offset, or vice versa, would compile but target the wrong PHY lane.
- Analog override enable fields are high-risk because they can force hardware away from ASIC-controlled behavior. Examples include TX/RX override enables, calibration mux overrides, DFE/termination/slicer overrides, and RX/TX power overrides.
- The macros use `0x...L` integer constants. Type and width assumptions are inherited from C preprocessor consumers; sign extension is unlikely for these 16-bit masks but generated suffix consistency should be preserved.
- This is not a standalone C fragment. It relies on the full header context, include guards, earlier register groups, later register groups, and companion generated files.

## Unresolved Cross-Chunk References

- Lines before 111333 contain the beginning of `LANE1_DIG_TX_PWRCTL_TX_PSTATE_P2`, including its register comment and earlier `__SHIFT` and low-bit mask macros.
- Lines after 113705 contain the remaining `LANE2_DIG_RX_STAT_MATCH_CTL0` definitions, including masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY`, plus the rest of lane 2 RX statistic groups and later lane/register families.
- Absolute register addresses for all visible field macros are outside this chunk in `nbio_6_1_offset.h`.
- Reset values and intended reserved-bit defaults are outside this chunk in `nbio_6_1_default.h`.
- The actual code paths that decide when to program these PHY fields are outside this generated header; this slice cannot determine policy for power transitions, calibration sequencing, BERT/stat collection, or analog override usage.
- The generator/source database for the NBIO 6.1 register map is not present here, so field meanings are inferred from generated names and grouping rather than validated against hardware documentation.


### chunk_30435c4b0492_0047 lines 113706-116078

# Chunk Research: chunk_30435c4b0492_0047

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 113706-116078

## Scope

This chunk is a generated-style C header section for AMD NBIO 6.1 DWC E12MP PHY X4 namespace register bit definitions. It contains only preprocessor macros: each register field is exposed as a `__SHIFT` macro and/or a `_MASK` macro. There are no functions, structs, enums, runtime branches, or executable statements in this range.

The chunk covers the end of lane 2 register definitions and the start/majority of lane 3 definitions under the `DWC_E12MP_PHY_X4_NS_X4_3` prefix:

- Tail of `LANE2_DIG_RX_STAT_MATCH_CTL0` masks only.
- Lane 2 RX statistics, digital analog override/status, and analog TX/RX control masks.
- Lane 3 digital ASIC override/input/output mirrors, TX/RX power control, VCO calibration, CDR/DPLL, adaptive equalization, RX statistics, digital analog override/status, and analog TX/RX controls.
- The chunk ends inside `LANE3_ANA_RX_PWR_CTRL1`, after only two shift definitions.

## APIs

The API surface is a set of C preprocessor constants consumed by AMDGPU register programming code. Macro names encode:

- Hardware block and instance: `DWC_E12MP_PHY_X4_NS_X4_3`.
- Lane: `LANE2` or `LANE3`.
- Register group: for example `DIG_RX_STAT`, `DIG_ASIC`, `DIG_TX_PWRCTL`, `DIG_RX_PWRCTL`, `DIG_RX_VCOCAL`, `DIG_RX_CDR`, `DIG_RX_ADPTCTL`, `DIG_ANA`, and `ANA`.
- Register name and field name: split by `__`.
- Macro kind: `__SHIFT` for bit offset and `_MASK` for bit mask.

Representative field families exposed here include:

- RX statistic match/control/counter fields: pattern match fields (`PTTRN_CR1A`, `PTTRN_CR1B`, masks, data masks), statistic counter enables, sample count completion, clock/control flags, and calibration comparator clock controls.
- Lane 2 and lane 3 digital analog override outputs: TX/RX analog enable, reset, clock, data-rate, termination, equalization, VCO, DAC, AFE, CTLE, scope, slicer, IQ phase/sense, calibration DAC, analog status, and signal-change enable masks.
- Lane 3 digital ASIC override and ASIC input/output mirrors: lane, TX, RX, EQ, CDR/VCO, and output status fields for data rate, detect, polarity, equalization, loopback, power, reset, beacon/LFPS, divider, serial, termination, and ready/status bits.
- Lane 3 power-state programming fields: `TX_PSTATE_P0/P0S/P1/P2`, `RX_PSTATE_P0/P0S/P1/P2`, TX/RX power-up timing registers, RX power-up control, and related enable/reset timing fields.
- Lane 3 VCO/CDR/DPLL fields: VCO calibration control/status/time, RX alignment mask, loopback BERT control/error, CDR control/status, DPLL frequency and bounds.
- Lane 3 RX adaptation/equalization fields: adaptation configuration registers, reset adaptation configuration, ATT/VGA/CTLE/DFE tap status, DFE VDAC offset registers, slicer controls, error slicer level, and DFE bypass offsets.
- Lane 3 analog TX/RX controls: TX measurement/override, power override, alternate bus and ATB controls, VBOOST, termination, IBOOST, clock override, miscellaneous TX controls, RX IQ skew ATB, DCC override, and the opening fields of RX power control.

No include guards or register address definitions are visible in this chunk; those are external to this line range.

## Control Flow

There is no runtime control flow. The only ordering is declarative:

1. Complete the visible tail of lane 2 RX statistic match and statistic-counter definitions.
2. Define lane 2 digital analog override/status register fields.
3. Define lane 2 analog TX/RX register fields through `ANA_RX_ATB_VREG`.
4. Define lane 3 digital ASIC override and ASIC mirror fields.
5. Define lane 3 TX/RX power-state and power-up timing fields.
6. Define lane 3 RX VCO calibration, CDR, DPLL, adaptation, and RX statistic fields.
7. Define lane 3 digital analog override/status fields.
8. Define lane 3 analog TX/RX fields, stopping inside `ANA_RX_PWR_CTRL1`.

Consumer code is expected to combine these constants with register reads/writes, usually by masking fields and shifting values into place. This chunk itself does not enforce access order, reset sequencing, or hardware timing.

## State

The macros describe hardware register bit state but store no software state. Most registers in the chunk appear to be 16-bit fields, with masks such as `0x0001L`, `0x00FEL`, `0x7FFFL`, `0x8000L`, and `0xFFFFL`.

Visible state categories include:

- Configuration state: data rates, equalization coefficients, power-state selections, VCO/CDR/DPLL settings, adaptation controls, and analog override values.
- Enable/override state: many fields pair a programmed value with an override-enable bit, such as TX/RX analog override, termination override, VBOOST override, word/MPLL clock override, DCC/AFE override, and adaptation reset controls.
- Status/readback state: RX statistic counters, sample-done bits, CDR/VCO status, analog status, ASIC output mirrors, BERT error fields, and ATT/VGA/CTLE/DFE status fields.
- Reserved bits: numerous `RESERVED_*` masks are included as named fields. Consumers should preserve or avoid writing reserved bits unless a hardware programming sequence explicitly requires otherwise.

## Dependencies

This chunk depends on surrounding generated register headers and driver code for meaning and use:

- Register address macros are not in this chunk. These mask/shift macros must be paired with address definitions elsewhere in the NBIO 6.1 register header set.
- Callers need common AMDGPU register access helpers and field macros from the wider driver tree, such as helpers that compose values with `MASK` and `SHIFT` constants.
- Hardware interpretation depends on the DWC E12MP PHY X4 register specification. The names expose intent but do not document reset values, read/write permissions, side effects, or required sequences.
- Lane 2 and lane 3 definitions are patterned copies. Correct use depends on matching the lane-specific mask/shift macro with the corresponding lane-specific register address.

## Risks

- Because the file is macro-only, type checking is absent. Passing an over-wide field value can silently spill bits unless the caller masks before shifting.
- Misusing lane 2 constants with lane 3 addresses, or vice versa, would compile cleanly while programming the wrong field layout if any lane-specific differences exist.
- Reserved-bit macros make reserved ranges easy to identify, but also make it easy for callers to accidentally write reserved bits if they build whole-register values directly.
- The repeated generated naming is prone to copy/paste mistakes in consumers; similar fields exist across lanes and across override/status mirror registers.
- The line range cuts through register groups at both boundaries, so a chunk-local reader cannot verify complete field coverage for the first and last registers.
- Many fields look like hardware control/status bits with possible side effects (`*_CLR`, reset, calibration, power-up, loopback, BERT, VCO/CDR/DPLL controls). The chunk does not state write-one-to-clear behavior, latch semantics, required delays, or safe sequencing.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_3_LANE2_DIG_RX_STAT_MATCH_CTL0` starts before line 113706. This chunk only includes masks for `PTTRN_MSK_CR1A_4_0`, `PTTRN_CR1A_4_0`, `DATA_MSK_19_16`, and `SCOPE_DLY`; the corresponding shift definitions and any earlier fields are in the previous chunk.
- The lane 2 material is a continuation of earlier lane 2 definitions. Any per-lane register address mapping, earlier lane 2 digital RX statistic definitions, and context for the partially visible first register are outside this chunk.
- `DWC_E12MP_PHY_X4_NS_X4_3_LANE3_ANA_RX_PWR_CTRL1` continues after line 116078. This chunk only shows `ovrd_acjt_en` and `acjt_en_reg` shift definitions; masks and additional fields are in the next chunk.
- Lane 3 analog RX definitions likely continue after this chunk with the remainder of `ANA_RX_PWR_CTRL1` and following RX analog registers, so analog RX coverage is incomplete here.
- The merged per-file interpretation should reconcile this chunk with adjacent chunks to confirm whether all lane 2/lane 3 register groups have complete `__SHIFT`/`_MASK` pairs and whether any fields intentionally lack one side of the pair.


### chunk_4c093ba77dbf_0048 lines 116079-118803

# Chunk Research: chunk_4c093ba77dbf_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 116079-118803

## Scope

This chunk is part of a generated AMD NBIO ASIC register shift/mask header. It contains preprocessor constants only: no functions, types, storage objects, or executable control flow are defined here. The visible macro namespace is for `DWC_E12MP_PHY_X4_NS_X4_3`, covering the tail of lane 3 analog RX power control fields followed by analog RX diagnostic/control registers and raw common digital memory windows.

The chunk contains 1,861 `#define` lines: 930 `__SHIFT` defines and 931 `_MASK` defines. The one-extra mask is caused by a chunk boundary that includes the `DATA__SHIFT` for `RAWCMN_DIG_MEM_CMN5_B2_R20` at line 118803, while its `DATA_MASK` appears in the next chunk.

## APIs And Exports

The exported API surface is the C preprocessor macro set consumed by driver code and register helper macros. Each named field normally has two constants:

- `<register>__<field>__SHIFT`: bit offset for the field within the register value.
- `<register>__<field>_MASK`: bit mask for extracting or composing that field.

Visible analog RX lane 3 register groups include:

- Tail of `LANE3_ANA_RX_PWR_CTRL1`: override and register bits for clock, LOS, and AFE enable, plus masks for ACJT, clock, LOS, AFE, and reserved upper bits.
- `LANE3_ANA_RX_ATB_REGREF`: ATB sample selection and regref override bits for slicer/scope/clock and calibration mux measurement.
- `LANE3_ANA_RX_CDR_AFE`: ATB RX measurement selector plus phase detector odd/even/fall/rise bits.
- `LANE3_ANA_RX_PWR_CTRL2`: DFE, deserializer, and loopback enable override/register bits.
- `LANE3_ANA_RX_MISC_OVRD`: word clock, LOS LFPS, and short-detect override/register bits.
- `LANE3_ANA_RX_CAL_MUXA` and `LANE3_ANA_RX_CAL_MUXB`: calibration mux selectors and override bits, including DFE tap enable control for mux B.
- `LANE3_ANA_RX_ATB_MEAS1` and `LANE3_ANA_RX_ATB_MEAS2`: ATB measurement mux and vreg/gain detector/vco observation bits.
- `LANE3_ANA_RX_TERM`: RX termination and IQ phase adjustment override bits.
- `LANE3_ANA_RX_SLC_CTRL`: odd/even slicer control fields.
- `LANE3_ANA_RX_ATB_VREG`: vreg/slicer/regref override and measurement bits.

Visible raw common digital memory groups expose a uniform `DATA` field:

- `RAWCMN_DIG_MEM_CMN2`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN3`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN4`: banks `B0`-`B7`, rows `R0`-`R31`.
- `RAWCMN_DIG_MEM_CMN5`: banks `B0`-`B1`, rows `R0`-`R31`, and bank `B2` rows `R0`-`R20` partially visible.

For each fully visible raw memory row, `DATA__SHIFT` is `0x0` and `DATA_MASK` is `0xFFFFL`, indicating the entire 16-bit register is data payload.

## Control Flow

There is no runtime control flow in this chunk. The effective compile-time flow is textual inclusion: consumers include this header, then use the generated macro names to form register writes, reads, masks, and field shifts. Ordering is only relevant for human/generated grouping and for avoiding duplicate macro names; there are no conditional compilation blocks in the requested range.

## State And Data Model

The state represented here is hardware register bit layout, not program state.

Analog RX lane 3 registers model small bitfields in 16-bit register words. The lower byte typically contains active control, override, or measurement selector fields. Many registers reserve bits `15:8` via `RESERVED_15_8_MASK 0xFF00L`, so consumers should avoid writing arbitrary values into those reserved bits unless the hardware programming sequence explicitly requires it.

Raw common digital memory entries model indexed memory-like registers. The naming pattern encodes memory region (`CMN2` through partial `CMN5`), bank (`B<n>`), and row (`R<n>`). Each entry is treated as a full-width 16-bit `DATA` register, so any higher-level addressing or sequencing is outside this chunk.

## Dependencies

This chunk depends on the surrounding generated header for:

- Register address macros or offset definitions that pair with these shift/mask macros.
- Earlier/later macros for the same generated namespace, especially the complete `LANE3_ANA_RX_PWR_CTRL1` definition and the continuation of `RAWCMN_DIG_MEM_CMN5`.
- Driver helper conventions that expect AMD register fields to be named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.

No external headers are included directly in this line range. The macros are standalone numeric constants, but meaningful use requires the rest of the ASIC register package and hardware programming code.

## Risks

The main risk is silent hardware misprogramming if any generated mask or shift is wrong. These macros are generally used in low-level register access paths where the compiler cannot validate that a field belongs to the intended register.

Boundary truncation is visible in this chunk. It starts after the first two `LANE3_ANA_RX_PWR_CTRL1` shift definitions and ends before the mask for `RAWCMN_DIG_MEM_CMN5_B2_R20`. Any merge or analysis that treats this chunk as standalone could report false incompleteness unless it reconciles adjacent chunks.

The raw memory definitions are highly repetitive. Manual edits would be error-prone, especially because all rows share identical field layout and differ only by bank/row name. This file should be treated as generated source; regeneration from the authoritative register database is safer than hand patching individual constants.

Reserved field masks such as `RESERVED_15_8_MASK` document occupied/reserved ranges, but they do not enforce safe writes. Consumers must still preserve or explicitly program reserved bits according to hardware guidance.

## Unresolved Cross-Chunk References

The `LANE3_ANA_RX_PWR_CTRL1` register begins in the previous chunk. Lines 116077-116078 contain `ovrd_acjt_en__SHIFT` and `acjt_en_reg__SHIFT`; this chunk begins at line 116079 with later shift fields and then the masks for the same register.

The `RAWCMN_DIG_MEM_CMN5_B2_R20` register continues in the next chunk. This chunk ends at `DATA__SHIFT` on line 118803; the matching `DATA_MASK 0xFFFFL` is on line 118804 outside the requested range.

`RAWCMN_DIG_MEM_CMN5` is only partially covered. Banks `B0` and `B1` are complete, bank `B2` is visible through row `R20` only, and later rows/banks must be resolved from subsequent chunks.

Register address definitions and any consumers that compose these masks into MMIO/indirect-register operations are outside this chunk, so exact call sites and runtime programming sequences remain unresolved.


### chunk_dcfa29e42ade_0049 lines 118804-121368

# Chunk Research: chunk_dcfa29e42ade_0049

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 118804-121368

## Scope

This chunk is generated-style C preprocessor metadata for the AMD NBIO 6.1 DWC E12MP PHY X4 namespace, specifically `DWC_E12MP_PHY_X4_NS_X4_3_*` register fields. It contains only macro definitions and register comment anchors: no C functions, structs, enums, storage, conditionals, loops, or inline helper logic.

The range starts mid-definition with the mask for `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMN_DIG_MEM_CMN5_B2_R20`; that register's `DATA__SHIFT` line is immediately before this chunk. It then covers the tail of common memory table `CMN5`, most of common memory table `CMN6`, common PLL/control override registers, all visible raw lane 0 PCS/FSM/AON/IRQ/PMA/TX/RX control field definitions, and the first part of raw lane 1 PCS/FSM/AON definitions. The chunk ends inside `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS`, after the mask for `FAST_RX_DFE_ADAPT`; the remaining `FAST_FLAGS` masks are in the next chunk.

Visible generated scale:

- 593 register comment anchors in the requested range.
- 1,972 `#define` lines in the requested range.
- 357 visible `RESERVED_*` shift/mask definitions.
- Most field masks are 16-bit values with an `L` suffix, matching the PHY register width style used throughout this section.

## APIs And Data Defined

The public interface is a flat macro namespace for register bitfields. Consumers include this header and use constants of the forms:

- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>_MASK`

No register addresses are defined here. The companion offset header for NBIO 6.1 is needed to map these field layouts to MMIO/register offsets.

The visible macro groups are:

- `RAWCMN_DIG_MEM_CMN5_B2_R20` through `RAWCMN_DIG_MEM_CMN5_B7_R31`, with the first register partial. These are common digital memory table entries, each exposing one full-width `DATA` field with mask `0xFFFFL`.
- `RAWCMN_DIG_MEM_CMN6_B0_R0` through `RAWCMN_DIG_MEM_CMN6_B6_R31`. These continue the same 16-bit memory table pattern and stop before `CMN6_B7`, which is outside the chunk.
- `RAWCMN_DIG_CMN_CTL`, exposing `PHY_FUNC_RST`.
- `RAWCMN_DIG_MPLLA_*` and `RAWCMN_DIG_MPLLB_*` override inputs for bandwidth and spread-spectrum control/enable. These define value fields, enable bits, SSC range, fractional-N control, SSC clock select, and override enable bits.
- `RAWLANE0_DIG_PCS_XF_*`, covering TX and RX PCS crossbar override, live PCS input, override output, PCS output, RX adaptation acknowledge/FOM, directed TX pre/main/post controls, and lane number.
- `RAWLANE0_DIG_FSM_*`, covering FSM command override, current memory address monitor, status monitor, individual fast-mode flags for RX/TX calibration and power-up stages, and common calibration status.
- `RAWLANE0_DIG_AON_*`, covering always-on analog/DFE calibration offsets, phase adjustment, data/bypass/error VDAC offsets, IQ phase adjustment, MPLL coarse tune, RTUNE values, power-up/adaptation completion, fast flags, DFE tap adaptation values, slicer control, lane common calibration status, and adaptation control registers `ADPT_CTL_0..7`.
- `RAWLANE0_DIG_IRQ_CTL_*`, covering reset-return request, RX reset/request/rate/pstate/adaptation IRQ status registers, matching clear registers, and an aggregate IRQ mask register.
- `RAWLANE0_DIG_PMA_XF_*`, covering lane/supervisor override inputs/outputs, TX/RX request/reset override outputs, PMA acknowledge inputs, and lane RTUNE request.
- `RAWLANE0_DIG_TX_CTL_*` and `RAWLANE0_DIG_RX_CTL_*`, covering TX wait timing, RXDET permission per P-state, TX clock enable/selection, RX FSM enable/rate-change behavior, LOS masking delay, RX data enable override timing, and continuous offcan/adaptation status.
- `RAWLANE1_DIG_PCS_XF_*`, a second-lane repeat of the same PCS TX/RX interface and adaptation macros visible for lane 0.
- `RAWLANE1_DIG_FSM_*`, a second-lane repeat of FSM override, status, fast-mode single-bit registers, and common calibration status.
- `RAWLANE1_DIG_AON_*`, beginning the second-lane always-on calibration/adaptation block through the early masks of `FAST_FLAGS`.

## Control Flow

There is no executable control flow in this chunk. The generated declaration order is the only sequence:

1. A `//DWC_E12MP_PHY_X4_NS_X4_3_*` comment names a register.
2. One or more `__SHIFT` macros define bit positions.
3. Matching `_MASK` macros define bit masks.
4. The next register comment starts the next group.

The implied runtime flow is external to this file: driver code reads or writes a PHY register using an address macro from a companion header, then uses these masks and shifts to extract, test, compose, or update individual fields. The override registers imply a common hardware-control pattern: software writes a value field and an accompanying enable bit such as `OVRD_EN`, `*_OVRD_EN`, `LANE_OVRD_EN`, `SUP_STATE_OVRD_EN`, or `*_CTL_OVRD_EN` to take control from firmware/hardware state machines. This header does not implement that sequencing or enforce safe ordering.

The lane FSM groups imply another external flow: software may monitor `STATE`, `CMD_RDY`, ALU flags, wait counters, and mask-disabled bits, and may request a jump/start through `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, and `FSM_OVRD_EN`. The chunk only names those fields.

IRQ groups imply a status/clear/mask flow for RX-related events. The field naming separates status registers such as `RX_RESET_IRQ`, clear registers such as `RX_RESET_IRQ_CLR`, and the aggregate `IRQ_MASK`; the actual interrupt handling policy is outside this range.

## State Semantics

The macros describe hardware-visible PHY state, not software-owned data structures.

- Common memory table registers (`RAWCMN_DIG_MEM_CMN5/CMN6`) expose opaque 16-bit `DATA` entries. Their meaning likely depends on the PHY microcode/register database, not on this header.
- `PHY_FUNC_RST` is a common reset bit for the PHY functional logic. Its reserved upper bits must be treated according to the hardware access contract.
- MPLLA/MPLLB bandwidth and SSC override fields can force PLL bandwidth, spread-spectrum range, fractional-N control, SSC clock select, and SSC enable behavior. The visible value-plus-enable pattern indicates software can override normal PLL control when the enable bit is asserted.
- PCS TX/RX fields model lane link-control state: reset, request, detect-RX request/result, acknowledge, P-state, low-power detect, width, rate, MPLL selection/enable, master MPLL state, VBoost, IBoost, RX VCO load/low-frequency values, LOS threshold, reference load, adaptation request/continue, and offcan continue.
- FSM fields model internal microcontroller/state-machine control and observation: jump address, command start, override enable, memory address monitor, state, command-ready, ALU overflow/result, wait-count status, and read/write mask-disabled status.
- Fast-mode fields represent shortcut or cached calibration behavior for RX startup, RX adaptation, AFE/DFE/bypass/reference-level/IQ calibration, supervisor handling, TX common mode, TX RX detect, RX power-up, RX VCO wait, and RX VCO calibration.
- AON calibration fields hold analog and DFE trim/adaptation state: AFE ATT/CTLE/VGA IDAC offsets, summer/phase/data/bypass/error VDAC/IDAC offsets for even/odd paths, phase adjustment maps, IQ phase adjustment, MPLL coarse tune values, RTUNE RX/TX values, adaptation outputs for ATT/VGA/CTLE/DFE taps, slicer control, common-calibration status, and adaptation control knobs.
- PMA crossbar fields model PMA-side lane and supervisor control: MPLLA/MPLLB enables/states, RTUNE acknowledge/request, TX/RX request/reset override values, override enables, and PMA ACK inputs.
- TX/RX control fields expose timing and policy knobs: MPLL-off wait time, whether RXDET is allowed in P0/P0S/P1/P2, TX clock enable/selection, RX control FSM enable, rate-change-in-P1 behavior, LOS mask counts, data enable override counts, internal reference tracking counts, and continuous adaptation/offcan enable status.

## Dependencies

- The matching NBIO 6.1 offset header supplies register addresses. This chunk provides only field layout.
- The matching default/reset header, if present for this generated register family, is needed for reset values. No reset/default values are visible here.
- Runtime consumers are expected to be AMDGPU/NBIO/PHY register access code that combines these macros with generated register offsets and low-level MMIO or indirect register helpers.
- Correct interpretation depends on the Synopsys DWC E12MP PHY register specification or AMD generated register database for access permissions, legal encodings, reset behavior, sticky bits, write-one-to-clear bits, self-clearing bits, and side effects.
- The `L` suffix makes masks long integer constants. That is normal in these AMD generated headers, but consumers should still cast or use helper macros consistently when composing wider register values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask still compiles but can read or modify the wrong hardware bit.
- Shift/mask pairs must stay synchronized. For example, fields shifted by `0xb`, `0xc`, `0xd`, or `0xf` must have masks covering the same bit positions.
- Many registers use value-plus-enable override pairs. Setting a value without its enable may do nothing; setting an enable with an unintended value can force PHY state away from normal hardware or firmware control.
- Reset, request, rate, width, P-state, MPLL, VCO, RX adaptation, and calibration fields can affect link bring-up and training. Bulk writes or stale cached values are risky unless the caller preserves unrelated and reserved bits.
- The common memory table entries are opaque full-width `DATA` registers. Without the corresponding table semantics, consumers cannot infer whether a write changes firmware data, calibration tables, or hardware sequencer behavior.
- IRQ status, clear, and mask registers have similar names. Confusing a clear macro with a status macro, or masking the wrong bit, can lose or hide RX events.
- Repeated lane 0 and lane 1 layouts should remain structurally consistent. Generator drift in one lane would not be caught by type checking because each macro name is distinct.
- Reserved masks cover large portions of many registers. The header names reserved bit ranges but does not specify whether writes must preserve reset values, write zero, or avoid touching them.
- The range has incomplete edge definitions, so it is not a standalone complete inventory for `RAWCMN_DIG_MEM_CMN5_B2_R20` or `RAWLANE1_DIG_AON_FAST_FLAGS`.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMN_DIG_MEM_CMN5_B2_R20__DATA__SHIFT` is immediately before this range; only its `DATA_MASK` is visible here.
- Earlier `CMN5` memory entries before `B2_R20` are outside this chunk, so the merged report must recover the full start of `CMN5`.
- Later `CMN6` entries after `B6_R31`, including any `CMN6_B7` entries, are outside this chunk.
- The masks for `RAWLANE1_DIG_AON_FAST_FLAGS__FAST_SUP`, `FAST_TX_CMN_MODE`, `FAST_TX_RXDET`, `FAST_RX_PWRUP`, `FAST_RX_VCO_WAIT`, `FAST_RX_VCO_CAL`, and `RESERVED_15_15` appear after line 121368 and are therefore unresolved here.
- The continuation of lane 1 AON fields after `FAST_FLAGS`, plus lane 1 IRQ/PMA/TX/RX control fields if present, are outside this chunk.
- Register offsets, default values, include guards, file-level generation metadata, legal field encodings, and driver call sites are outside this requested line range.


### chunk_8d7b271244ac_0050 lines 121369-123770

# Chunk Research: chunk_8d7b271244ac_0050

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 121369-123770

## Scope

This chunk is a generated shift/mask slice for AMD NBIO 6.1 `DWC_E12MP_PHY_X4_NS_X4_3` PHY registers. It contains only preprocessor `#define` constants and register-name comments. There are no functions, structs, enums, inline helpers, branches, loops, or executable statements.

The range starts inside `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS`: line 121369 is the `FAST_SUP_MASK` field after the shifts and earlier fast-flag masks were already defined in the previous chunk. It then covers the tail of `RAWLANE1`, all visible `RAWLANE2`, most of `RAWLANE3`, and the beginning of `SUPX` common/supervisor MPLL programming. It ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0` after the `FREQ_0_OVRD__SHIFT`; the masks for that register continue on the next lines outside the chunk.

Within the requested range there are 2,071 visible `#define` lines and 331 visible register-comment lines. The constants use the generated AMD convention:

- `REGISTER__FIELD__SHIFT` gives a bitfield start position.
- `REGISTER__FIELD_MASK` gives the corresponding bit mask, usually as a 16-bit hex value with an `L` suffix.
- `RESERVED_*` fields document unused bit regions that consumers should generally preserve during read-modify-write operations.

## APIs And Data Defined

The public API surface is a set of C preprocessor symbols for bitfield encoding and decoding. These symbols are meant to be consumed with the matching NBIO offset/default/SMN headers and AMD register access helpers through literal names or token-pasting macros.

Major visible register families include:

- `RAWLANE1_DIG_AON_*` tail fields: fast status masks, DFE tap adaptation values, even/odd slicer controls, lane common-calibration status, adaptation control words `ADPT_CTL_0` through `ADPT_CTL_7`, RX IRQ request/status/clear/mask fields, PMA lane/supervisor/TX/RX override handshakes, TX/RX control FSM fields, LOS mask timing, and adaptation/off-cancellation continuous status.
- `RAWLANE2_DIG_PCS_XF_*`: PCS-to-PMA TX/RX override inputs, PCS input/output status, RX VCO load/low-frequency override, RX loss threshold/reference load/adaptation continuous override fields, RX equalizer/DFE/CTLE fields, RX adaptation acknowledgement/FOM, TX pre/main/post direction fields, and lane number.
- `RAWLANE2_DIG_FSM_*`: FSM jump/override control, memory-address monitor, FSM status monitor, individual fast-path flags for RX startup/adaptation/calibration, fast supervisor/TX/RX operations, and common-calibration status.
- `RAWLANE2_DIG_AON_*`: AFE/DFE IDAC/VDAC offset fields, phase-adjust fields, MPLLA/MPLLB coarse tune values, RX/TX RTUNE values, initial power-up done, RX adaptation values for ATT/VGA/CTLE/DFE taps, adaptation done, fast flags, slicer controls, lane calibration status, generic adaptation control words, IRQ control, PMA override handshakes, and TX/RX control timing/status fields.
- `RAWLANE3_DIG_PCS_XF_*`, `RAWLANE3_DIG_FSM_*`, and `RAWLANE3_DIG_AON_*`: the same repeated per-lane PCS, FSM, AON, IRQ, PMA override, TX control, and RX control patterns for raw lane 3.
- `SUPX_DIG_*` beginning fields: IDCODE low/high, JTAG lane select, bitbang control, SRAM bypass/checksum/done/start address controls, APB error/configuration/protection, raw/firmware version fields, MCU chip-selection and bank controls, boot bypass/SRAM power-gate controls, raw-lane enable and calibration/RTUNE status, context restore/request/status, PMA calibration bank controls, AON fast flag and FSM enable/valid/status fields, APB timeout, restore-status metadata, SRAM powerup and PG/boot selection controls, supervisor override, and MPLLA/MPLLB power-control, calibration, timing, coarse-tune, and spread-spectrum control fields.

Many registers are paired value/enable or request/acknowledge definitions. Examples include `*_OVRD_VAL` with `*_OVRD_EN`, `*_REQ` with `*_ACK`, `*_IRQ` with `*_IRQ_CLR`, and MPLL calibration/status fields such as `EXT_CAL_DONE`, `MPLL_CAL_RDY`, `MPLL_RST`, and `MPLL_ANA_EN`.

## Control Flow

There is no direct runtime control flow in this chunk. It contributes compile-time constants used by other NBIO/amdgpu code when constructing MMIO or SMN register accesses.

The implied consumer flow is:

1. A driver source includes `nbio_6_1_offset.h`, `nbio_6_1_sh_mask.h`, and sometimes `nbio_6_1_default.h` or `nbio_6_1_smn.h`.
2. Driver register helpers select an NBIO register by offset and use these `*_SHIFT` and `*_MASK` macros to pack, extract, or preserve fields.
3. Read-modify-write consumers combine masks with live register values so reserved bits and unrelated lane fields are not damaged.
4. Hardware state changes happen in the NBIO/PHY block, not in this header.

The chunk therefore influences behavior indirectly. Incorrect numeric values or wrong symbol usage can still compile while causing consumers to write the wrong lane, override enable, calibration control, PLL timing field, or reserved bit.

## State And Data Effects

The chunk itself has no mutable software state. It describes hardware state fields for lane-level PHY and supervisor/common registers.

Visible hardware state categories include:

- Per-lane RX adaptation and calibration state: ATT/VGA/CTLE/DFE values, DFE taps, slicer controls, IQ/phase adjustments, adaptation done/ack/FOM, off-cancellation and adaptation continuous status.
- Per-lane PCS/PMA handshake state: TX/RX reset/request/ack bits, rate/width/pstate/LPD fields, MPLL select/enables, CDR/VCO load and low-frequency indicators, TX detect result, PMA lane override and supervisor state.
- Per-lane IRQ state: RX reset/request/rate/pstate/adaptation request/adaptation disable IRQ indicators, clear bits, and mask bits.
- Per-lane FSM state: FSM override and jump controls, memory-address monitor, status bits for command-ready, ALU overflow, zero result, wait-counter zero, and read/write-mask disable status.
- Supervisor/common state: JTAG and bitbang selection, APB error/protection/configuration, firmware/raw version metadata, MCU/SRAM boot and power-gate controls, raw-lane enables, restore/context status, AON fast flags, common calibration and RTUNE status, APB timeout, and SRAM powerup metadata.
- MPLLA/MPLLB state: power-control calibration, external calibration, override selection, clock enables, fast power/lock controls, FSM/status bits, stabilization and power timing thresholds, coarse tune, skip-cal coarse tune, and spread-spectrum phase/frequency controls.

Read/write permissions, reset values, side effects, and sequencing requirements are not encoded in this chunk. Field names imply likely status-only fields for names ending in `_STATUS`, `_STAT`, `_DONE`, `_ACK`, `_OUT`, `*_MON`, or version/idcode names, while `*_CTL`, `*_OVRD`, `*_REQ`, `*_CLR`, timing-threshold, calibration, and enable fields are likely control fields. That classification is inferential and requires driver use or hardware documentation for confirmation.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h` provides the matching register offsets; this chunk provides field layout only.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h` likely provides reset/default values for the same register block.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_smn.h` provides SMN addressing symbols for NBIO 6.1.
- Direct includes of `nbio_6_1_sh_mask.h` are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- Actual register access depends on AMDGPU/NBIO MMIO or SMN helper macros outside this header.
- The values appear generated from an ASIC register database. The generator or hardware register specification is the authority for exact bit positions and reserved ranges, not this chunk by itself.

## Risks And Invariants

- Numeric fidelity is the core invariant. These packed 16-bit masks and shifts often share one register among many fields, so a one-bit error can corrupt adjacent controls.
- Lane identity must be preserved. This chunk contains repeated `RAWLANE1`, `RAWLANE2`, and `RAWLANE3` symbols with very similar field layouts; using the wrong lane macro can compile cleanly and program the wrong physical lane.
- Value and enable fields must be paired correctly. Many overrides have both `*_OVRD_VAL` and `*_OVRD_EN`; writing only the value may have no effect, while enabling the wrong value may force an unsafe PHY state.
- IRQ status and clear fields are separate. The similarly named `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` macros should not be interchanged.
- Reserved masks should be treated as layout documentation. Consumers should preserve reserved bits unless a hardware programming guide says otherwise.
- Supervisor and lane fields live in the same generated header but have different scopes. `SUPX_DIG_*` common/MPLL fields should not be treated as per-lane fields.
- Naming is generated and exact. Case-sensitive fields such as `SUPX_DIG_IDCODE_LO__data__SHIFT` use lowercase `data`, and very long MPLL timing names encode multiple subfields in a single register. Renaming or normalizing these symbols would break consumers.
- This chunk starts and ends mid-register definition, so chunk-local completeness checks will falsely report missing shift/mask pairs unless neighboring chunks are included.

## Unresolved Cross-Chunk References

- The beginning of `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANE1_DIG_AON_FAST_FLAGS` is before line 121369. The register comment, all `*_SHIFT` fields, and the earlier fast-flag masks through `FAST_RX_DFE_ADAPT_MASK` are in the previous chunk.
- The start of the `RAWLANE1` AON group is outside this range; earlier `RAWLANE1` PCS/FSM/AON definitions are needed to understand the complete lane-1 layout.
- The chunk ends inside `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0`. Lines 123771-123774 define the reserved shift and masks for that register, and later lines continue with `MPLLB_SSC_SS_FREQ_1` and analog MPLL fields.
- Later chunks are needed for the remainder of `SUPX_ANA_*` and any following NBIO 6.1 PHY/register families.
- Absolute register addresses, base indices, reset values, and SMN/MMIO routing require `nbio_6_1_offset.h`, `nbio_6_1_default.h`, `nbio_6_1_smn.h`, and the consuming driver code.
- Hardware access permissions and required programming sequences for lane power, PLL calibration, RTUNE, AON SRAM, and IRQ handling are not available from this mask header alone.


### chunk_936737be7085_0051 lines 123771-126192

# Chunk Research: chunk_936737be7085_0051

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 123771-126192

## Scope

This chunk is a generated AMD NBIO 6.1 register shift/mask header slice for `DWC_E12MP_PHY_X4_NS_X4_3` PHY register fields. It contains only C preprocessor constants and register comment markers. There are no functions, structs, typedefs, enums, inline helpers, storage objects, conditional blocks, or executable statements in this requested range.

The visible range contains 2,109 `#define` lines: 1,054 `__SHIFT` constants and 1,055 `_MASK` constants. It also contains 313 register comment markers. The chunk starts in the middle of `SUPX_DIG_MPLLB_SSC_SS_FREQ_0` with trailing masks only, and ends in the middle of `RAWCMNX_DIG_MEM_CMN2_B3_R28` with only the `__DATA__SHIFT` visible.

## APIs And Macro Surface

The exported API is the generated macro naming convention:

- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>__SHIFT`: least-significant bit offset for a field.
- `DWC_E12MP_PHY_X4_NS_X4_3_<REGISTER>__<FIELD>_MASK`: bit mask for the field value in the register.
- Register comments such as `//DWC_E12MP_PHY_X4_NS_X4_3_LANEX_DIG_RX_CDR_CDR_CTL_0` group the following field macros by hardware register.

Major register families visible in this chunk:

- `SUPX_DIG_MPLLB_SSC_SS_FREQ_0/1`: tail of MPLLB spread-spectrum frequency fields, including `FREQ_CNT_INIT`, `FREQ_PK`, override bits, and reserved masks.
- `SUPX_ANA_MPLLA_*` and `SUPX_ANA_MPLLB_*`: supervisor analog MPLL A/B miscellaneous controls, override controls, and ATB measurement/override selectors. Fields include enable/calibration/reset override pairs, feedback clock enable, VREG measurement/override bits, amplitude/fine forcing, and ATB selection.
- `SUPX_ANA_RTUNE_*`, `SUPX_ANA_SWITCH_*`, `SUPX_ANA_BG`, and `SUPX_DIG_RTUNE_*`: RTUNE control/status, analog switch measurement controls, bandgap-related fields, and set/status values for RX, TXDN, and TXUP termination tuning.
- `LANEX_DIG_ASIC_*`: lane ASIC override inputs, ASIC input mirrors, and output/status maps for lane loopback, TX/RX reset/data/requests, P-state/rate/width, MPLLB selection, detect-RX request/result, TX cursor overrides, RX CDR/VCO load values, RX EQ fields, ACK/LOS/valid/adaptation status, and enable/override bits.
- `LANEX_DIG_TX_PWRCTL_*` and `LANEX_DIG_TX_LBERT_CTL`: TX power-state register maps for P0, P0S, P1, and P2, TX power-up timing registers, RX-detect/reset/serial-enable timing, FIFO bypass, and TX LBERT mode/pattern/error-trigger controls.
- `LANEX_DIG_RX_PWRCTL_*`, `LANEX_DIG_RX_VCOCAL_*`, `LANEX_DIG_RX_LBERT_*`, `LANEX_DIG_RX_CDR_*`, and `LANEX_DIG_RX_DPLL_*`: RX power-state maps for P0/P0S/P1/P2, RX power-up timing/control, VCO calibration controls/status/timing, LBERT control/error fields, CDR control/status, DPLL frequency, and DPLL frequency bounds.
- `LANEX_DIG_RX_ADPTCTL_*`: RX adaptation configuration/status fields for ATT, VGA, CTLE, DFE taps, DFE VDAC offsets, slicer controls, error/bypass offsets, reset-adaptation controls, and adaptation enable/disable knobs.
- `LANEX_DIG_RX_STAT_*`: RX statistic and pattern matching controls, sample/load values, data masks, statistic counter enable/configuration, statistic counters 0-6, calibration comparator clock control, and extended match/stat control fields.
- `LANEX_DIG_ANA_*`: digital-to-analog override output maps for TX, TX termination, TX EQ, RX control/power/VCO, RX calibration, DAC control, AFE/CTLE/scope/slicer/IQ controls, analog signal-change enables, phase-adjust clocking, and analog status registers.
- `LANEX_ANA_*`: lane analog TX/RX measurement, override, ATB, VBOOST, termination-code, IBOOST, clock, miscellaneous, DCC, power, CDR/AFE, calibration mux, RX termination, slicer, and VREG controls.
- `RAWCMNX_DIG_MEM_CMN2_B<bank>_R<index>`: raw common memory windows with 16-bit `DATA` fields. This chunk covers all of banks B0, B1, and B2 R0-R31, plus B3 R0-R28 beginning at the end of the requested range.

Most registers are 16-bit maps. Many fields use full-width `0xFFFFL` `DATA` or value masks, while others split the 16-bit word into single-bit enables, paired value/override-enable bits, multi-bit tuning codes, timing counters, status fields, and reserved ranges.

## Control Flow

There is no runtime control flow. The range has no branches, loops, calls, register reads/writes, locking, or sequencing code.

The only ordering is generated register-map order:

1. Finish the previous MPLLB SSC frequency register.
2. Define supervisor MPLLA/MPLLB analog override and ATB fields.
3. Define supervisor RTUNE, analog switch, and bandgap/tuning fields.
4. Define lane digital ASIC override/input/output surfaces.
5. Define lane TX and RX power, calibration, CDR/DPLL, adaptation, LBERT, and statistic fields.
6. Define lane digital analog-interface fields and lane analog TX/RX control/measurement fields.
7. Define raw common memory bank data registers.

Any real programming sequence, polling loop, reset timing, read-modify-write behavior, write-one-to-clear behavior, or access arbitration is external to this header.

## State And Hardware Semantics

This chunk defines symbolic views of hardware register state, not software state. It has no direct data effects until included by code that combines the masks and shifts with register offsets and MMIO or indirect-register access helpers.

State categories visible in this range include:

- PLL and spread-spectrum state: MPLLB SSC frequency fields, MPLLA/MPLLB enable/calibrate/reset overrides, feedback clock enable, VCO/VREG measurement selectors, and ATB controls.
- RTUNE and termination state: RX/TXDN/TXUP set values and observed status, analog switch power/misc measurement controls, TX/RX termination-code overrides, and lane analog termination control fields.
- Lane ASIC state: TX/RX request/acknowledge handshakes, reset/data-enable/low-power/invert controls, P-state, rate, width, MPLLB selection, detect-RX signaling, loopback, CDR tracking/SSC, LOS thresholds, termination, and adaptation enable state.
- TX lane state: per-P-state analog/digital enable bits, TX power-up timings, RX-detect timings, serial enable/reset timings, LBERT pattern mode, TX EQ cursor override values, VBOOST, IBOOST, termination codes, DCC, and analog TX status/control fields.
- RX lane state: per-P-state LOS/AFE/clock/deserializer/CDR/VCO calibration enables, RX power-up timing and control, VCO calibration controls/status, CDR controls/status, DPLL frequency/bounds, LBERT error counters, adaptation/equalization settings, DFE/CTLE/VGA/ATT status, slicer controls, and statistic counters.
- Raw common memory state: `RAWCMNX_DIG_MEM_CMN2_B*` exposes opaque 16-bit data slots whose semantics are not visible from the field names alone.

## Dependencies

Visible and inferred dependencies:

- These macros depend on companion register offset/base-address definitions elsewhere in the AMDGPU ASIC register headers. This `_sh_mask.h` slice supplies field positions and masks, not actual register addresses.
- Downstream AMDGPU/NBIO code is expected to use these names with generated register access helpers or manual read-modify-write operations.
- The register prefix `DWC_E12MP_PHY_X4_NS_X4_3` and the `SUPX`, `LANEX`, and `RAWCMNX` namespaces imply an external hardware register database/generator. This chunk does not define reset values, legal encodings, access permissions, sticky semantics, side effects, or timing requirements.
- Correct use of the `RAWCMNX_DIG_MEM_CMN2_B*` data registers likely depends on an indirect memory/register window protocol outside this chunk.
- Correct lane programming depends on adjacent chunks for other lanes, common/supervisor register groups, and address-block definitions.

## Risks And Invariants

- Boundary risk: the chunk starts at line 123771 with only trailing `_MASK` definitions for `DWC_E12MP_PHY_X4_NS_X4_3_SUPX_DIG_MPLLB_SSC_SS_FREQ_0`; its register marker and matching `__SHIFT` definitions are before the requested range.
- Boundary risk: the chunk ends at line 126192 with `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28__DATA__SHIFT`; the matching `DATA_MASK` is expected immediately after this range.
- Reserved fields are exposed as normal macros. Callers should preserve reserved bits unless the hardware programming guide explicitly requires fixed writes.
- Override registers frequently pair a value bit or value field with a separate `EN`, `OVRD_EN`, or `ovrd_*` bit. Setting only one half of a pair can silently leave hardware in normal mode or force stale values.
- Repeated MPLLA/MPLLB, TX/RX, ASIC/OVRD/ANA, and memory-bank naming patterns are easy to misuse. A wrong but plausible macro can compile while targeting the wrong field family.
- Multi-bit fields such as P-state, rate, width, tuning codes, DFE taps, CDR/VCO values, timing counters, cursor values, and raw memory data are not range-checked by the preprocessor macros.
- Full-width `DATA_MASK 0xFFFFL` and opaque `DATA` registers provide no semantic constraints in this header. Consumers must know valid values from hardware documentation or generated programming tables.
- Generated spelling is part of the API. Names such as `TXDN`, `TXUP`, `RTUNE`, `LANEX`, `SUPX`, and lower-case field fragments like `ovrd_*` should not be normalized in consumers unless all generated headers and offsets are updated together.

## Unresolved Cross-Chunk References

- Previous chunk should contain the start of `SUPX_DIG_MPLLB_SSC_SS_FREQ_0`, including its register comment and `__SHIFT` constants.
- Previous chunks likely contain earlier `SUPX_DIG_MPLLB_*` power, calibration, tuning, and SSC fields needed to understand the complete MPLLB supervisor block.
- Next chunk should complete `RAWCMNX_DIG_MEM_CMN2_B3_R28` with its `DATA_MASK`, continue B3 R29-R31, and likely continue into later raw common memory banks such as B4.
- Other chunks are required for register offsets, base-address macros, include guards, generator provenance, other lane/common PHY instances, reset/default values, access permissions, and actual NBIO register access sequences.


### chunk_6930b5528f6c_0052 lines 126193-128935

# Chunk Research: chunk_6930b5528f6c_0052

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 126193-128935

## Scope

This chunk is a generated AMD NBIO 6.1 register bitfield header section for `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_*` registers. It contains preprocessor macros only: no functions, structs, enums, executable statements, or include directives are introduced inside the range.

The visible register family spans:

- Boundary tail of `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28`: only `DATA_MASK` is in this chunk; the matching comment and `DATA__SHIFT` are immediately before the range.
- Complete register entries from `CMN2_B3_R29` through `CMN6_B0_R14`.
- Full banks covered inside the chunk include `CMN2_B4` through `CMN2_B7`, all `CMN3_B0` through `CMN5_B7`, and the start of `CMN6_B0`.

Each complete register entry follows the same generated pattern:

- A comment naming the register, for example `//DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN4_B2_R17`.
- A `__DATA__SHIFT` macro set to `0x0`.
- A `__DATA_MASK` macro set to `0xFFFFL`.

## APIs and Macro Contract

The exported interface is a dense set of C preprocessor constants. For every complete register in this range, consumers can use:

- `<REGISTER>__DATA__SHIFT` to identify the least-significant bit of the `DATA` field.
- `<REGISTER>__DATA_MASK` to isolate or compose the 16-bit `DATA` field.

The field contract is uniform: `DATA` occupies bits 15:0 for every complete entry in this chunk. The `0xFFFFL` suffix makes the mask a long integer constant, matching the style of the surrounding generated AMD register headers.

This file supplies only shift/mask metadata. It is paired with sibling generated headers for the same NBIO generation:

- `nbio_6_1_offset.h` / `nbio_6_1_smn.h` for register addresses or SMN identifiers.
- `nbio_6_1_default.h` for reset/default values.

The AMD driver code includes this header through NBIO and Vega aggregation paths, including `drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h`. No direct in-tree use of the specific `RAWCMNX_DIG_MEM` symbols in this chunk was visible from a targeted search; they appear to be generated register metadata available for low-level access paths or future/manual diagnostics.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header expands constants at compile time only. Any read-modify-write behavior, polling, programming sequence, or hardware side effect is external to this chunk and would occur in code that combines these masks/shifts with register addresses from the offset/SMN headers.

## State and Data Model

The chunk models a contiguous generated register-memory naming grid:

- Common-memory groups: partial `CMN2`, all `CMN3`, all `CMN4`, all visible `CMN5`, and start of `CMN6`.
- Banks: `B0` through `B7` depending on the common-memory group.
- Rows/register indices: mostly `R0` through `R31`; the line range boundaries cut into `CMN2_B3_R28` at the start and stop at `CMN6_B0_R14` at the end.

The state represented by these macros is hardware register bit layout, not software-owned mutable state. Every visible `DATA` field is a 16-bit payload at shift zero, so software state derived from these macros is expected to be masked before writes and shifted after reads by generic register helper code.

## Dependencies

This chunk depends on the surrounding generated register set for complete usefulness:

- The starting `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28__DATA_MASK` line depends on the previous chunk for the corresponding register comment and `__DATA__SHIFT`.
- Register address/default metadata for these names lives outside this file, especially `nbio_6_1_default.h` for `smn..._DEFAULT` values and the NBIO offset/SMN headers for addressability.
- Consumers depend on standard AMDGPU register helper conventions such as `RREG32*`, `WREG32*`, `SOC15_REG_OFFSET`, and manual mask/shift composition, but those helpers are not referenced directly in this macro-only slice.

## Risks

- Because this is generated hardware metadata, accidental manual edits can silently corrupt register programming by changing field width or shift while still compiling cleanly.
- The chunk boundaries split register entries. A per-chunk analysis that treats this range as standalone would miss that `CMN2_B3_R28__DATA_MASK` is only half of an entry and that `CMN6_B0_R15` continues immediately after the range.
- The repeated names are long and differ only by `CMN`, `B`, and `R` indices; copy/paste or generator errors would be hard to detect by normal compiler diagnostics unless a consumer references the missing or incorrect macro.
- The uniform `0xFFFFL` mask suggests 16-bit fields, while underlying register storage and access helpers are generally 32-bit. Callers must preserve unrelated upper bits when doing writes unless hardware semantics say otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: completes the `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28` entry by providing its comment and `__DATA__SHIFT`.
- Next chunk: continues from `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R15` after this range.
- Other file chunks for `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, and `nbio_6_1_default.h` are needed to map these field macros to concrete addresses and reset values.


### chunk_7608fcfd2dcd_0053 lines 128936-131465

# Chunk Research: chunk_7608fcfd2dcd_0053

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 128936-131465

## Scope

This chunk is part of the generated AMD NBIO 6.1 ASIC register shift/mask header. It exports preprocessor constants for several register families: the tail of a DWC E12MP PHY X4_3 common-memory block, lane PCS/FSM/AON/IRQ/PMA/TX/RX control registers for the same PHY instance, KPFIFO3 and KPNP3 LCU/DXIO-facing registers, and NBIF PF/VF decode registers for virtual functions VF0 through the first part of VF4.

The chunk contains 2,023 `#define` entries: 1,014 `__SHIFT` constants and 1,009 `_MASK` constants. It starts at `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R15` and ends mid-register in `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`; the remaining masks for that VF4 mailbox register are in the next chunk.

## APIs And Exports

The public surface is macro-only. There are no functions, structs, enums, executable statements, or static data definitions in this range. Consumers use the generated constants as field metadata:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a register field.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for the same field.

Major exported groups:

- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B*_R*`: common PHY memory data registers, covering `B0_R15` through `B6_R31`; each visible register exposes a 16-bit `DATA` field with shift `0x0` and mask `0xFFFFL`.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_*`: common digital controls for PHY lane/shared PLL state, including `CMN_CTL`, MPLLA/MPLLB bandwidth override, spread-spectrum control override, and SSC enable override.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_PCS_XF_*`: PCS transmit and receive override/PCS interface definitions, including rate, width, pstate, low-power detect, MPLL select/enable, reset/request handshake, RX adaptation controls, VCO/ref load overrides, equalization fields, ACK/FOM/status fields, and lane number.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_FSM_*`: FSM override, status, memory-address monitor, fast-path calibration/adaptation flags, and common calibration status.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_AON_*`: always-on analog/adaptation state such as AFE/DFE offsets, phase adjustment, coarse tune, RTUNE values, adaptation result fields, slicer controls, common calibration status, adaptation controls, and fast flags.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_IRQ_CTL_*`: RX reset/request/rate/pstate/adaptation interrupt status, clear, reset-return request, and IRQ mask fields.
- `DWC_E12MP_PHY_X4_NS_X4_3_RAWLANEX_DIG_PMA_XF_*`, `TX_CTL_*`, and `RX_CTL_*`: PMA override/status handshakes, MPLL state, RTUNE request/ack, TX/RX request/reset overrides, TX FSM/clock controls, RX FSM/LOS/data-enable override controls, and continuous adaptation/offcan status.
- `KPFIFO3_*`: `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` field definitions for hardware version, four primary TX FIFO lane control registers, and PCS/PMA soft reset. The lane controls repeat fields such as `LinkID`, FIFO read-pointer offset, depth, bypass, init mode, standalone mode, and hardware debug bits.
- `KPNP_SNPS3_*`: `nbio_lcu_kpnp_kpnp3_kpnp_dir` field definitions for KPNP hardware version, PHY info, lane IDs, per-lane TX/RX request and acknowledge state, PMA controls, PHY/lane soft reset, and register-reset behavior on DXIO PHY reset.
- `BIF_BX_DEV0_EPF0_VF[0-4]_*`: NBIF BIF PF/VF decode definitions for VF0, VF1, VF2, VF3, and the visible start of VF4. Each VF group includes MM index/data access, BME status, atomic error logging, doorbell aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-SDMA1, transaction-pending flags, mailbox transmit/receive data buffers, mailbox control, interrupt control, and VMHV mailbox fields.

## Control Flow

There is no runtime control flow in this header chunk. The ordering is generated register-order layout:

1. It continues the `RAWCMNX_DIG_MEM_CMN6` data-register table from the previous chunk at bank `B0_R15`.
2. It completes visible common-memory banks through `B6_R31`.
3. It switches to DWC E12MP common digital and lane digital PCS/FSM/AON/IRQ/PMA/TX/RX control field definitions.
4. It begins new generated address-block sections for `nbio_lcu_kpfifo_kpfifo3_kpfifo_dir` and `nbio_lcu_kpnp_kpnp3_kpnp_dir`.
5. It then enters repeated NBIF address-block sections for `nbio_nbif_bif_bx_dev0_epf0_vfN_SYSPFVFDEC` and `..._BIFPFVFDEC1`, expanding the same PF/VF decode register pattern for VF0, VF1, VF2, VF3, and part of VF4.

Runtime behavior is supplied by code that reads, masks, shifts, and writes the hardware registers. This chunk only describes bit positions.

## State

The state represented here is hardware register state, not in-memory C state.

- PHY common state: CMN6 memory data fields, common control bits, MPLLA/MPLLB bandwidth override, SSC increment/count/saturation controls, and SSC enable override.
- PCS request/ack state: TX/RX reset, request, rate, width, pstate, low-power detect, MPLL selection/enables, detect-RX requests/results, PCS/override ACKs, and lane number.
- RX adaptation and equalization state: AFE/DFE adaptation enables, adaptation request/continuous/offcan controls, VCO and ref load override values, LOS threshold, equalizer ATT/VGA/CTLE/DFE fields, adaptation ACK/FOM, and TX pre/main/post direction fields returned by RX logic.
- FSM/calibration state: FSM jump/command override, FSM status flags, fast calibration/adaptation flags, common calibration init/done, AFE/DFE IDAC/VDAC offsets, RTUNE values, initial power-up done, RX adaptation result fields, slicer controls, and lane common-calibration status.
- Interrupt state: RX-side interrupt latches, clear bits, reset-return request, and per-source interrupt masks.
- KPFIFO/KPNP state: FIFO lane configuration, PHY/lane request/ack controls, PMA reference/lane disable controls, soft resets, PHY identity/version fields, and register-reset policy.
- NBIF VF state: per-VF indirect MM index/data apertures, bus-master-enable status, atomic error latches and clear bits, doorbell aperture setup, HDP flush requests and completion bits, transaction-pending indicators, mailbox data/control/interrupt state, and compact VMHV mailbox status/data bits.

Most DWC PHY registers in this range are 16-bit masks with `L` suffixes; KPFIFO, KPNP, and NBIF PF/VF decode registers use 32-bit masks. Many fields are single-bit controls or latches, while data/index/mailbox fields use full-width masks such as `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Include guard, SPDX/license text, and any top-level generated-file context appear earlier in `nbio_6_1_sh_mask.h`.
- Register address/offset definitions are not in this chunk and are expected in paired NBIO/NBIF offset headers.
- Consumers pair these shift/mask macros with AMDGPU register access helpers or generated register tables when performing read-modify-write sequences.
- Address-block comments mark generated hardware namespaces but are not C declarations; tooling that consumes them must parse comments separately from macros.

Known direct in-tree includes of `nbio_6_1_sh_mask.h` under `sources/linux/drivers/gpu/drm/amd` include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`

Spot checks for representative macros from this chunk found definitions here but no non-header C references in the AMD GPU subtree. Related NBIF VF mailbox macro names also appear in other generated ASIC-version headers, indicating a repeated hardware register schema across NBIO/NBIF generations.

## Risks

- Boundary truncation risk: the chunk begins after earlier `RAWCMNX_DIG_MEM_CMN6_B0_R*` entries and ends before completing `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`. Adjacent chunks are required before treating those register families as complete.
- Generated-header drift risk: any manual mismatch between a `__SHIFT` and `_MASK` pair can corrupt register programming without compiler diagnostics.
- Width risk: this range mixes 16-bit PHY masks and 32-bit NBIF/KPFIFO/KPNP masks, all with `L` suffixes. Consumers should use appropriately wide unsigned operations when composing values, especially for high-bit masks such as `0x80000000L`.
- Reserved-field risk: many registers expose `RESERVED_*` masks. Runtime code should preserve reserved bits unless a generated sequence or hardware specification requires otherwise.
- Hardware side-effect risk: reset, soft-reset, override enable, PLL, PMA, adaptation, interrupt-clear, HDP flush, and mailbox-valid/ack fields can affect live device state if written incorrectly.
- Repetition risk: the VF0-VF4 register groups are nearly identical except for the VF index. Mechanical use or refactoring can accidentally mix fields across VFs because the macro names differ only by `VF0`, `VF1`, `VF2`, `VF3`, or `VF4`.
- Clear-on-write ambiguity: fields named `CLEAR_*`, `*_IRQ_CLR`, and mailbox ACK/VALID bits imply side effects, but this macro-only chunk does not describe write semantics.

## Unresolved Cross-Chunk References

- Previous chunk: required for the earlier `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R0` through `B0_R14` entries and any address-block context that precedes line 128936.
- Next chunk: required for the remaining `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX` masks after `VMHV_MAILBOX_TRN_MSG_DATA_MASK`, and for the following VF5 PF/VF decode blocks visible immediately after this range.
- Companion generated headers: register offsets, base addresses, and instance tables are outside this shift/mask chunk.
- Runtime usage context: exact call paths for programming DWC E12MP PHY, KPFIFO/KPNP, and NBIF VF mailbox/HDP flush fields must be resolved from NBIO/DXIO/AMDGPU source files that include this header.


### chunk_057aaf5bd751_0054 lines 131466-133888

# Chunk Research: chunk_057aaf5bd751_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 131466-133888

## Scope

This chunk is a generated-style AMD NBIO 6.1 register field mask header slice. It contains only C preprocessor constants for hardware register bit fields: each field is represented by a `__SHIFT` macro and a `_MASK` macro. There are no functions, structs, enums, variables, branches, loops, or direct MMIO operations in this range.

The slice spans 2,423 source lines and contains 2,029 `#define` lines: 1,012 `__SHIFT` definitions and 1,017 `_MASK` definitions. The mismatch is because the chunk starts inside the tail of `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`, where only the final five mask definitions are visible. It then covers complete repeated BIF/PFVF register-mask blocks for virtual functions VF5 through VF15 and finishes with the complete `syshub_mmreg_ind_syshubind` block before the file-level `#endif`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU NBIO code and generated register helpers:

- `BIF_BX_DEV0_EPF0_VF<n>_<register>__<field>__SHIFT` gives the low bit position of a VF-specific BIF field.
- `BIF_BX_DEV0_EPF0_VF<n>_<register>__<field>_MASK` gives the raw bit mask for that VF-specific field.
- `SYSHUB_MMREG_IND_<register>__<field>__SHIFT` and `_MASK` provide equivalent masks for SYSHUB indirect MMREG fields.
- `// addressBlock:` and `//<register>` comments group following constants by generated hardware block and register, but do not emit symbols.

The VF5-VF15 blocks each expose the same register shape:

- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` for VF MMIO index/data aperture selection.
- `BIF_BME_STATUS` for DMA-on-BME-low detection and clear.
- `BIF_ATOMIC_ERR_LOG` for unsupported/invalid atomic request error bits and corresponding clear bits.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `DOORBELL_SELFRING_GPA_APER_BASE_LOW`, and `DOORBELL_SELFRING_GPA_APER_CNTL` for per-VF doorbell GPA aperture base, enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL` and `HDP_MEM_COHERENCY_FLUSH_CNTL` for one-bit HDP coherency flush address controls.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` with per-client bits for `CP0` through `CP9`, `SDMA0`, and `SDMA1`.
- `BIF_TRANS_PENDING` for master/slave transaction-pending status.
- Four transmit and four receive mailbox message-buffer data words.
- `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, and `BIF_VMHV_MAILBOX` for valid/ack handshakes, interrupt enables, 4-bit transmit/receive message payload fields, and VM/HV mailbox status.

The SYSHUB indirect block exposes masks for:

- Deep-sleep control on `SOCCLK` and `SHUBCLK`: `SYSHUB_DS_CTRL_*`, `DS_CTRL2_*`, and BGEN enhancement bypass/immediate enable controls.
- DMA QoS and class controls for clock domains `CLK0` and `CLK1`: `*_SYSHUB_QOS_CNTL` and repeated `DMA_CLK*_SW*_CL*_CNTL` masks for reset behavior, static QoS override, and read/write WRR weights.
- Host clock class reset controls under `HST_CLK0_SW*_CL*_CNTL`.
- SYSHUB clock-gating and idle/status controls: `SYSHUB_CG_CNTL`, `SYSHUB_TRANS_IDLE`, `SYSHUB_HP_TIMER`, `SYSHUB_MGCG_CTRL_SOCCLK`, `SYSHUB_MGCG_CTRL_SHUBCLK`, `SYSHUB_SCRATCH`, and `SYSHUB_CL_MASK`.
- NIC-400 function-modification masks for ASIB/AMIB interfaces, primarily `read_iss_override` and `write_iss_override` bits.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time substitution when a translation unit includes this header and combines these constants with register addresses and read/modify/write helpers.

The generated layout is regular:

1. An address-block comment names a hardware address block.
2. A register comment names the register.
3. Field `__SHIFT` constants appear in bit-position order.
4. Corresponding `_MASK` constants appear in the same field order.

Driver-side control flow is outside this chunk. In practice, users of these masks may perform VF mailbox handshakes, clear BME/atomic error logs, program doorbell apertures, request HDP flushes and poll flush-done bits, inspect transaction-pending state, or tune SYSHUB QoS/clock-gating behavior.

## State And Data Semantics

This chunk defines no in-memory state. The represented state is hardware state in NBIO BIF/PFVF and SYSHUB indirect registers.

Important state domains visible in the field names include:

- SR-IOV or virtualization-facing VF state for VF5-VF15. The macro names are per-VF copies, so callers must choose the VF-specific register address and mask pair consistently.
- Mailbox protocol state split across data buffers, valid bits, acknowledge bits, interrupt-enable bits, and compact VM/HV message payload fields. The register layout suggests explicit producer/consumer handshakes but does not define ordering rules.
- Doorbell aperture state for guest physical address windows: high/low base registers, enable, mode, and size fields.
- Error and status state: BME-low DMA detection, atomic request error reasons, master/slave transaction-pending bits, and HDP flush request/done client bits.
- SYSHUB deep-sleep, dynamic clocking, clock gating, QoS override, WRR arbitration, transaction idle, scratch, class-mask, and NIC-400 issuing override state.

Several registers pair state bits with clear or override bits. For example, BME and atomic error logs include `CLEAR_*` fields, while SYSHUB QoS and clocking blocks expose override-enable fields next to override-value fields. Correct consumers need the hardware access semantics for whether a field is status, sticky status, write-one-to-clear, self-clearing control, or normal writable configuration.

## Dependencies

The direct language dependency is only the C preprocessor. The constants become meaningful when combined with:

- Matching NBIO 6.1 register address definitions from neighboring generated ASIC register headers, commonly using `reg*`, `mm*`, `ix*`, or similar address macros.
- AMDGPU register access helpers such as SOC15/NBIO MMIO and indirect MMREG read/write paths.
- Runtime code that selects a VF, mailbox endpoint, HDP client, or SYSHUB indirect register and applies these masks to register values.
- Hardware documentation or generated metadata that supplies reset values, access permissions, side effects, and legal sequencing.

The SYSHUB masks are likely paired with SYSHUB indirect read/write helpers rather than ordinary direct MMIO helpers. Similar AMDGPU code for later NBIO generations accesses `SYSHUB_MMREG_IND_*` registers through `nbio_*_read_syshub_ind_mmr()` and `nbio_*_write_syshub_ind_mmr()` style helpers, but the exact NBIO 6.1 call sites are outside this chunk.

## Risks

- The line range begins in the middle of `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX`; the visible VF4 content is only the final five `_MASK` constants, with the register comment and `__SHIFT` constants located before this chunk.
- The repeated VF5-VF15 macro names compile even if a caller mixes a mask from one VF with another VF's address macro. That kind of lane/VF mismatch is not type-checked.
- Mailbox valid/ack/interrupt bits are protocol-sensitive. Setting valid, ack, or interrupt-enable fields out of sequence can lose messages, leave an endpoint waiting, or raise unexpected interrupts.
- Doorbell aperture programming is security-sensitive in virtualized systems. Incorrect base, size, mode, or enable values can expose the wrong guest physical range or break guest doorbell delivery.
- HDP flush request/done bits are client-indexed. Polling the wrong done bit or failing to wait for completion can create coherency bugs between CPU-visible memory and GPU engines.
- Clear bits in BME and atomic error registers sit beside status bits. Read/modify/write code must avoid accidentally clearing diagnostic state while trying to inspect it.
- SYSHUB QoS, WRR weights, deep-sleep, MGCG, and NIC-400 issuing overrides can affect system fabric performance and power behavior. Incorrect programming may cause latency spikes, deadlocks, missed idle detection, or power-management regressions.
- Reserved or undocumented behavior is not represented here. The masks expose bit positions but do not say which fields are safe to write on all NBIO 6.1 ASICs.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `BIF_BX_DEV0_EPF0_VF4_BIF_VMHV_MAILBOX` starts before line 131466, including its register marker and shift definitions.
- Earlier chunks likely define equivalent VF0-VF4 BIF/PFVF blocks. Those are needed to confirm whether VF5-VF15 are exact generated repeats or have any earlier-block exceptions.
- Register address macros for all `BIF_BX_DEV0_EPF0_VF*` and `SYSHUB_MMREG_IND_*` registers are outside this slice, so this report cannot map masks/shifts to MMIO offsets.
- Runtime call sites and sequencing are outside this chunk. Mailbox handshakes, HDP flush polling, doorbell aperture setup, error clearing, and SYSHUB power/QoS programming need to be resolved in AMDGPU NBIO code and hardware documentation.
- Reset values, access modes, sticky/clear semantics, privilege requirements, and ASIC-specific errata are not included in this generated mask header.

