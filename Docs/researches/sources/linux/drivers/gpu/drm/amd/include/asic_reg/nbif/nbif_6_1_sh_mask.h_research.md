# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c0ef68a738c8_0001: lines 1-2922
- chunk_f400d69c047c_0002: lines 2923-5621
- chunk_2c2da0143821_0003: lines 5622-8354
- chunk_304fb084171b_0004: lines 8355-10281

## Synthesized Findings

### chunk_c0ef68a738c8_0001 lines 1-2922

# Chunk Research: chunk_c0ef68a738c8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 1-2922

## Scope

This chunk is the opening slice of the generated NBIF 6.1 register shift/mask header. It starts with the AMD MIT-style license and opens the `_nbif_6_1_SH_MASK_HEADER` include guard. The visible API is preprocessor data only: this range defines `__SHIFT` constants for NBIF, PCI/PCIe configuration, root-complex, system-hub, reset, virtualization, doorbell, BACO, strap, and related AMD GPU northbridge interface register fields.

The chunk contains no functions, structs, enums, or executable C statements. Within lines 1-2922 there are 2,118 visible field `#define` entries matching the generated `REGISTER__FIELD__SHIFT` convention. No `__MASK` constants are visible in this requested range; the matching mask half of the `sh_mask` header is later in the file. The chunk also is not a complete standalone header because the include guard closes after later chunks.

## APIs And Data Defined

- The exported macro pattern is `REGISTER__FIELD__SHIFT`, with values expressed as hexadecimal bit positions. Consumers combine these shifts with matching `REGISTER__FIELD_MASK` definitions, read/modify/write helpers, and generated register offsets.
- Lines 25-1030 cover `bif_cfg_dev0_epf0_bifcfgdecp`, the endpoint function 0 PCI configuration and extended capability map. This includes standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, power-management capability, MSI/MSI-X), PCIe capability/device/link controls, AER status/mask/severity fields, virtual-channel controls, ACS/ATS/PRI/PASID/TPH/ARI/SR-IOV fields, and AMD GPU IOV vendor-specific capability fields.
- Lines 1032-1120 cover `bif_cfg_dev0_swds_bifcfgdecp`, the bridge/downstream PCI config space fields: bus numbering, IO/memory/prefetchable windows, secondary status, bridge controls, slot capability/control/status, and SSID capability fields.
- Lines 1123-1162 cover `rcc_shadow_reg_shadowdec`, shadow copies of bridge and BAR/programming fields plus `SUC_INDEX`/`SUC_DATA` indirect access fields.
- Lines 1165-1169 cover `bif_bx_pf_SUMDEC`, exposing simple `SUM_INDEX` and `SUM_DATA` shift macros.
- Lines 1172-1309 cover `gdc_GDCDEC`, including A2S control/class maps, response reorder and weighted round-robin controls, GDC clock gating, doorbell ranges for SDMA/IH/MMSCH, doorbell fence control, S2A misc controls, and secondary security-level maps.
- Lines 1312-1576 cover `nbif_sion_SIONDEC`, with repeated SION credit, burst-target, and timeslot registers for CL0 through CL5 plus SION clock-gating override and watchdog/hysteresis controls.
- Lines 1579-1807 cover `syshub_mmreg_direct_syshubdirect`, defining SOCCLK deep-sleep controls, bgen bypass/immediate-enable fields, DMA/HST QoS and reset controls, SYSHUB clock gating and idle status fields, and repeated DMA clock/client control groups.
- Lines 1810-1888 cover `gdc_ras_gdc_ras_regblk`, RAS leaf controls for poison/parity detection, error event signaling, link-disconnect reception, and stall status.
- Lines 1891-1936 cover `gdc_rst_GDCRST_DEC`, reset controls for SHUB PF FLR, GFX mode reset, link reset, PF0 VF FLR bits, hard/soft reset enables, and SDP port reset.
- Lines 1939-2034 cover `bif_bx_pf_SYSDEC`, BIOS/SBIOS scratch registers, RLC/VCE/UVD interrupt control fields, graphics MMIO CAM address/remap entries, CAM enable, and completion controls.
- Lines 2037-2056 cover `bif_bx_pf_SYSPFVFDEC`, indirect MMIO and PCIe/SYSHUB index/data register fields.
- Lines 2059-2087 cover `rcc_dwn_BIFDEC1`, downstream PCIe hidden/config/strap controls, LTR handling, FLR extend mode, bus control, and function-0 strap fields.
- Lines 2090-2114 cover `rcc_dwnp_BIFDEC1`, downstream-port error/rx/link/strap controls and endpoint LTR message info.
- Lines 2117-2238 cover `rcc_ep_BIFDEC1`, endpoint PCIe controls: error/interrupt status and enables, OBFF controls, LTR controls, TX controls, requester ID composition, AER timer-expired bits, RX ignore controls, and link speed straps.
- Lines 2241-2507 cover `bif_bx_pf_BIFDEC1`, core BIF control fields: bus behavior, reset enables, config-register access, interrupt controls, CLKREQB pads and counters, feature-control disables, doorbell controls and interrupts, framebuffer enables, performance counters, transaction-pending fields, BACO controls and timers, VDDGFX aperture compare/stall controls, doorbell global apertures, HDP flush remaps, ring-buffer registers, mailbox index, GPUIOV config sizes, GMI weights, strap write control, and pad controls.
- Lines 2510-2644 cover `rcc_pf_0_BIFDEC1`, root-complex/PF controls for BACO request blocking, reset, vendor-defined message support, peer register ranges, bus and config controls, XDMA apertures, feature controls, bus/devfunc matching lists, peer framebuffer offsets, link controls, requester-ID restore, LTR, and multi-host arbitration.
- Lines 2647-2675 cover `rcc_pf_0_BIFDEC2`, visible MSI-X vector 0 and partial vector 1 fields for GFX MSI-X table programming.
- Lines 2678-2912 cover `rcc_strap_BIFDEC1`, device and endpoint strap fields for port capabilities, equalization, power budget, ACS/atomic/VC/MSI/SSID controls, device/function IDs, class codes, SR-IOV, PASID/PRI/AER/ATS/ACS capability enables, BAR/aperture sizing, ROM and VGA disables, and resize-BAR support for function 0 and early function 1 fields.
- Lines 2915-2922 begin `bif_bx_pf_BIFPFVFDEC1`, defining `BIF_BME_STATUS` and the first three `BIF_ATOMIC_ERR_LOG` shifts before the chunk boundary.

## Control Flow

There is no direct runtime control flow in this chunk. It affects driver control flow indirectly because register access helpers use these constants when they build bitfield updates.

Typical consuming flow is:

1. A driver source includes the NBIF 6.1 offset header and this matching shift/mask header, either directly or through ASIC-specific include glue.
2. The source reads or writes a register using an offset macro such as `mmBIF_DOORBELL_CNTL` or an SOC15 register descriptor.
3. The source extracts, clears, sets, or tests a bitfield using the generated `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants.
4. The resulting register write changes PCIe, NBIF, doorbell, reset, BACO, GPUIOV, RAS, or strap-programmed hardware behavior.

The visible source tree contains examples of this macro style in BACO code using `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN_MASK` and `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN__SHIFT`; the shift definition for that field is in this chunk.

## State And Data Effects

- This file has no mutable C state. Its data is compile-time constant metadata for hardware register fields.
- Runtime state affected by consumers includes PCI command/status bits, PCIe capability and error-reporting state, MSI/MSI-X programming, SR-IOV and GPUIOV state, virtual-function mailbox/interrupt state, doorbell aperture and fence behavior, reset and FLR sequencing, BACO power-state transitions, BIF ring-buffer state, VDDGFX compare/stall windows, RAS poison/parity detection, SYSHUB/DMA QoS, and root-complex strap-derived capability exposure.
- Many repeated fields are instance-indexed by naming convention rather than by arrays. Examples include lane equalization fields for lanes 0-15, SION CL0-CL5 credit/timeslot fields, RAS leaf0-leaf5 controls, PF/VF FLR bits, GPUIOV VF0-VF15 framebuffer fields, and endpoint function strap groups.
- Several macros intentionally use shift `0x0` because the field starts at bit 0 or covers the whole register. This is normal for full-width fields such as scratch/data/index registers and should not be treated as duplication.

## Dependencies

- The matching offset map is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_offset.h`; this chunk supplies field positions while the offset header supplies register addresses and base indices.
- The rest of this same `nbif_6_1_sh_mask.h` supplies additional `__SHIFT` definitions after line 2922 and, later, the corresponding `__MASK` constants. Most consumers need both halves for safe read/modify/write operations.
- Consumers are AMDGPU and PowerPlay/NBIF code that use generated SOC15 register-access macros, direct MMIO helpers, and table-driven register sequences. Visible references include BACO sequences that program `BIF_DOORBELL_CNTL__DOORBELL_MONITOR_EN`.
- Semantics depend on the hardware register database used to generate this header. The field names encode hardware contracts such as PCIe spec fields, AMD vendor-specific capability fields, GPUIOV mailbox layout, and BIF/SYSHUB internal control bits.
- Neighbor NBIF headers for other ASIC revisions, such as `nbif_6_3_1_offset.h` and its shift/mask counterpart, expose related but not interchangeable register maps. Similar names across revisions do not guarantee identical offsets, available fields, or bit positions.

## Risks And Invariants

- Exact bit positions are the primary invariant. A one-bit shift error can make a driver write the wrong hardware field while still compiling cleanly.
- Macro spelling is part of the API. Consumers often rely on token-pasted `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names, so renames or prefix changes can break compile-time register tables.
- This chunk has shifts without visible masks. Chunk-local validation must not report missing masks as an error unless it includes the later mask section of the same file.
- Several fields control destructive or security-sensitive hardware behavior: FLR/reset bits, SR-IOV enablement, VF mailbox/interrupt status, doorbell apertures, BACO power-off/exit timers, ATC/PASID/PRI behavior, and error-reporting masks. Incorrect use can hang the GPU, hide hardware errors, break virtualization isolation, or route MMIO/doorbell traffic incorrectly.
- Repeated register families must stay aligned across instances. Copy/paste or generator drift in CL, VF, PF, RAS leaf, lane, or function strap groups may compile but only affect a subset of hardware instances.
- Reserved fields are named and shifted in several places. Consumers should avoid treating reserved fields as programmable features unless the corresponding hardware programming guide requires it.
- Some field names reflect older media blocks (`UVD`, `VCE`) and GPUIOV control surfaces; removing them because a newer source path appears unused would be unsafe for this ASIC-generation contract.

## Unresolved Cross-Chunk References

- The `bif_bx_pf_BIFPFVFDEC1` block starts in this chunk and continues after line 2922. The next line defines `BIF_ATOMIC_ERR_LOG__CLEAR_UR_ATOMIC_REQEN_LOW__SHIFT`, followed by doorbell self-ring GPA aperture, HDP coherency flush, and additional GPU flush/request/status fields.
- The corresponding `__MASK` macros for all visible shifts are outside this chunk and must be checked in later ranges before validating field width or constructing complete read/modify/write semantics.
- The closing `#endif` for `_nbif_6_1_SH_MASK_HEADER` is outside this chunk.
- Absolute register addresses are not visible here; they require `nbif_6_1_offset.h` and the SOC15 base-index machinery.
- Driver call sites for most fields are outside this chunk, so this report identifies potential hardware effects from field names but does not prove which fields are programmed on each ASIC path.


### chunk_f400d69c047c_0002 lines 2923-5621

# Chunk Research: chunk_f400d69c047c_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h` lines 2923-5621.

## Scope

This chunk is a generated-style AMD NBIF 6.1 register bitfield header slice. It contains C preprocessor macros only: 1,793 `__SHIFT` definitions followed by 363 `__MASK` definitions. There are no functions, structs, runtime branches, or storage objects in this range. The APIs exposed by the chunk are the macro names and constants used by driver code to compose, extract, and test hardware register fields.

The chunk starts mid-address-block in the tail of `bif_bx_pf_BIFPFVFDEC1`, then spans complete or partial address blocks for RCC PF/VF decode, Syshub indirect access, RCC straps, BIF reset, BIF miscellaneous controls, BIF RAS, RCC PFC, MSI-X table/PBA, Syshub indirect registers, and the beginning of BIF config-space mask definitions for device 0 endpoint function 0.

## API Surface

The public interface is a flat macro namespace with names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions used when shifting a field value into or out of a register.
- `<REGISTER>__<FIELD>__MASK` for bit masks used to isolate fields.

Major register families visible in this chunk:

- Tail of `bif_bx_pf_BIFPFVFDEC1`: doorbell GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-1, BIF transaction pending bits, mailbox transmit/receive buffers, mailbox control/interrupt enables, and VM/HV mailbox fields.
- `rcc_pf_0_BIFPFVFDEC1`: RCC doorbell aperture enable, configured memory size/reserved fields, and IOV function identifier / IOV enable.
- `syshub_mmreg_ind_syshubdec`: `SYSHUB_INDEX` and `SYSHUB_DATA` indirect register access fields.
- `rcc_strap_rcc_strap_internal`: port strap and endpoint-function strap fields for device 0 and device 1. These define PCIe capability, identity, class code, BAR aperture, SR-IOV, MSI/MSI-X, ACS/AER/ARI, atomic op, power management, VC, FLR, and reset-related straps.
- `bif_rst_bif_rst_regblk`: hard/software/self reset enables, driver mode reset controls, reset miscellaneous timing and policy, FLR idle/status/mask/reset bits, D3hot-to-D0 status and reset controls, and D-state target/ack fields.
- `bif_misc_bif_misc_regblk`: scratch and interrupt line fields, outstanding VC allocation, miscellaneous BIFC policy controls, BME error logging, DMA attribute overrides, NBIF vwire controls, MGCG/deep-sleep controls, SMN master controls, SDP vwire controls, performance counter controls/counters, and self-ring vector/buffer fields.
- `bif_ras_bif_ras_regblk`: RAS leaf controls for poison/parity detection, error event generation, stall behavior, received/sent/error-detected status, IOHUB RAS interrupt enable, and IOHUB-triggered vwire interrupt.
- `rcc_pfc_amdgfx_RCCPFCDEC` and `rcc_pfc_amdgfxaz_RCCPFCDEC`: duplicated PFC/LTR, PME restore, sticky error restore, TLP header/prefix restore, and auxiliary power override fields for two function/config contexts.
- `pciemsix_amdgfx_MSIXTDEC` and `pciemsix_amdgfx_MSIXPDEC`: MSI-X table entries for vectors 0-31, each with low/high message address, message data, and control mask bit, plus pending bit array shift.
- `syshub_mmreg_ind_syshubind`: Syshub deep-sleep and clock-gating fields for SOCCLK and SHUBCLK, bgen bypass/immediate-enable controls, DMA QoS controls, DMA client reset/QoS/WRR weights, transaction-idle bits for VF0-VF15/PF, timer, and scratch.
- `bif_cfg_dev0_epf0_bifcfgdecp`: start of `__MASK` definitions for PCI config-space and PCIe extended capabilities: vendor/device ID, command/status, class/revision/header/BIST, BARs, subsystem IDs, PM capability/status, PCIe capability, device/link capabilities and control/status, MSI/MSI-X, vendor-specific caps, virtual channels, serial number, AER status/mask/severity/logs/root error reporting, and resizable BAR capability/control masks through BAR3.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is in downstream driver code that includes this header and uses these constants with register access helpers. Typical use patterns inferred from the macro shape are:

- Write control bits: `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD__MASK`.
- Read fields: `(reg & REGISTER__FIELD__MASK) >> REGISTER__FIELD__SHIFT`.
- Poll status/idle bits such as BIF transaction pending, FLR idle, Syshub transaction idle, HDP flush done, D-state ack, PCIe link status, and AER status.
- Trigger hardware actions by setting fields such as HDP flush request, mailbox valid/ack, FLR reset bits, vwire triggers, performance counter reset bits, PME/aux power overrides, and PCIe capability controls.

## State Represented

Although the file stores no C state, the macros describe externally visible hardware state:

- PCIe endpoint identity and capabilities: vendor/device IDs, class code, subsystem IDs, BAR aperture sizing, ROM aperture, PM/PCIe/MSI/MSI-X/VC/AER/resizable BAR capabilities.
- Reset and power state: hard reset, soft reset, self reset, link reset, FLR, D3hot-to-D0 transitions, PME turnoff, D-state target and acknowledgement, and strap reload timing.
- Virtualization state: PF0-PF7 and VF0-VF15 reset/interrupt/idle fields, SR-IOV-related strap fields, IOV enable/function identifier, PF/VF mailbox and MSI-X vector state.
- Error and reliability state: BME low error logs, atomic unsupported-request logs, PCIe AER correctable/uncorrectable status/mask/severity, RAS poison/parity controls, root error status/source IDs, TLP header/prefix logs.
- Fabric and memory ordering policy: outstanding VC allocation, DMA relaxed ordering/IDO/no-snoop override fields, SMN posted/zero-byte/multi-transaction controls, GSI/SDP/HST arbitration controls, QoS static overrides and WRR weights.
- Interrupt and messaging state: legacy interrupt line polarity/enable, mailbox valid/ack, MSI/MSI-X table fields, MSI-X PBA pending bits, RAS IH interrupt, self-ring interrupt controls.
- Clock/power gating: NBIF MGCG, LCLK deep sleep, Syshub SOCCLK/SHUBCLK deep sleep, clock gating timers, and bgen enhancement controls.

## Dependencies

This chunk depends on the rest of the generated AMDGPU register header set for a complete usable interface:

- Matching register address macros are expected in companion `*_offset.h` or same-family address headers. This file only gives shifts and masks.
- The earlier and later parts of `nbif_6_1_sh_mask.h` provide adjacent fields and the rest of the mask/shift pairs.
- Downstream C code must provide register read/write helpers, usually AMDGPU/NBIF helper macros/functions that combine offsets with these field constants.
- Hardware semantics come from NBIF/PCIe/RCC/Syshub specifications; the macro names expose intent but not reset values, side effects, access permissions, or write-one-to-clear behavior.

## Risks

- Chunk-boundary incompleteness: line 2923 starts after the `BIF_ATOMIC_ERR_LOG` register comment and omits earlier `bif_bx_pf_BIFPFVFDEC1` fields from the same address block. Line 5621 stops after `PCIE_BAR3_CNTL`; masks for BAR4/BAR5/BAR6 and later power-budget fields continue in the next chunk.
- Shift/mask split: most registers before line 5151 have only `__SHIFT` macros in this chunk. Their matching `__MASK` macros are outside this range, except for the PCI config mask section beginning at line 5154.
- Generated macro namespace is global and untyped. Duplicate common register names such as `COMMAND`, `STATUS`, `DEVICE_CNTL`, and `LINK_STATUS` can collide conceptually with other headers if include discipline is weak.
- Hardware control fields are safety-sensitive. Incorrect bit positions for reset, FLR, BME, DMA attribute override, AER mask/severity, or doorbell/HDP flush controls can cause hangs, lost interrupts, stale memory visibility, or misreported PCIe capabilities.
- Several field names encode write/clear or trigger behavior (`CLEAR_*`, `*_TRIG`, reset bits, performance counter reset bits), but the header does not document whether writes are level, pulse, sticky, read-clear, or write-one-to-clear.
- Strap fields define advertised PCIe capabilities. Misusing them outside initialization or emulation paths can make software expose unsupported PCIe behavior such as ACS, AER, ARI, atomics, LTR, VC, FLR, MSI-X, or resizable BAR.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `bif_bx_pf_BIFPFVFDEC1`, including the `BIF_BME_STATUS` and first `BIF_ATOMIC_ERR_LOG` lines immediately before this range, plus earlier endpoint strap fields for device 0 function 1.
- Previous or later chunks: matching `__MASK` definitions for the `__SHIFT` registers in lines 2923-5151 are not visible here unless generated elsewhere in the same file.
- Next chunk: continues `bif_cfg_dev0_epf0_bifcfgdecp` mask definitions with `PCIE_BAR4_CAP`, `PCIE_BAR4_CNTL`, `PCIE_BAR5_CAP`, `PCIE_BAR5_CNTL`, `PCIE_BAR6_CAP`, `PCIE_BAR6_CNTL`, and later PCIe power-budget and additional config capability masks.
- Companion headers: register offsets, base addresses, default/reset values, and access attributes are outside this chunk and must be correlated before changing driver behavior.


### chunk_2c2da0143821_0003 lines 5622-8354

# Chunk Research: chunk_2c2da0143821_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 5622-8354

## Scope

This chunk is the middle of the `//MASK` section of a generated AMD NBIF 6.1 register bitfield header. It contains 2005 C preprocessor `#define` constants, all following the generated naming pattern `REGISTER__FIELD__MASK`, plus address-block comments that group masks by hardware register block. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible hardware domains are PCIe enhanced capability/configuration fields, GPUIOV vendor-specific capability fields, bridge/shadow config fields, GDC and SION arbitration/QoS controls, SYSHUB clock-domain and QoS controls, GDC RAS/reset controls, BIF system and PF/VF control registers, downstream/root-complex/endpoint PCIe controls, MSI-X table fields, and multiple RCC strap register families. The chunk starts at `PCIE_BAR4_CAP` after `PCIE_BAR1` through `PCIE_BAR3` masks from the previous chunk, and it ends mid-register at `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`.

## APIs And Data Definitions

- Public API surface: preprocessor constants consumed by AMDGPU/NBIF code for register field extraction, insertion, and read-modify-write operations. The macros are compile-time numeric masks, not callable APIs.
- Macro style: each field mask names a register, a field, and the `__MASK` suffix. The matching `__SHIFT` definitions are earlier in the same header, before the `//MASK` marker around line 5151. Register offsets/addresses live in companion generated headers such as `nbif_6_1_offset.h`.
- PCIe capability masks at lines 5622-5966 cover BAR4-BAR6 resize/capability fields, power budget and DPA fields, PCIe 3 secondary/equalization lane fields for lanes 0-15, ACS/ATS/Page Request/PASID/TPH/Multicast/LTR/ARI/SR-IOV fields, and VF BAR/page-size/migration-array fields.
- GPUIOV vendor-specific masks at lines 5967-6158 cover VSEC list/header fields, SR-IOV shadow, interrupt enable/status bits, reset control, hypervisor-to-VF mailbox dwords, context/total-FB/offset fields, VF0-VF15 framebuffer aperture pairs, and per-engine scheduling dwords for UVD, VCE, and GFX.
- Config/shadow/indirect access masks at lines 6161-6298 cover bridge config fields such as secondary/subordinate bus numbers, I/O and memory limits, slot capability/control/status, SSID capability, shadow command/base/limit fields, and SUC/SUM index/data windows.
- GDC/SION/SYSHUB masks at lines 6301-6938 cover A2S controls, doorbell ranges, SION credit/burst/timeslot allocation for client lanes CL0-CL5, SION global controls, SYSHUB deep-sleep/clock-gating/idle timers, DMA QoS controls for SOCCLK and SHUBCLK domains, and GDC RAS leaf controls.
- Reset/system/BIF masks at lines 7020-7638 cover SHUB FLR/link/hard/soft resets, SBIOS/BIOS scratch registers, BIF interrupt controls, GFX MMIO CAM remapping, PF/VF indexed MMIO windows, downstream and endpoint PCIe control registers, BIF bus/reset/clock/doorbell/performance/BACO controls, VDDGFX bounds, HDP flush remap controls, ring buffer/mailbox registers, GPUIOV config sizes, strap write control, and pad controls.
- RCC/root-complex masks at lines 7639-7806 cover RCC BACO/reset/VDM, peer ranges, bus/config controls, XDMA aperture, feature control, bus number and devfunc lists, link controls, LTR switch control, multi-host arbitration, and GFX MSI-X vectors/PBA.
- Strap masks at lines 7807-8354 cover direct `RCC_DEV0_*` strap registers, direct `RCC_DEV0_EPF0/EPF1_*` endpoint-function straps, PF/VF mailbox and HDP coherency fields, internal `RCCSTRAPRCCSTRAP_RCC_DEV0_*` strap mirrors, direct `RCC_DEV1_PORT_STRAP*`, and the beginning of internal `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP*`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor exposes constants to translation units that include this header; later C code supplies the control flow by reading registers, masking fields, shifting values with paired `__SHIFT` macros, and writing modified register values back to hardware.

The only ordering visible here is generated declaration order. Comments group masks by register and address block, and consumers rely on names rather than declaration order. Repeated register families such as lane equalization, SION client lanes, DMA QoS lanes, GPUIOV VF apertures, MSI-X vectors, and RCC strap registers are generated as fixed sets with mostly repeated bit layouts.

## State And Data Flow

- The state represented by these constants is hardware state in NBIF/PCIe/RCC/GDC/SYSHUB registers. The header does not store or mutate state itself.
- Masks encode field width and bit location. Single-bit fields use one-bit masks such as `0x00000001L`; packed fields use contiguous multi-bit masks such as BAR sizes, bus numbers, port/function identifiers, aperture sizes, latency values, and supported feature encodings.
- Correct data flow requires pairing a mask from this chunk with the corresponding shift macro from the earlier part of this file. Typical users compute `(reg & FIELD__MASK) >> FIELD__SHIFT` for reads or `(value << FIELD__SHIFT) & FIELD__MASK` for writes.
- Several families represent interrupt or mailbox state (`PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_*`, `EP_PCIE_INT_*`, `MAILBOX_*`, `BIF_VMHV_MAILBOX`). These masks define which bits can be tested or set, but the semantics of clear-on-write, sticky status, ownership, or ordering are outside this header.
- Reset, FLR, BACO, HDP flush, doorbell aperture, and strap fields describe hardware lifecycle and configuration state. Misuse in consuming code can change power, reset, virtualization, MMIO aperture, or PCIe advertised-capability behavior.

## Dependencies

- Same-file dependencies: matching `__SHIFT` macros for these registers are defined earlier in `nbif_6_1_sh_mask.h`; this chunk is incomplete without them.
- Companion generated headers: register offsets and instance addressing are expected from nearby NBIF 6.1 generated headers, especially `nbif_6_1_offset.h`; reset/default values may live in other generated ASIC register headers.
- Consumer dependencies: AMDGPU code normally includes these masks through ASIC-specific NBIF headers and combines them with low-level register access helpers/macros such as `RREG32`, `WREG32`, `REG_SET_FIELD`, or equivalent local helpers.
- Hardware dependencies: the constants encode AMD NBIF 6.1 register layout and PCIe capability layout. They are meaningful only for ASICs/register blocks matching this generated header.
- Naming dependencies: many repeated masks intentionally share field names across direct, shadow, downstream, endpoint, and internal strap register namespaces. Consumers must choose the correct register namespace, not just a similar field name.

## Risks And Edge Cases

- Generated-file risk: manual edits to masks can desynchronize the header from hardware specs, generated offsets, shift macros, and sibling ASIC headers. Regeneration can also overwrite local fixes.
- Boundary risk: this chunk starts after BAR1-BAR3 masks and ends before the final bit of `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` plus following EPF0 strap registers, so partial-family reasoning from this chunk alone can miss adjacent fields.
- Mask/shift mismatch risk: masks in this range depend on earlier `__SHIFT` values. A consumer using a mask with the wrong shift macro or wrong register namespace will silently produce incorrect bitfield values.
- Register-family confusion: similar PCIe and RCC strap fields appear in direct, downstream, endpoint, PF, PF/VF, and internal mirror blocks. The same feature name can have different register ownership or side effects depending on the namespace.
- Width/truncation risk: masks are suffixed with `L`; on supported Linux build targets this is adequate, but consumers should still use 32-bit register types consistently because all visible masks describe 32-bit fields.
- Reserved and side-effect fields: some masks cover reserved bits, interrupt status bits, reset triggers, flush requests, and mailbox/control bits. The header cannot express write-one-to-clear, read-only, sticky, or reserved-bit preservation rules; consumers must get those from hardware documentation or existing driver patterns.
- Virtualization and aperture risk: GPUIOV, SR-IOV, PASID, ATS, page request, doorbell, VF BAR, and mailbox masks configure isolation, address translation, and VF-visible resources. Incorrect writes can affect guest isolation or device enumeration.
- Power/reset risk: BACO, deep-sleep, clock-gating, FLR, link reset, and hard/soft reset masks are high-impact controls. The masks alone do not document required sequencing, delays, or polling conditions.

## Unresolved Cross-Chunk References

- Previous chunk: includes the beginning of the mask section, including `PCIE_BAR1_CAP`, `PCIE_BAR1_CNTL`, `PCIE_BAR2_*`, and `PCIE_BAR3_*` masks that form the same BAR capability family as this chunk's BAR4-BAR6 fields.
- Earlier same file: all `__SHIFT` definitions for the registers in this chunk precede the `//MASK` section. Any merged report should connect these masks to their paired shifts.
- Next chunk: continues `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` with `STRAP_PASID_PRIV_MODE_SUPPORTED_DEV0_F0`, then defines additional EPF0 strap3/strap4/strap5/strap8 and subsequent register families. The field set for `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` is incomplete at the requested end line.
- Companion-file references: offsets, register address spaces, and any defaults/reset values are not visible in this chunk and must be resolved from neighboring generated NBIF 6.1 headers.
- Behavioral references: actual read/write sequencing, polling loops, reset ordering, interrupt handling, and virtualization policy are implemented in AMDGPU source files outside this generated mask header.


### chunk_304fb084171b_0004 lines 8355-10281

# Chunk Research: chunk_304fb084171b_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`
Line range: 8355-10281

## Scope

This chunk is the final slice of the generated NBIF 6.1 shift/mask header. It contains only C preprocessor register-field mask constants plus address-block comments and the closing `#endif` for the `_nbif_6_1_SH_MASK_HEADER` include guard.

The range starts mid-register: line 8355 is the final visible mask for `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`, whose comment and other masks are in the previous chunk. The rest of this range covers endpoint-function strap masks, BIF reset/interrupt/D-state masks, BIF misc and RAS masks, PFC and MSI-X table/PBA masks, SYSHUB indirect register masks, and then the header terminator. It has no structs, enums, functions, inline helpers, or executable statements.

Within the requested range there are 1,543 `#define` lines spanning 358 register names.

## APIs And Data Defined

- The public surface is generated macros named `<REGISTER>__<FIELD>__MASK`, each holding a 32-bit mask literal with `L` suffix. These are intended to pair with the `__SHIFT` macros from earlier in the same file and register offsets from `nbif_6_1_offset.h`.
- Endpoint strap masks cover `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_*`, `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF1_*`, `RCC_DEV0_EPF2_*` through `RCC_DEV0_EPF7_*`, and `RCC_DEV1_EPF0_*` through `RCC_DEV1_EPF2_*`. They describe PCIe endpoint function identity, revision, function enable, D1/D2 support, SR-IOV, AER/ACS/ATS, MSI/MSI-X, PASID/page-request features, BAR aperture sizing, resize-BAR support, class code, subsystem IDs, SATA IDP, VGA disable, and related strap-controlled capability fields.
- Reset block masks under `bif_rst_bif_rst_regblk` include `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `GFX_DRV_MODE1_RST_CTRL`, `BIF_RST_MISC_CTRL*`, `BIF_RST_GFXVF_FLR_IDLE`, per-PF `DEV0_PF*_FLR_RST_CTRL`, interrupt status/mask registers, FLR reset registers, D-state value registers, and per-PF D3hot-to-D0 reset controls.
- Misc block masks under `bif_misc_bif_misc_regblk` include scratch and interrupt-line controls, outstanding VC allocation, BIFC misc controls, BME error logs, DMA attribute overrides for PF pairs, virtual-wire change detection/reset/trigger controls, NBIF clock-gating/light-sleep controls, SMN master endpoint controls, SDP controls, performance counters, and self-ring buffer controls.
- RAS masks under `bif_ras_bif_ras_regblk` define interrupt-message, error-injection, error-status, error-mask, bad-page, and VWR-from-IOHUB fields for three BIF RAS leaves plus IOHUB routing.
- PFC masks under `rcc_pfc_amdgfx_RCCPFCDEC` and `rcc_pfc_amdgfxaz_RCCPFCDEC` define LTR message controls, PME restore bits, sticky-restore fields, and auxiliary-power controls for two similarly shaped PFC decode blocks.
- MSI-X masks under `pciemsix_amdgfx_MSIXTDEC` define 32 table vectors. Each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` masks; the PBA block then exposes `PCIEMSIX_PBA__MSIX_PENDING_BITS__MASK`.
- SYSHUB indirect masks under `syshub_mmreg_ind_syshubind` define SOCCLK and SHUBCLK deep-sleep controls, deep-sleep timers, bgen bypass/immediate-enable controls, DMA QoS controls, per-client reset/QoS/WRR controls, clock-gating timers, transaction-idle bits for VF0-VF15 and PF, an HP timer, and a scratch register.

## Control Flow

There is no runtime control flow in this chunk. The constants affect behavior only when included by C code or generated register-table macros.

Typical consuming flow is:

1. A source file includes the NBIF 6.1 offset header and, if field updates are needed, this matching shift/mask header.
2. Code reads or writes an NBIF register using a generated `mm...` offset and a SOC15 register accessor.
3. It isolates or updates a field by applying one of these `__MASK` constants, usually with the matching `__SHIFT` macro from the earlier half of this file.
4. Hardware then observes the programmed endpoint capability, reset, interrupt, RAS, MSI-X, PFC, or SYSHUB control state.

Bad constants in this chunk would not change C branch structure directly, but they can redirect read-modify-write operations to the wrong bits. That can change reset sequencing, interrupt masking, PCIe function exposure, MSI-X delivery, RAS handling, power management, or QoS behavior.

## State And Data Effects

- The chunk has no mutable software state and performs no reads or writes.
- Its macros are compile-time data for hardware register field extraction and update.
- Hardware state represented by these masks includes endpoint-function PCI configuration straps, SR-IOV/VF capability advertisement, MSI/MSI-X state, FLR/link/D3 reset controls, interrupt status and mask bits, PF/VF D-state tracking, DMA attributes, virtual-wire events, clock gating and deep-sleep controls, RAS error controls, PFC restore/LTR state, MSI-X vector table entries, and SYSHUB QoS/idle state.
- Many mask groups intentionally mirror repeated hardware instances. Examples include PF0-PF7 reset/D-state registers, VF0-VF15 FLR and transaction-idle bitmaps, PCIEMSIX vectors 0-31, and DMA clock/client control blocks. Consumers may rely on the regular bit layout across these repeated groups.
- Some masks cover full 32-bit register payloads, such as MSI-X vector address/data fields, `SYSHUBMMREGIND_SYSHUB_HP_TIMER`, and scratch registers. Others are narrow single-bit or packed fields.

## Dependencies

- This chunk depends on earlier lines of the same header for the matching `__SHIFT` macros. For example, the masks for endpoint straps, BIF interrupt status, and SYSHUB transaction idle in this chunk pair with corresponding shift definitions earlier in `nbif_6_1_sh_mask.h`.
- It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_offset.h` for register offsets such as `mm...` symbols. Masks alone are not enough to address registers.
- The file is generated-style ASIC register metadata and follows the same naming contract as nearby NBIF/NBIO register headers. Token-pasting or table-building consumers require exact register and field spellings.
- A repository search in `sources/linux/drivers/gpu/drm/amd` found `nbif/nbif_6_1_offset.h` included by `amdgpu/uvd_v7_0.c`, but did not find a direct C include of `nbif/nbif_6_1_sh_mask.h`. NBIO v6.1 runtime code in `amdgpu/nbio_v6_1.c` uses the parallel `nbio/nbio_6_1_*` headers instead. That makes direct in-tree use of this exact mask header unclear from this chunk alone.
- Runtime register access, when present, would depend on AMDGPU SOC15 accessors such as `RREG32_SOC15`, `WREG32_SOC15`, and field-update helpers/macros outside this file.

## Risks And Invariants

- Numeric mask fidelity is the main invariant. A one-bit error can make a consumer read or update the wrong hardware field while still compiling cleanly.
- Each `__MASK` must stay paired with the corresponding earlier `__SHIFT`. Moving or regenerating only one half of the header can create inconsistent field extraction and insertion.
- Macro spelling is part of the API. The generated double-underscore form, register prefix, field name, function number, VF/PF number, and `__MASK` suffix must remain stable for token-pasting users.
- The chunk starts with a continuation from `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2`; chunk-local tools should not treat the missing comment or preceding masks as a malformed register group.
- Repeated PF, VF, vector, clock, and client blocks are similar but not identical. For instance PF0 FLR reset control includes additional SOFT_PF/VF fields that PF1-PF7 do not expose in the same way. Mechanical copy or normalization across instances could introduce wrong masks.
- `RCCSTRAPRCCSTRAP_...` and `RCC_DEV...` prefixes coexist for endpoint strap groups. They appear intentional in the generated header; renaming one style to match the other would risk breaking consumers.
- Some macros use lowercase field fragments in generated names, such as `SYSHUB_bgen_socclk_*` and `SYSHUB_bgen_shubclk_*`. Case must be preserved.
- The final line closes the include guard. Any chunk merge or regeneration must preserve this closing `#endif`; otherwise the whole header becomes syntactically incomplete.

## Unresolved Cross-Chunk References

- The beginning of `RCCSTRAPRCCSTRAP_RCC_DEV0_EPF0_STRAP2` is in the previous chunk. This chunk sees only its final `STRAP_PASID_PRIV_MODE_SUPPORTED_DEV0_F0` mask.
- All `__SHIFT` definitions for the masks in this range are outside this chunk, earlier in the same file.
- Register offsets and base-index macros are outside this chunk in `nbif_6_1_offset.h`, so absolute MMIO addresses cannot be resolved here.
- Direct consumers of this exact `nbif_6_1_sh_mask.h` are not visible from the searched C include graph; usage may be absent, indirect, generated, or outside the inspected tree.
- The hardware register database or generator that explains why some endpoint functions expose different strap fields is not present in this source chunk.

