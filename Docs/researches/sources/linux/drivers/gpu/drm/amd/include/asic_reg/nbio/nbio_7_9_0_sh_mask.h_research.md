# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2d3a85455f1b_0001: lines 1-2526
- chunk_9cb02ac74962_0002: lines 2527-4981
- chunk_bdc80651af62_0003: lines 4982-7456
- chunk_77eaa840c3de_0004: lines 7457-9899
- chunk_79fb5fc70c16_0005: lines 9900-12288
- chunk_00e44a51068a_0006: lines 12289-15107
- chunk_cfcefbe88d85_0007: lines 15108-17798
- chunk_8727e766fff9_0008: lines 17799-20329
- chunk_d328b988631b_0009: lines 20330-22710
- chunk_c8ec9250d126_0010: lines 22711-25144
- chunk_051f5261a4fc_0011: lines 25145-27421
- chunk_91ad0f1f27a8_0012: lines 27422-29902
- chunk_75a6ebbdfed0_0013: lines 29903-32341
- chunk_6f8a8c16d60d_0014: lines 32342-34765
- chunk_a42e7f1a35a6_0015: lines 34766-37235
- chunk_6512bd8c5b5b_0016: lines 37236-38900

## Synthesized Findings

### chunk_2d3a85455f1b_0001 lines 1-2526

# Chunk Research: chunk_2d3a85455f1b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 1-2526

## Scope

This chunk is the opening slice of the generated NBIO 7.9.0 shift/mask header. It starts with the AMD MIT-style license, opens the `_nbio_7_9_0_SH_MASK_HEADER` include guard, and defines C preprocessor constants for register bitfield shifts and masks.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover NBIF/BIF system decode registers, downstream/root-complex/endpoint PCIe control registers, PF indirect access registers, core BIF control and doorbell/RAS/BACO/ring-buffer registers, RCC device and EPF0 registers, strap registers for BIF, downstream ports, and endpoint functions, PF mailbox/HDP/partition controls, EPF0 PF/VF decode controls, and the beginning of the GDC address-to-SDP control block. The chunk ends inside `GDC0_A2S_CNTL_SW2`, after its shift definitions and before its mask definitions.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define bit positions. `_MASK` constants define the already-shifted bit mask for the same field.
- These names are intended for token-pasting users such as `REG_GET_FIELD(value, reg, field)` and `REG_SET_FIELD(value, reg, field, field_val)`, which expand to `reg__field_MASK` and `reg__field__SHIFT` style symbols.
- This header supplies field layout only. Register offsets are supplied by the matching `nbio_7_9_0_offset.h` header.
- Many full-width registers use a single field at shift `0` with mask `0xFFFFFFFFL`, including PCIE index/data windows and scratch/mailbox data words. Narrow control fields use masks such as `0x00000001L`, multi-bit fields such as `0x00000C00L`, and high-bit fields such as `0x80000000L`.

Major visible register families include:

- `aid_nbio_nbif0_bif_bx_SYSDEC`: BIF PCIe index/data windows, high-index bytes, SBIOS/BIOS/driver/firmware scratch registers, GFX MMIO register CAM address/remap entries, CAM enable and completion registers.
- `aid_nbio_nbif0_rcc_dwn_dev0_BIFDEC1`: downstream PCIe reserved/scratch/control/config/RX/bus/cfg/strap registers, including hidden-register decode enables, FLR extension, immediate PMI disable, extended tag override, and MSI/memory/clock straps.
- `aid_nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`: downstream-port error, RX, link-speed/link-control, multifunction strap, and LTR message fields.
- `aid_nbio_nbif0_rcc_ep_dev0_BIFDEC1`: endpoint PCIe scratch/control/interrupt/status/RX/bus/cfg/TX/LTR/DPA/PME/requester/error/link-speed fields, including F0/F1 DPA substate power allocation arrays.
- `aid_nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF MM and RSMU indirect index/data/high-index fields.
- `aid_nbio_nbif0_bif_bx_BIFDEC1`: BIF bus coherency and traffic-class fields, MM indirect access control, resets, interrupt control, CLKREQ/PERST/PX pad controls, feature controls, HDP atomic limits, doorbell and RAS interrupt controls, FB enable, master/slave pending bits, BACO control and exit timers, GFX address LUTs, HDP flush remap addresses, BIF ring-buffer controls, mailbox index, and MP1 BACO interrupt bit.
- `aid_nbio_nbif0_rcc_dev0_BIFDEC1`: RCC error interrupt enable, BACO request disable bits, reset enables, VDM support, lane margining parameter fields, GPUIOV and host-VM controls, console IOV offsets/stride, peer register ranges, bus control and payload sizing, config apertures, XDMA bounds, feature/chicken bits, bus/devfunc lists, peer FB offsets, link controls, requester-ID restore, LTR latency, and arbitration fields.
- `aid_nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: four GFX MSI-X vector table entries plus pending-bit-array fields.
- `aid_nbio_nbif0_rcc_strap_BIFDEC1`: BIF global straps, downstream port straps, EPF0/EPF1 straps, PCIe capability controls, link-generation enables/disables, ACS/AER/ARI/LTR/OBFF/atomic/DPA/PASID/resize-BAR/MSI/MSI-X capability straps, BAR aperture sizing, SR-IOV mapping, GPUIOV VSEC fields, and power-management straps.
- `aid_nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF BME and atomic error logs, doorbell self-ring GPA aperture, HDP coherency flush/invalidate controls, GPU HDP flush request/done bitmaps for CP/SDMA/reserved engines, transaction-pending fields, mailbox transmit/receive buffers, mailbox control/interrupt bits, VM/HV mailbox fields, and compute/memory partition capabilities/status.
- `aid_nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: EPF0 RCC error log, doorbell aperture enable, config memsize/reserved, and IOV function identifier fields.
- `aid_nbio_nbif0_gdc_GDCDEC`: beginning of GDC A2S control registers for client lanes and software paths, including static virtual-channel controls, response mapping, ordering, steering, and WRR weight fields.

## Control Flow

There is no runtime control flow in this chunk. It influences control flow indirectly through compile-time macro expansion in NBIO and RAS driver code.

The typical consuming flow is:

1. A C source includes `nbio_7_9_0_offset.h` and `nbio_7_9_0_sh_mask.h`.
2. SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET` use `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` from the offset header to address hardware registers.
3. Field helpers such as `REG_GET_FIELD` and `REG_SET_FIELD` paste the register and field tokens into this header's `__SHIFT` and `_MASK` symbols.
4. The resulting value is read from, modified, or written to NBIO hardware.

Examples visible in consumers include `nbio_v7_9_get_rev_id()` extracting `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0__STRAP_ATI_REV_ID_DEV0_F0`, `nbio_v7_9_mc_access_enable()` writing `BIF_BX0_BIF_FB_EN__FB_READ_EN_MASK` and `BIF_BX0_BIF_FB_EN__FB_WRITE_EN_MASK`, and NBIO RAS code including this header while registering NBIF interrupt sources.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- Its constants describe hardware state layout for NBIO 7.9.0 registers.
- State affected by consumers includes PCIe root/endpoint behavior, hidden config-space decode, AER/error reporting, FLR/LTR/PME/link-state behavior, scratch and mailbox exchange, MM/RSMU indirect access, BIF ring-buffer operation, HDP coherency flush requests and completion polling, doorbell aperture and interrupt behavior, BACO entry/exit timing, GPUIOV/SR-IOV apertures, host bus/devfunc capture, peer FB offsets, MSI-X vectors, strap-reported PCIe capabilities, and partition capability/status reporting.
- Some bitfields are status/clear pairs or request/done pairs. For example doorbell/RAS interrupt fields include status and clear bits, BIF ring-buffer write pointer has overflow and overflow-clear fields, atomic/BME logs have clear bits, and HDP flush request/done registers use matching engine bitmaps.
- Full-width scratch/mailbox/index fields carry opaque firmware/BIOS/driver values. The header does not define those payload protocols.

## Dependencies

- Direct consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk's field definitions are not useful for MMIO access without the corresponding `reg*` offsets and `*_BASE_IDX` values.
- Register access depends on SOC15 macros in `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, and `WREG32_SOC15`.
- Field extraction and insertion depend on `REG_GET_FIELD` and `REG_SET_FIELD` in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`.
- Interrupt source IDs used beside these NBIO registers come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Several field groups are mirrored across neighboring generated NBIO headers such as `nbio_4_3_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`; the shared naming pattern supports common driver code, but this file remains the ASIC-specific contract for NBIO 7.9.0.

## Risks And Invariants

- The primary invariant is exact generated-register-map fidelity. A one-bit shift or mask error can silently modify the wrong hardware field.
- The token-pasting ABI is strict. Renaming `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0__STRAP_ATI_REV_ID_DEV0_F0_MASK`, for example, would break `REG_GET_FIELD(..., RCC_STRAP0_RCC_DEV0_EPF0_STRAP0, STRAP_ATI_REV_ID_DEV0_F0)` even if the numeric value stayed correct.
- Shift and mask pairs must remain consistent. For a field of width `n`, the mask must equal the unshifted width mask shifted by the `__SHIFT` value. This chunk ends before the `_MASK` lines for `GDC0_A2S_CNTL_SW2`, so chunk-local pair validation must allow that cross-chunk continuation.
- Some comment-only register names have no visible field macros in this chunk, such as `BIF_BX0_BIF_RLC_INTR_CNTL`, `BIF_BX0_BIF_VCE_INTR_CNTL`, `BIF_BX0_BIF_UVD_INTR_CNTL`, `BIF_BX0_CC_BIF_BX_PINSTRAP0`, and several EPF1 strap placeholders. A generator or checker must not assume every comment line is followed by defines.
- Several fields describe write-one-clear, status, lock, strap, or hardware-initialized controls. Generic read-modify-write use can be risky if consumers do not account for clear-on-write or lock semantics.
- Full-width `0xFFFFFFFFL` masks intentionally expose entire registers. Using them through field helpers is safe syntactically but gives no semantic validation of payload bits.
- This chunk opens the include guard but does not close it. The complete header continues far beyond line 2526, so this range is not a standalone compilable header.

## Unresolved Cross-Chunk References

- The remainder of `nbio_7_9_0_sh_mask.h` after line 2526 contains the missing `GDC0_A2S_CNTL_SW2` mask definitions, additional GDC/NBIO register fields, and the final `#endif`.
- The matching `nbio_7_9_0_offset.h` is outside this chunk; absolute register offsets and base-index pairings cannot be verified here.
- Field default values are not present in this chunk. Any reset/default-state analysis requires the matching generated default headers or hardware documentation.
- Runtime semantics for BIOS/driver/FW scratch payloads, VM/HV mailbox messages, GPUIOV VSEC contents, partition modes, and strap-derived capabilities are defined by consumers or firmware outside this chunk.
- The actual interrupt enable/disable/programming paths for RAS, doorbells, HDP flush, and BIF ring handling are outside this header. This chunk only exposes the bit layout those paths may use.


### chunk_9cb02ac74962_0002 lines 2527-4981

# Chunk Research: chunk_9cb02ac74962_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 2527-4981

## Scope

This chunk is a generated-style AMD NBIO 7.9.0 register bitfield header slice. It defines C preprocessor constants for field shifts and masks, not executable routines. The visible range contains 2,128 `#define` entries: 1,063 `_SHIFT` constants and 1,065 `_MASK` constants, covering about 324 register/comment groups.

The range begins inside `GDC0_A2S_CNTL_SW2`: the register comment and the first three shifts (`STATIC_VC_ENABLE`, `STATIC_VC_VALUE`, `FORCE_RSP_REORDER_EN`) are before the chunk. It ends inside `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`: only `DW4__SHIFT` is visible; the matching `DW4_MASK` is on the next line outside the chunk.

## APIs Defined In This Chunk

The public surface is a large set of macro constants named in the pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the low-bit position of a field within a register.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for that field.

Consumers normally combine these with register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, or similar AMDGPU macros. This header provides bit positions only; register addresses are in the paired `nbio_7_9_0_offset.h`.

### GDC0 / NGDC / S2A / A2S Control Fields

Lines 2527-2670 define internal NBIO/GDC control and arbitration fields:

- `GDC0_A2S_CNTL_SW2` covers write-chain disable, tag-enable controls, dynamic VC write-chain disable, and read/write weighted round-robin weights. The visible chunk includes the later shifts and all masks, but not the first three shift constants.
- `GDC0_A2S_TAG_ALLOC_0` and `_1` define tag allocation fields for VC0, VC1, VC3, and VC7 read/write paths.
- `GDC0_A2S_MISC_CNTL` exposes message block level, reserved non-posted write credit behavior, response reorder controls, continuous tag FIFO read disables, second-write-data read insertion, minimum read/write tag sets, and WRR large-mode controls.
- `GDC0_SHUB_REGS_IF_CTL` defines register-interface protection/drop controls for non-PF and VF accesses.
- `GDC0_NGDC_MGCG_CTRL`, `GDC0_NGDC_PG_MISC_CTRL`, `GDC0_NGDC_PGMST_CTRL`, and `GDC0_NGDC_PGSLV_CTRL` describe NBIO/GDC clock gating and power gating controls, hysteresis values, deep-sleep permissions, reference-clock-cycle settings, and idle hysteresis per clock domain.
- `GDC0_NBIF_GFX_DOORBELL_STATUS` exposes a 16-bit doorbell-sent status field.
- `GDC0_ATDMA_MISC_CNTL` and `GDC0_S2A_MISC_CNTL` define arbitration modes, VC weights, HDP performance disable, host completion behavior, and write-response arbitration controls.
- `GDC0_NGDC_RESERVED_0` and `_1` are full-width reserved fields.

### PCI Configuration Header And Standard Capabilities

Starting at line 2673, the file enters `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`. Lines 2674-3216 define masks and shifts for the device/function 0 endpoint configuration space:

- Identity and command/status registers: vendor ID, device ID, command enables (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`, `SERR_EN`, interrupt disable), status bits, revision/class fields, cache line size, latency, header type, BIST, BARs, CardBus CIS pointer, adapter/subsystem ID, ROM base, interrupt line/pin, min grant, and max latency.
- PCI power management: vendor capability list entries, `PMI_CAP`, and `PMI_STATUS_CNTL` fields for power state, PME enable/status, data select/scale, B2/B3 support, bus power, and PMI data.
- PCIe capability: `PCIE_CAP_LIST`, `PCIE_CAP`, device capability/control/status, link capability/control/status, second-generation device/link capability/control/status, MSI and MSI-X capability fields, message addresses/data/masks/pending bits, table/PBA BIR and offsets.
- Vendor-specific capability header: enhanced capability list and VSEC header fields, plus two scratch registers.

### PCIe VC, AER, Serial Number, Equalization, And Access Control

Lines 3217-3890 continue PCIe extended capability fields:

- Virtual Channel capability/control/status fields for port VC capability, VC arbitration tables, VC0 and VC1 resource capabilities, TC-to-VC mapping, VC enable, VC ID, and negotiation-pending status.
- Device serial number low/high doublewords.
- Advanced Error Reporting fields for uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log DW0-DW3, and TLP prefix log DW0-DW3.
- BAR enhanced capability fields for BAR1 through BAR6 capability/control, including BAR size supported, resize BAR size, and BAR enable.
- Power budget and Dynamic Power Allocation fields, including data select/data/capability and DPA latency/status/control/substate power allocation entries.
- Secondary PCIe capability fields including link control 3 and lane error status.
- Per-lane 8 GT/s equalization controls for lanes 0-15, each exposing downstream/upstream TX preset and RX preset-hint fields.
- Access Control Services capability/control fields, including source validation, translation blocking, P2P redirect, upstream forwarding, egress control, direct translated P2P, IO request blocking, target access controls, and unclaimed request redirect.
- Address Translation Services capability/control fields for invalidate queue depth, page-aligned request support, global invalidate, relaxed ordering, STU, and ATC enable.

### PRI, PASID, Multicast, LTR, ARI, SR-IOV, DLF, 16GT, 32GT

Lines 3891-4576 define additional PCIe extended capabilities:

- Page Request Interface: capability list, PRI enable/reset, response failure, unexpected group index, stopped status, PASID-required status, outstanding page request capacity, and allocation.
- PASID capability/control: execute permission, privileged mode, maximum PASID width, and corresponding enables.
- Multicast capability/control/address/receive/block fields, including group count, window size request, ECRC regeneration support, base addresses, receive masks, block-all masks, and untranslated-block masks.
- Latency Tolerance Reporting max snoop and no-snoop latency values/scales.
- ARI capability/control fields for MFVC/ACS function groups, next function number, function group selection, and enables.
- SR-IOV fields for capability/control/status, initial/total/current VFs, function dependency link, first VF offset, VF stride, VF device ID, supported/system page size, VF BAR0-BAR5, and migration state array offset.
- Data Link Feature capability/status fields for scaled flow control, data link feature exchange, and local/remote valid bits.
- PCIe 16 GT/s PHY capability fields: link capability/control/status, parity mismatch statuses, and per-lane 16 GT/s equalization control fields for lanes 0-15.
- PCIe margining capability and per-lane margining control/status fields for lanes 0-15.
- PCIe 32 GT/s link capability/control/status fields for highest-rate equalization bypass, no-equalization-needed, modified TS usage modes, equalization status phases, enhanced behavior control receipt, transmitter precoding, and precode request.

### GPU IOV Vendor-Specific Capability

Lines 4577-4981 define GPU IOV vendor-specific capability fields:

- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV` provide capability ID, version, next-pointer, VSEC ID, revision, and length fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_SRIOV_SHADOW` appears as a comment only in this chunk; no fields are defined between it and the interrupt-enable register comment.
- Interrupt enable/status fields expose HVVM mailbox transmit-ack and receive-valid bits.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_RESET_CONTROL` exposes `SOFT_PF_FLR`.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW0` defines a mailbox payload/control layout: VF index, transmit message data, transmit valid, receive message data, and receive acknowledge.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW1` maps transmit-ack and receive-valid bits for VF0-VF15.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_HVVM_MBOX_DW2` maps transmit-ack and receive-valid bits for VF16-VF30 plus PF transmit-ack and PF receive-valid.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_CONTEXT`, `TOTAL_FB`, `REGION`, and `P2P_OVER_XGMI_ENABLE` define GPU IOV context location/offset/size, frame-buffer availability/consumption, region size/offset, and XGMI peer-to-peer enablement.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_VF0_FB` through `VF30_FB` define per-VF framebuffer size and offset fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_OFFSETS` through `OFFSETS4` define scheduler offsets for VCN0-VCN11 and GFX0-GFX7.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW0` through `_DW3` define full 32-bit scheduler doubleword fields. `_DW4` begins at line 4980, but only the shift constant is visible in this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only effective flow is preprocessor symbol availability:

- Include guards for the full file are outside this range.
- Each register comment introduces a cluster of `_SHIFT` constants followed by matching `_MASK` constants.
- Downstream C code includes this header and relies on macro expansion to encode or decode hardware register fields.
- Real runtime behavior occurs in consumers that read, write, poll, or compose MMIO/config-space values using these macros.

The naming convention encodes a data-flow contract: a field's `_SHIFT` and `_MASK` must refer to the same bit slice, and the register prefix must match a register offset macro in `nbio_7_9_0_offset.h` for direct access.

## State And Data Effects

This header has no direct state, storage, functions, or side effects. It only contributes compile-time constants.

When consumed by driver code, these constants can affect hardware-visible state because they select exact bits in NBIO, PCIe, SR-IOV, AER, power-management, clock-gating, doorbell, GPU IOV, and virtualization registers. Important state domains represented by the chunk include:

- NBIO/GDC arbitration, tag allocation, response reordering, power gating, and clock gating.
- PCI command/status, BAR, MSI/MSI-X, PM, PCIe link, device control, VC, AER, ACS, ATS, PRI, PASID, SR-IOV, DLF, margining, equalization, and 16/32 GT/s link state.
- GPU IOV mailbox handshakes, PF/VF reset control, framebuffer partitioning, scheduler offsets, and VF/PF mailbox valid/ack bits.

Because the macros are bare numeric constants, the header itself does not enforce access width, read-only/write-only policy, write-one-to-clear behavior, sequencing, or privilege restrictions.

## Dependencies

- `nbio_7_9_0_offset.h` supplies the register address macros that pair with these shift/mask constants. Examples visible outside this chunk include `regGDC0_A2S_CNTL_SW2`, `cfgBIF_CFG_DEV0_EPF0_COMMAND`, `cfgPCIE_SRIOV_CONTROL`, and `cfgPCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` include both the offset and shift/mask headers for this IP version.
- The AMDGPU register helper macros and SOC15 access layer are required to turn these constants into reads/writes or field extraction/insertion. Typical helper dependencies include `REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.
- The field meanings depend on AMD NBIO 7.9.0 hardware register specifications and PCIe capability definitions. The header does not contain semantic documentation beyond register and field names.
- Similar generated headers for other NBIO/BIF versions provide comparable names with potentially different masks, shifts, or available registers; cross-version reuse must be checked rather than assumed.

## Risks And Invariants

- The chunk has partial boundary coverage. `GDC0_A2S_CNTL_SW2` cannot be fully reconstructed from this chunk alone because its comment and early shift constants are above line 2527. `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4` cannot be fully reconstructed because the mask is below line 4981.
- Shift/mask pair consistency is critical. A wrong bit position or mask silently corrupts MMIO/config-space field access at compile time and can produce hardware misconfiguration rather than a C type error.
- Many fields are in PCIe capability structures with standardized semantics. Incorrect writes to command, status, link control, MSI/MSI-X, AER, ACS, ATS, PRI, PASID, SR-IOV, or BAR fields can affect enumeration, DMA reachability, interrupt delivery, error handling, IOMMU translation, virtualization, and isolation.
- GPU IOV mailbox and VF framebuffer partition fields are virtualization-sensitive. Misinterpreting `VF*_FB`, HVVM mailbox ack/valid bits, `SOFT_PF_FLR`, or scheduler offsets could break PF/VF coordination or expose isolation bugs.
- Repeated per-lane and per-VF patterns are easy to edit mechanically but hard to review manually. Off-by-one field names, copied masks, or missing fields could compile cleanly and only fail on specific lane/VF configurations.
- Reserved full-width fields (`GDC0_NGDC_RESERVED_0/1`) should not be treated as safe writable scratch space without external hardware documentation.
- The `L` suffix makes these constants long integer literals. Consumers should avoid assumptions about signedness or width beyond the intended 32-bit register field use.
- Comments such as `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_SRIOV_SHADOW` without visible field macros may indicate an intentionally empty register, reserved layout, or fields defined in another version. Consumers should verify against the offset/default headers and hardware spec before assuming no bits exist.

## Unresolved Cross-Chunk References

- Lines 2523-2526 contain the `GDC0_A2S_CNTL_SW2` register comment and the first three shift constants; they are outside this chunk but needed for a complete per-register report.
- Line 4982 contains `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4_MASK`; it is outside this chunk but needed to complete the last visible register.
- The full include guard, license block, earlier NBIO registers, later GPU IOV scheduler doublewords, and final `#endif` are outside this range.
- Register offsets, base indexes, and config-space aliases are in `nbio_7_9_0_offset.h`, not in this chunk.
- Reset/default values, if present for this IP block, are not visible in this chunk.
- Actual read/write call sites and sequencing rules live in the AMDGPU NBIO/RAS implementation files and in shared register helper macros, not in this header slice.


### chunk_bdc80651af62_0003 lines 4982-7456

# Chunk Research: chunk_bdc80651af62_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 4982-7456

## Overview

This chunk is a generated AMDGPU NBIO 7.9.0 register shift/mask header segment. It contains preprocessor APIs only: `#define` constants for register field bit shifts and masks. There are no functions, structs, executable statements, runtime branches, or local variables.

Within the requested range there are 2109 `#define` entries: 1054 `__SHIFT` definitions and 1055 `_MASK` definitions. The extra mask is because the chunk starts at line 4982 with the mask half of `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4`, whose shift half is immediately before the chunk at line 4981.

## API Surface

The exported API is the macro namespace consumed by NBIO 7.9 code after including `nbio/nbio_7_9_0_sh_mask.h`. Direct include consumers found in this tree are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c`
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`

The chunk defines field-access constants for these major register families:

- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD*SCH_DW*`: schedule descriptor dwords for UVD/VCN-like GPU IOV blocks. This chunk covers the tail of `UVD0SCH_DW4`, `UVD0SCH_DW5` through `UVD11SCH_DW8`, with each dword exposed as a full 32-bit `DWn` field using shift `0x0` and mask `0xFFFFFFFFL`.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_GFX*SCH_DW*`: schedule descriptor dwords for GFX GPU IOV blocks. This chunk covers `GFX0SCH_DW0` through `GFX7SCH_DW8`, again as full 32-bit dword fields.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENG*_INTR_ENABLE` and `*_INTR_STATUS`: bit assignments for GPU IOV engine interrupt enable/status registers. The fields cover command completion, self-recovered hang, FLR-needed hang, and VM busy transition events for engine lanes A0-A7 and B0-B11 as visible in this chunk. Comment-only labels for `ENGA_A8_15_*` appear without field definitions in this range.
- `BIF_CFG_DEV0_EPF1_*`: PCI/PCIe endpoint-function configuration-space field masks for device 0 EPF1, starting at the `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block. This includes standard PCI identity/configuration fields, BARs, power management, PCIe capability, MSI/MSI-X, vendor-specific enhanced capability, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, and ARI capability/control fields.
- `BIF_CFG_DEV0_RC0_*`: PCI/PCIe root-complex/bridge configuration-space field masks for device 0 RC0, starting at the `aid_nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` address block. This chunk covers standard bridge config fields, PM capability, PCIe capability, slot/root capability/control/status, PCIe capability 2/link 2 fields, and begins MSI fields through `MSI_MSG_ADDR_HI`.

The companion address offsets are not in this file; consumers normally pair these mask/shift macros with `cfg...` offset macros from the matching generated offset header, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`.

## Control Flow

There is no runtime control flow in the chunk. Compile-time behavior is limited to macro substitution:

- A register field value can be extracted by masking with `*_MASK` and shifting by `*__SHIFT`.
- A register field value can be constructed by shifting into position and applying the corresponding mask.
- The `//REGISTER_NAME` comments group definitions by hardware register but do not affect compilation.

The only sequencing visible is the generated register order. The chunk transitions from GPU IOV vendor-specific schedule and interrupt definitions into EPF1 config-space definitions, then into RC0 config-space definitions.

## State Model

The header does not own state. It describes hardware state encoded in NBIO/PCIe registers:

- Full-dword schedule registers expose opaque 32-bit state through `DW0`-`DW8` fields.
- GPU IOV interrupt enable registers describe writable enable bits for per-engine event reporting.
- GPU IOV interrupt status registers describe per-engine event status bits.
- EPF1 config-space fields describe endpoint identity, command/status, BARs, capability lists, PCIe link/device capabilities, MSI/MSI-X setup, AER status/masks/severity, ACS/PASID/ARI, DPA, and power-budget state.
- RC0 config-space fields describe bridge/root-port state, including bus numbering, IO/memory windows, bridge control, slot/root controls, link training/status, and MSI address/control state.

The macros use `L`-suffixed hexadecimal constants. Most masks fit in 16 or 32 bits; full-width fields use `0xFFFFFFFFL`.

## Dependencies

This chunk depends on the broader generated-register convention used throughout AMDGPU:

- Naming convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Offset/header pairing: these masks are meaningful only when combined with matching register offsets from `nbio_7_9_0_offset.h` or equivalent address accessors.
- Register-access helpers in AMDGPU are expected to know whether a given config-space register is 8, 16, or 32 bits wide. The mask header does not encode access width beyond the mask shape.
- PCI/PCIe architectural semantics are external: fields such as MSI, AER, ACS, PASID, ARI, DPA, slot/root controls, link status, and bridge windows follow PCIe register definitions, but this chunk only supplies bit positions.

The file-level include guard and copyright/header are outside this chunk; this slice assumes the surrounding header remains syntactically intact.

## Risks and Edge Cases

- Boundary split at start: line 4982 contains `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4_MASK`, but its matching `__SHIFT` definition is at line 4981 outside the chunk. Any per-chunk tooling that expects shift/mask pairs wholly inside the slice will see one unmatched mask.
- Boundary split at end: line 7456 ends with `BIF_CFG_DEV0_RC0_MSI_MSG_ADDR_HI__MSI_MSG_ADDR_HI_MASK`; the next RC0 MSI data and later capability fields continue after this chunk. A merged report must preserve that RC0 MSI definitions continue beyond line 7456.
- Comment-only register labels: `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_A8_15_INTR_ENABLE` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_A8_15_INTR_STATUS` appear as comments without corresponding shift/mask defines in this chunk, while B0-B11 and A0-A7 definitions are present. This may be intentional hardware-generation output, but consumers should not assume fields exist for every comment label.
- Duplicate address-block names appear elsewhere in the same generated file: `aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and `aid_nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` occur again later in the file. This chunk alone does not establish whether the later occurrences represent another instance, generated aliasing, or repeated bank definitions.
- Several PCIe error-mask registers have mechanically generated names ending in `_MASK_MASK` because the field name itself ends with `MASK`. This is expected for this style but can confuse ad hoc string processing.
- Full-width masks using `0xFFFFFFFFL` should be handled with unsigned-aware register code. On platforms where `long` width/sign behavior matters, downstream code should avoid signed comparisons or sign-extending intermediate values.

## Unresolved Cross-Chunk References

- Lines before 4982 define the earlier GPU IOV schedule fields, including the missing `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD0SCH_DW4__DW4__SHIFT` and the preceding offset fields that describe where UVD/GFX schedule blocks reside.
- Lines after 7456 continue the RC0 MSI block with message data/ext-data fields and likely additional RC0 enhanced capabilities.
- Later chunks are needed to resolve why EPF1 and RC address-block labels repeat later in this generated header and whether repeated names are separate hardware instances, aliases, or generator duplication.
- Source users in `nbio_v7_9.c` and `amdgpu_ras_nbio_v7_9.c` determine which of these many field macros are actually read or written at runtime; this chunk only exposes the constants.


### chunk_77eaa840c3de_0004 lines 7457-9899

# Chunk Research: chunk_77eaa840c3de_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 7457-9899

## Scope

This chunk is a generated NBIO 7.9.0 ASIC register field-mask header slice. It exports C preprocessor macros only: `__SHIFT` bit offsets and `_MASK` masks for PCI/PCIe configuration-space fields. There are no functions, structs, branches, loops, locks, or direct MMIO/config-space accesses in this range.

The range starts at the root-complex `BIF_CFG_DEV0_RC0_MSI_MSG_DATA` fields and continues through RC0 PCIe capabilities, AER, equalization, margining, and 32GT link fields. At line 8501 it switches address blocks to `aid_nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, then covers endpoint function `BIF_CFG_DEV0_EPF0_0` base PCI config fields, PCIe/PMI/MSI/MSI-X capabilities, AER, BAR, power, DPA, ACS, ATS, PRI, PASID, multicast, LTR, ARI, and SR-IOV fields. The chunk ends at the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` register comment; its shift/mask definitions are outside the requested line range.

## Exported APIs and Macro Families

- RC0 MSI and subsystem/vendor fields expose MSI data variants, SSID capability list fields, subsystem vendor ID, and subsystem ID.
- RC0 vendor-specific and virtual-channel macros define enhanced capability list headers, VSEC header/length/revision, scratch registers, port VC capability/control/status, and VC0/VC1 resource capability/control/status fields.
- RC0 device serial number and AER macros cover serial-number low/high dwords, uncorrectable/correctable error status, masks, severity, ECRC controls, header/TLP-prefix logs, root error command/status, and error source IDs.
- RC0 secondary PCIe, link equalization, data-link feature, 16GT PHY, margining, and 32GT link macros describe link control/status, lane error status, per-lane equalization controls for lanes 0-15, 16GT lane controls, lane margining control/status for lanes 0-15, and 32GT link capability/control/status.
- EPF0 base PCI configuration macros expose vendor/device IDs, command/status bits, revision/class/header/BIST fields, BARs 1-6, CardBus CIS pointer, subsystem adapter IDs, ROM BAR fields, capability pointer, interrupt line/pin, latency/grant, and a vendor capability header.
- EPF0 PMI and PCIe base capability macros cover power-management capabilities/status/control, PCIe capability header, device capability/control/status, link capability/control/status, PCIe capability 2 controls/status, and link capability/control/status 2.
- EPF0 interrupt capability macros cover MSI, MSI-X, message address/data, extended data, mask/pending bitmaps, MSI-X table, and PBA BIR/offset fields.
- EPF0 extended capability groups repeat several RC0 concepts for endpoint context: vendor-specific VSEC, virtual channels, device serial number, AER, TLP prefix logs, secondary/link equalization, ACS, and per-lane equalization controls.
- EPF0 BAR, power, and DPA macros cover BAR1-BAR6 aperture/control-style fields, power budgeting data selection/data/capability, dynamic power allocation capabilities, latency indicator, current/controlled substate, and substate power allocations 0-7.
- EPF0 ATS/PRI/PASID/multicast/LTR/ARI/SR-IOV macros describe address translation services, page request interface, PASID capabilities and enables, multicast group/address/blocking registers, latency tolerance reporting, alternative routing-ID interpretation, and SR-IOV VF enable/count/stride/function dependency fields.

## Control Flow and Programming Model

This header has no executable control flow. The visible programming model is implicit in the register-field naming:

- Capability-list fields (`CAP_ID`, `CAP_VER`, `NEXT_PTR`, and legacy `NEXT_PTR`) describe linked PCI/PCIe capability discovery state. Driver code elsewhere combines these masks with companion offset macros to parse or program capability space.
- Control/status pairs define the standard read-modify-write and poll/readback flow: enable a feature in `*_CNTL` or `*_CONTROL`, observe negotiated or latched state in `*_STATUS`, and preserve unrelated bits via the generated masks.
- Error-reporting registers expose AER handling flow: uncorrectable/correctable status bits are masked or classified by companion mask/severity fields, root reporting is enabled with root error command bits, and captured headers/source IDs are read from log registers.
- Link management fields imply sequences for PCIe training and equalization: set target speed or equalization controls, request retraining/equalization, observe link-training/status/equalization-complete bits, and inspect lane error or per-lane preset state.
- Interrupt configuration follows PCI MSI/MSI-X programming structure: capability/control fields gate MSI/MSI-X operation, address/data fields hold message routing, and mask/pending/table/PBA fields represent per-vector state.
- Virtualization and IOMMU-facing features are staged by capability and enable fields: ACS, ATS, PRI, PASID, ARI, and SR-IOV expose supported capabilities plus explicit control bits for enabling translation, page requests, PASID permissions, ARI grouping, VF memory-space enable, and VF counts.

## State Represented

The macros represent hardware/configuration-space bit layouts rather than software-owned state. Visible state categories include:

- Root-complex PCIe configuration state for MSI data, SSID, vendor-specific capabilities, virtual-channel arbitration/resource mapping, serial number, AER, root error reporting, secondary PCIe link/equalization, data-link feature status, 16GT and 32GT link operation, and per-lane margin/equalization state.
- Endpoint identity and enumeration state for vendor/device IDs, class/revision, command/status, BARs, ROM BAR validation/details, capability pointers, interrupt routing pins/lines, and subsystem IDs.
- Endpoint power-management state for PMI power state/PME/data fields, PCIe ASPM/link power controls, power budgeting records, dynamic power allocation substates, and LTR latency values.
- Endpoint PCIe transaction-control state for maximum payload/read request size, relaxed ordering, no-snoop, extended tags, completion timeout, atomic operations, ID-based ordering, ten-bit tags, end-to-end TLP prefixes, FLR initiation, and emergency power-reduction indicators.
- Interrupt state for MSI/MSI-X enablement, multi-message controls, 64-bit and extended-message data support, vector masks, pending bits, MSI-X table offset/BIR, and PBA offset/BIR.
- Error state for correctable/uncorrectable AER conditions including DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, atomic/TLP-prefix blocking, replay/link-layer errors, and header-log overflow.
- PCIe fabric/security/translation state for ACS source validation, translation blocking, P2P redirect controls, egress control/vector fields, ATS invalidation and ATC enable, PRI enable/reset/status/capacity/allocation, PASID width and permission controls, multicast windows and blocking masks, and ARI function grouping.
- SR-IOV state for VF migration capability/status, VF enable, VF memory-space enable, ARI hierarchy behavior, ten-bit tag requester support/enable, initial/total/current VF counts, function dependency link, first VF offset, and VF stride.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the generated AMD ASIC register naming convention. It is meant to be consumed with companion NBIO 7.9.0 register offset/base-index headers that provide the actual config-space or MMIO addresses for each `BIF_CFG_DEV0_RC0_*` and `BIF_CFG_DEV0_EPF0_0_*` register.

Consumers are AMDGPU/NBIO and PCIe-related register-access helpers that compose values using a register address, field mask, and shift. The field macros do not define enumerated values, reset defaults, access permissions, write-one-to-clear behavior, locking, ordering constraints, or the firmware/PCI-core ownership boundaries for each register.

## Risks

- The chunk begins after the RC0 MSI capability header/control/address fields. A reader using only this chunk would miss the start of the RC0 MSI programming context.
- The address block changes at line 8501 from RC0/root-complex-style names to EPF0 endpoint-function names. Generated documentation or code should not merge these namespaces as one register bank.
- The chunk ends on the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` comment without the associated `__SHIFT` and `_MASK` macros, so that register is only a cross-chunk boundary marker here.
- Many fields are PCIe capability, control, status, mask, severity, or clear/ack fields. The macros alone do not identify side effects such as write-one-to-clear status bits, sticky error latches, FLR-triggering bits, retrain/equalization triggers, or SR-IOV enable sequencing.
- Several repeated per-lane/per-capability layouts invite copy/paste drift. RC0 and EPF0 AER/VC/equalization fields look structurally similar but belong to different functions and should be validated against the companion offsets before reuse.
- Incorrect shifts or masks in this generated header can corrupt neighboring configuration bits, potentially breaking PCI enumeration, link training, error reporting, MSI/MSI-X delivery, ATS/PRI/PASID operation, or SR-IOV VF exposure.
- Full-width masks such as BARs, header logs, multicast masks, PRI capacities, and MSI pending/mask registers still require semantic interpretation from PCIe specs and surrounding driver code; field width does not imply legal values or safe write patterns.

## Unresolved Cross-Chunk References

- Lines before 7457 contain the beginning of the RC0 MSI capability block, including the capability list, message control, and message address fields needed for a complete RC0 MSI description.
- Earlier chunks likely define the RC0 PCIe device/link base capability fields preceding MSI, which are needed to understand the full RC0 root-complex configuration-space layout.
- Lines after 9899 define `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` shift/mask fields and continue the SR-IOV capability with supported/system page size, VF BARs, migration-state array offset, and following endpoint extended capabilities.
- Companion `nbio_7_9_0_offset.h` or equivalent generated address headers are required to bind these field masks to actual registers and to distinguish address spaces and instances.
- Driver sources outside this header are required to resolve feature ownership and sequencing, including PCI core versus AMDGPU writes, SR-IOV VF creation order, ATS/PRI/PASID interaction with IOMMU code, AER status clear semantics, and link retraining/equalization policy.


### chunk_79fb5fc70c16_0005 lines 9900-12288

# Chunk Research: chunk_79fb5fc70c16_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 9900-12288

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header segment. It contains only C preprocessor `#define` constants and register-name comments; it defines no functions, structs, enums, storage, includes, or executable statements.

The range starts inside the `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` definition, continues through EPF0 PCIe SR-IOV, data-link-feature, 16 GT/s and 32 GT/s link, lane equalization, lane margining, and GPUIOV vendor-specific registers, then switches at `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` to EPF1 PCI configuration-space field masks. It ends inside `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`.

Major visible areas:

- EPF0 SR-IOV capability fields for VF device ID, supported/system page sizes, VF BAR base addresses, and VF migration-state array offset.
- EPF0 PCIe extended capability list headers and link feature/status groups for DLF, 16 GT/s PHY/link status, 16-lane equalization presets, margining control/status per lane, and 32 GT/s link status.
- EPF0 GPUIOV vendor-specific capability fields: VSEC header, SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox bits, context and framebuffer partition fields, per-VF framebuffer size/offset entries, offset registers, scheduler scratch DWORDs for UVD and GFX instances, and engine interrupt enable/status masks.
- EPF1 PCI config header and capability fields: vendor/device IDs, command/status, class/revision/header/BIST fields, BARs, ROM and capability pointers, power-management and PCIe capabilities, MSI/MSI-X, vendor-specific capability fields, and the beginning of Advanced Error Reporting uncorrectable error status/mask/severity fields.

## APIs And Macro Surface

The public surface is macro-only. Field constants use the generated AMD register convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these field constants with matching register offsets from sibling NBIO 7.9.0 offset/address headers, then use AMDGPU register helpers or local bitfield operations to compose, update, and extract register values.

Visible EPF0 macro families include:

- `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_*`: SR-IOV VF identifiers, page-size registers, VF BAR base address fields, and VF migration-state array BIR/offset fields.
- `BIF_CFG_DEV0_EPF0_0_*DLF*`, `*_PCIE_PHY_16GT_*`, `*_LINK_*_16GT`, and `*_LINK_*_32GT`: extended capability list IDs, versions, next pointers, link status bits, parity mismatch status, and link equalization request/completion signals.
- `BIF_CFG_DEV0_EPF0_0_LANE_[0-15]_EQUALIZATION_CNTL_16GT`: repeated downstream/upstream 16 GT/s transmit preset fields for all 16 lanes.
- `BIF_CFG_DEV0_EPF0_0_LANE_[0-15]_MARGINING_LANE_{CNTL,STATUS}`: repeated receiver-number, margin-type, usage-model, and payload fields for all 16 lanes.
- `BIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV*`: GPUIOV VSEC header, mailbox, context, framebuffer accounting, VF framebuffer allocation, scheduler, and engine interrupt fields.

Visible EPF1 macro families include:

- `BIF_CFG_DEV0_EPF1_0_{VENDOR_ID,DEVICE_ID,COMMAND,STATUS,...}`: conventional PCI config-space header fields.
- `BIF_CFG_DEV0_EPF1_0_{PMI,PCIE}_*`: power-management and PCIe capability-list, device, link, and secondary capability fields.
- `BIF_CFG_DEV0_EPF1_0_MSI*` and `BIF_CFG_DEV0_EPF1_0_MSIX*`: MSI/MSI-X control, address, data, mask, pending, table, and PBA fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VENDOR_SPECIFIC*`: generic VSEC list/header and scratch fields.
- `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_{STATUS,MASK,SEVERITY}`: AER uncorrectable error status, mask, and severity fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned TLP egress blocked conditions.

## Control Flow

There is no runtime control flow in this chunk. All behavior is implied by hardware register naming and by external driver code that reads or writes these fields.

The visible programming flows are:

- SR-IOV setup code can discover or program VF counts and layout using previous adjacent fields, then use this chunk's VF device ID, VF BAR base address, supported/system page size, and migration-state offset masks.
- PCIe link-management code can read data-link feature status, 16 GT/s and 32 GT/s link equalization completion/request bits, parity mismatch status, per-lane 16 GT/s equalization presets, and lane margining ready/status fields.
- GPUIOV virtualization code can coordinate PF/VF state through HVVM mailbox transfer-acknowledge and receive-valid bits, allocate or report framebuffer slices per VF, publish context/region information, toggle P2P-over-XGMI enables, and monitor command-complete/hang/FLR/vm-busy interrupt state per engine group.
- EPF1 enumeration and configuration code can use the header, BAR, PM, PCIe, MSI, MSI-X, and VSEC masks to expose or configure a second endpoint function.
- AER handling code can classify uncorrectable PCIe errors by reading status, suppressing selected reports through mask bits, and assigning fatal/nonfatal treatment through severity bits. The severity register is only partially visible in this chunk.

## State Represented

The chunk models bit-level state for two address areas:

- EPF0 virtualization and link state: SR-IOV VF BAR/page/migration metadata, data-link feature support/valid flags, PCIe 16 GT/s and 32 GT/s equalization state, per-lane transmit presets, and lane margining control/status payloads.
- EPF0 GPUIOV state: VSEC list/header metadata, SR-IOV shadow state, GPUIOV interrupt enable/status bits, reset control, mailbox transfer/receive-valid bits for VF0-VF30 and PF, context size/location/offset, total framebuffer available/consumed, framebuffer region counts, P2P-over-XGMI enables, per-VF framebuffer allocation, scheduler DWORD payloads, and per-engine interrupt enable/status bits for command completion, self-recovered hangs, FLR-needed hangs, and VM-busy transitions.
- EPF1 PCI config state: identity, command enables, status flags, class code, BAR address fields, ROM enable/base, capability pointers, interrupt routing, PM capability/status/control, PCIe device/link capability and control/status fields, MSI/MSI-X state, VSEC scratch fields, and AER uncorrectable error status/mask/severity bits.

Many masks cover whole 16-bit or 32-bit fields, while capability headers split standard PCIe fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR`. Repeated lane, VF, UVD, GFX, ENGA, and ENGB groups are mechanically indexed in the macro names rather than represented as arrays.

## Dependencies

This header fragment depends on the generated AMD ASIC register ecosystem:

- Matching NBIO 7.9.0 offset/address definitions are required to turn these field masks into actual MMIO or config-space accesses.
- Consumer code must use the same generated naming convention and bitfield helpers to combine masks and shifts correctly.
- Correct semantics depend on the NBIO 7.9.0 hardware specification and the generator inputs that produced this `*_sh_mask.h` file and the corresponding offset header.
- Adjacent chunks are required to complete the partial registers at the start and end of this range and to understand the immediately preceding EPF0 SR-IOV fields.

No local type, function, include, or global data dependency is introduced by this chunk itself.

## Risks

- The line range starts at the first `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID` `#define`, while the register comment is on line 9899 outside this chunk. A merged report should not treat that register as missing its header.
- The line range ends after only one shift definition for `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`; the remaining severity shifts and all severity masks are in the next chunk.
- Several fields likely have write-sensitive semantics that the header cannot encode: `_STATUS`, `_MASK`, `_INTR_ENABLE`, `_INTR_STATUS`, `_RESET_CONTROL`, mailbox valid/ack bits, and AER status bits may be read-only, write-one-to-clear, self-clearing, or firmware-owned depending on hardware documentation.
- GPUIOV fields expose virtualization controls for reset, mailbox handshakes, per-VF framebuffer allocation, P2P-over-XGMI, and engine hang/FLR notifications. Misprogramming these fields could affect VF isolation, reset behavior, interrupt routing, or guest-visible resource accounting.
- Repeated lane, VF, UVD, GFX, ENGA, and ENGB macro blocks are highly mechanical. A generator or copy/paste mismatch would compile cleanly but could map a field to the wrong bit for one lane, VF, or engine group.
- Full-width `0xFFFFFFFFL` masks appear alongside narrower 16-bit masks. Consumers must use the correct register access width and preserve reserved bits where required.
- This header gives bit positions only, not legal encodings. Multi-bit fields such as page sizes, BAR bases, margin types, payloads, capability pointers, link widths/speeds, framebuffer sizes/offsets, and AER severity policy need external specification or consumer-side validation.
- EPF0 and EPF1 fields share similar PCIe capability names with different prefixes. Accidental use of an EPF0 mask with an EPF1 offset, or the reverse, would not be caught by the C preprocessor.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the EPF0 SR-IOV capability fields immediately before `VF_DEVICE_ID`, including VF counts, first VF offset, VF stride, and the missing register comment for `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_VF_DEVICE_ID`.
- Previous chunk: needed to determine the complete SR-IOV setup context leading into the VF BAR/page-size and migration-state definitions visible here.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY` and any subsequent EPF1 AER corrected-error, root-error, or extended capability fields.
- Adjacent generated offset headers: needed to map `BIF_CFG_DEV0_EPF0_0_*` and `BIF_CFG_DEV0_EPF1_0_*` masks to register addresses and to confirm access width.
- External AMDGPU NBIO/virtualization consumers: needed to establish which GPUIOV mailbox, reset, framebuffer, scheduler, and interrupt fields are actively used by the driver or firmware interface.


### chunk_00e44a51068a_0006 lines 12289-15107

# Chunk Research: chunk_00e44a51068a_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 12289-15107

## Scope

This chunk is a generated AMD NBIO 7.9.0 ASIC register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The range defines 2,036 `#define` macros and 771 comment lines for PCIe capability fields, RCC/NBIF control fields, PFC sticky-restore fields, and the beginning of a large MSI-X table.

The chunk starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY`: the `DLP_ERR_SEVERITY__SHIFT` macro is just before the range, while the rest of the severity shifts and all visible severity masks are inside this chunk. It ends in the middle of `PCIEMSIX_VECT162_CONTROL`: the visible line defines `MASK_BIT__SHIFT`, while the matching `MASK_BIT_MASK` is on the next line outside the range.

## APIs And Register Families

The exported API is the macro namespace made available to AMDGPU/NBIO register access code. Each register field normally has two macros:

- `<REGISTER>__<FIELD>__SHIFT`, the least-significant bit position for the field.
- `<REGISTER>__<FIELD>_MASK`, the bit mask for extracting or updating the field.

The first visible family covers `BIF_CFG_DEV0_EPF1_0_PCIE_*` extended PCIe configuration fields for endpoint function `DEV0_EPF1_0`. It includes Advanced Error Reporting fields, corrected/uncorrected error status and masks, header logs, TLP prefix logs, enhanced capability list fields, BAR sizing/control, power budgeting, Dynamic Power Allocation, ACS, PASID, and ARI capability/control fields.

The RCC/NBIF families begin at `aid_nbio_nbif0_rcc_dev0_RCCPORTDEC` and define fields for root-complex and endpoint/downstream PCIe behavior:

- `RCC_DEV0_1_*` root-complex controls for vendor-defined message support, PMI gating, error logging, payload/read-request sizing policy, link-down handling, PME/LTR controls, requester ID restore, memory-hub arbitration, and PCIe lane margining parameters.
- `RCC_EP_DEV0_1_*` endpoint controls for scratch/state fields, unsupported-request handling, interrupt enable/status bits, LTR and TX controls, DPA capability/substate fields, PME, requester IDs, AER header log timers, RX ignore/disable controls, and link speed straps through Gen5.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*` downstream-port fields for reserved/scratch registers, hidden register decode, FLR extension, bus control, straps, error reporting clears, link speed straps, link bandwidth notification controls, and LTR message information from the endpoint.
- `RCC_PFC_AMDGFX_*` PFC fields for LTR latency values/scales/requirements, PME restore state, sticky AER restore status, restored TLP header/prefix logs, and auxiliary power override bits.

The final family is `aid_nbio_nbif0_pciemsix_0_usb_MSIXTDEC`, a repeated MSI-X vector-table field definition block. Within this chunk it covers complete vectors `PCIEMSIX_VECT0` through `PCIEMSIX_VECT161` and the first three field groups plus one partial control macro for vector 162. Each complete vector has the same four registers:

- `ADDR_LO`: `MSG_ADDR_LO` starts at bit 2 and uses mask `0xFFFFFFFC`.
- `ADDR_HI`: `MSG_ADDR_HI` covers the full 32-bit word.
- `MSG_DATA`: `MSG_DATA` covers the full 32-bit word.
- `CONTROL`: `MASK_BIT` is bit 0.

## Control Flow

There is no runtime control flow. The declarative pattern is:

1. A comment names the register or hardware address block.
2. One or more `__SHIFT` macros define bit positions.
3. Matching `_MASK` macros define field widths and placement.
4. Repeated register instances use the same field layout under different prefixes, especially BAR1-BAR6, DPA substate power allocations 0-7, endpoint/downstream link-speed controls, sticky TLP header restores, and MSI-X vectors.

Consumers create runtime behavior elsewhere by including this header and combining these masks/shifts with register offsets from related `*_offset.h` headers and AMDGPU register access helpers.

## State

This header has no mutable state. Its compile-time state is the set of preprocessor symbols injected into each translation unit that includes it. The encoded hardware state includes:

- PCIe AER status, mask, severity, and log field layouts for corrected and uncorrected errors.
- Capability-list field layouts shared by BAR, power-budget, DPA, ACS, PASID, and ARI capability records.
- Endpoint and downstream-port policy bits for error reporting, invalid or unsupported request handling, LTR, PME, requester ID restoration, PCIe link speed support, hidden configuration decode, and FLR behavior.
- PFC sticky-restore fields that preserve or restore selected AER status and TLP header/prefix log values.
- MSI-X message address, data, and mask-bit fields for vector entries 0-162 as far as this chunk reaches.

Many fields are full 32-bit pass-through values, for example TLP header logs, prefix logs, scratch/reserved registers, restored header words, and MSI-X high address/message data registers. Other fields are single-bit controls, while several multi-bit fields encode sizes, function numbers, latency scales, substate values, link-margining parameters, or PCIe payload/read-request sizes.

## Dependencies

This chunk depends on the surrounding generated header and AMDGPU register conventions:

- Earlier lines provide the file guard, generated metadata, previous register families, and the missing first `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY__DLP_ERR_SEVERITY__SHIFT` line.
- Later lines continue the MSI-X vector table, beginning with the missing `PCIEMSIX_VECT162_CONTROL__MASK_BIT_MASK` macro.
- Register offset headers, likely neighboring NBIO `*_offset.h` files, are required to map these field masks onto actual MMIO/config-space addresses.
- AMDGPU bitfield helpers or open-coded mask/shift operations are responsible for applying these macros; this header does not define accessors.
- Hardware semantics such as reset values, write-one-to-clear behavior, side effects, and access permissions are not encoded here and must come from the hardware register database or driver call sites.

## Risks And Edge Cases

- The line range is boundary-partial at both ends. A consumer or merged report must not treat `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY` or `PCIEMSIX_VECT162_CONTROL` as complete when only this chunk is considered.
- The macro naming convention creates visually awkward names such as `*_MASK_MASK` for fields whose hardware name already ends in `MASK`. This is intentional in generated AMD headers, but ad hoc parsers may misclassify these symbols.
- Some constants are 16-bit-looking masks such as `0x001FL` or `0xFFL`, while most are 32-bit-looking masks. Code should not infer register width solely from formatting.
- Several fields are security- or isolation-relevant, including ACS controls, PASID controls, requester ID restore, hidden register decode, peer-to-peer controls, invalid PASID handling, and memory target access controls. Incorrect mask/shift use can alter PCIe isolation or DMA behavior.
- MSI-X vector macros are highly repetitive. Manual edits or generator drift could introduce a single-vector inconsistency that compiles cleanly but routes interrupts incorrectly.
- Multi-bit policy fields such as payload size, read request size, DPA substate, LTR latency, and margining parameters require valid encoded values from elsewhere; these macros do not validate ranges beyond bit placement.

## Unresolved Cross-Chunk References

- The include guard, file generation provenance, and earlier NBIO register field families are outside this chunk.
- The first field shift for `BIF_CFG_DEV0_EPF1_0_PCIE_UNCORR_ERR_SEVERITY__DLP_ERR_SEVERITY` is immediately before this range, while its mask is inside this range.
- The MSI-X table continues after this chunk. At minimum, `PCIEMSIX_VECT162_CONTROL__MASK_BIT_MASK` is required to complete the vector 162 control field, and subsequent vector definitions likely follow.
- Related register offset definitions and base-index mappings are in other generated headers and are necessary to perform actual register reads/writes.
- Driver call sites that decide when these fields are read, written, cleared, or preserved are outside this generated mask header.


### chunk_cfcefbe88d85_0007 lines 15108-17798

# Chunk Research: chunk_cfcefbe88d85_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 15108-17798

## Scope

This chunk is a generated AMD NBIO 7.9.0 shift/mask header slice. It contains C preprocessor constants and register-name comments only: no functions, structs, enums, executable statements, includes, or include-guard boundaries are visible in the requested range.

The range begins in the middle of the MSI-X table vector sequence: line 15108 is the `_MASK` half of `PCIEMSIX_VECT162_CONTROL__MASK_BIT`, whose register comment and shift macro are immediately before the chunk. The range then covers MSI-X vectors 163 through 255, the MSI-X PBA and SWUS SUM indirection registers, a large RCC strap section, BIF reset/status/mask controls, BIF miscellaneous doorbell and BIOS strap controls, and the beginning of a VF base-address table. The range ends at `//AID2_XCC0_VF5_BASE_ADDR` on line 17798, before that register's shift and mask constants.

Within the requested lines there are 2,083 `#define` lines: 1,041 `__SHIFT` constants and 1,042 `_MASK` constants. The count is uneven because both chunk boundaries split register groups. There are 598 visible `//` comment markers, including 5 address-block markers.

## APIs And Macro Surface

The public surface is generated register-field metadata. Names follow the local AMDGPU convention:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

Consumers pair these field constants with matching register offsets from `nbio_7_9_0_offset.h` and field helper macros such as `REG_GET_FIELD`, `REG_SET_FIELD`, `REG_FIELD_SHIFT`, and `REG_FIELD_MASK`. The macros expose bit positions and masks only; they do not encode register addresses, access sizes, reset values, mutability, or write semantics.

Major visible macro families are:

- `PCIEMSIX_VECT163_*` through `PCIEMSIX_VECT255_*`, plus the trailing mask for `PCIEMSIX_VECT162_CONTROL`. Each complete vector has `ADDR_LO.MSG_ADDR_LO` at bits 31:2, `ADDR_HI.MSG_ADDR_HI` over all 32 bits, `MSG_DATA.MSG_DATA` over all 32 bits, and `CONTROL.MASK_BIT` at bit 0.
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`, each exposing a 32-bit pending-bit array dword field.
- `SUM_INDEX`, `SUM_DATA`, and `SUM_INDEX_HI`, exposing 32-bit indirect software/SWUS access fields.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`, containing downstream/root-port strap fields for device IDs, subsystem IDs, PCIe capability enables, link width/speed, link latencies, payload support, power-budget data, ACS, VC, LTR, equalization presets, modified TS support, RTR timing, DOE, and error/logging capabilities.
- Empty comment-only placeholders for `RCC_DEV1_PORT_STRAP0` through `RCC_DEV2_PORT_STRAP14`; no shift/mask constants are present for those registers inside this chunk.
- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`, containing global BIF straps for generation disables/kills, PX/VGA/ROM pins, SWUS/SUM access controls, error-ignore behavior, DLF, margining, PHY speed enables, link-down DMA behavior, VLINK timers, power-break controls, register protection, and Gen5/32GT enablement.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, containing endpoint-function straps for device/vendor/subsystem IDs, function enablement, revision IDs, D-state support, SR-IOV/VF capabilities, AER/ACS/ATS/PASID/MSI/MSI-X flags, BAR and doorbell aperture sizing, resize-BAR support, PME/FLR/atomic support, class code, RTR timing, and GPUIOV VSEC length.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, `DEV0_PF*_FLR_RST_CTRL`, reset interrupt status/mask registers, D3hot-D0 and power/D-state status/mask registers, PF FLR reset command bits, D-state value registers, and D3hot-D0 reset-control registers.
- `REGS_ROM_OFFSET_CTRL`, `NBIF_STRAP_BIOS_CNTL`, and `DOORBELL0_CTRL_ENTRY_0` through `DOORBELL0_CTRL_ENTRY_20`.
- Base-address registers for `VF0` through the visible start of `VF5`, split across AID-wide, XCC-specific, and block-specific names such as `AID0_VF0_BASE_ADDR`, `AID0_XCC0_VF0_BASE_ADDR`, `AID0_NBIF_VF0_BASE_ADDR`, `AID0_ATHUB_VF0_BASE_ADDR`, `AID0_IH_VF0_BASE_ADDR`, and `AID0_HDP_VF0_BASE_ADDR`.

## Control Flow

There is no runtime control flow in this header chunk. The only ordering is generated declaration order, grouped by MSI-X vector tables and NBIO address blocks.

The implied consuming flows are hardware-facing:

1. MSI-X setup code can use the vector address/data/control masks to compose or inspect vector table entries and use PBA dword masks for pending bits.
2. Indirect SWUS/SUM access code can select an index through `SUM_INDEX` and `SUM_INDEX_HI`, then read or write `SUM_DATA`.
3. PCIe strap interpretation or override paths can decode the `RCC_STRAP1_*` fields to determine device/function identity, capability presence, link capability, error handling, virtualization features, power-management features, BAR sizing, and readiness timing.
4. Reset paths can use the hard-reset, self-soft-reset, FLR, D3hot-D0, power, and D-state masks to arm resets, observe reset-related interrupts, mask those interrupts, and decode target/acknowledged D-state values.
5. Doorbell configuration code can use `DOORBELL0_CTRL_ENTRY_N` fields to assign per-entry range offset, range size, and fence enable state.
6. SR-IOV or partitioning code can use VF base-address fields to program or inspect base windows for AIDs, XCCs, NBIF, ATHUB, IH, and HDP.

Incorrect shift or mask constants would affect these flows indirectly by causing callers to read, set, clear, or interpret the wrong hardware bits.

## State Represented

This chunk creates no mutable software state. It describes hardware-visible state:

- MSI-X vector table state for vectors 163-255 and the tail of vector 162: message address, message data, and per-vector mask bit state.
- MSI-X pending-bit array state across eight 32-bit PBA registers.
- SWUS/SUM indirect access selector and data state.
- Static or latched strap state for root-port, BIF, and endpoint-function behavior. These straps describe PCIe identity, capability advertisement, link speed/width features, error behavior, power-management behavior, virtualization features, BAR sizing, and timing values.
- Reset-control and reset-status state for hard resets, self soft resets, VPU/driver mode reset, PF FLR, D3hot-D0, PME/power, link reset protection, reset grace windows, and reset interrupt masking.
- BIOS strap enable state and ROM offset state.
- Doorbell routing/range state for doorbell entries 0-20.
- VF base-address state for multiple AID/XCC/function-specific windows, with most visible base-address fields occupying bits 15:0 and `AID0_XCC0_VF*` using a 17-bit mask (`0x0001FFFFL`).

## Dependencies

- The matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk does not define addresses.
- Direct in-tree includes of this sh/mask header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`, both alongside the matching offset header.
- Field extraction and composition depend on AMDGPU token-pasting/register helper conventions that expect exact `__SHIFT` and `_MASK` suffix spelling.
- Register access depends on callers choosing the correct AMDGPU access path for the NBIO register space, PCIe config space, indirect SUM/SWUS access, or SOC15 register access. This header does not select an access method.
- Hardware semantics depend on AMD's NBIO 7.9.0 register database and PCI/PCIe concepts such as MSI-X, FLR, D-states, PME, SR-IOV, ATS, PASID, ACS, RTR, DLF, lane/link capability, and BAR aperture sizing.
- Similar generated headers for other NBIO versions are useful comparison points but are not interchangeable with this ASIC-version contract.

## Risks And Invariants

- Generated-map fidelity is the main invariant. Every shift must align with its corresponding mask and with the companion offset-header register name for NBIO 7.9.0.
- The chunk boundaries split two register groups. A whole-file report must merge the preceding `PCIEMSIX_VECT162_CONTROL__MASK_BIT__SHIFT` line and the following `AID2_XCC0_VF5_BASE_ADDR` shift/mask lines.
- The MSI-X vector table is highly repetitive. Off-by-one vector names or mismatched address/data/control suffixes can compile but target the wrong vector entry.
- Strap fields are dense hardware policy bits. The presence of a generated mask does not imply software may safely write the field; many straps may be fuse-, ROM-, BIOS-, or hardware-owned.
- Reset and interrupt status/mask names are intentionally parallel. Confusing `_STS`, `_MASK`, reset command, D-state value, or reset-control registers can change whether software observes, masks, requests, or configures a reset.
- Some field names themselves contain `MASK`, producing macro names like `...__DEV0_PF0_FLR_INTR_MASK_MASK`. This is expected generated naming, but string-based parsers can misclassify these as duplicate suffixes.
- Several comment-only `RCC_DEV1_PORT_STRAP*` and `RCC_DEV2_PORT_STRAP*` markers have no defines in this chunk. Consumers should not infer register absence or presence solely from these comments without checking adjacent generated data and the offset header.
- Base-address mask widths are not uniform. Most visible fields use `0x0000FFFFL`, while `AID0_XCC0_VF*` uses `0x0001FFFFL`; code that assumes a uniform 16-bit field would mishandle those entries.

## Unresolved Cross-Chunk References

- Lines before 15108 are required to complete `PCIEMSIX_VECT162_CONTROL` and the preceding MSI-X vectors/address-block context.
- Lines after 17798 are required to complete `AID2_XCC0_VF5_BASE_ADDR` and continue the VF5 base-address table for the remaining AID/XCC/NBIF/ATHUB/IH/HDP entries and later VFs.
- Register offsets, address-space selection, and block base addresses are unresolved here and must be read from `nbio_7_9_0_offset.h` and call sites.
- Runtime users of most individual fields are outside this chunk. This report identifies the generated field contract but cannot determine which fields are actively programmed on supported hardware.
- Reset values, access permissions, reserved-bit requirements, write-one-to-clear behavior, sticky behavior, fuse/strap ownership, and hardware side effects are not encoded in this shift/mask fragment and require driver usage or hardware documentation.


### chunk_8727e766fff9_0008 lines 17799-20329

# Chunk Research: chunk_8727e766fff9_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 17799-20329

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 register field mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include-guard boundaries, or C declarations are visible in this range.

The visible API is 2,123 `#define` entries using the AMD register-header convention: `REGISTER__FIELD__SHIFT` names the field low-bit position, and `REGISTER__FIELD_MASK` names the packed mask. Consumers combine these with matching register offset macros from `nbio_7_9_0_offset.h`.

The chunk starts inside the `AID2_XCC0_VF5_BASE_ADDR` field block; its comment heading is immediately before the requested range. It ends at the completed `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR_MASK` macro, just before the next `BIF_BX1_VF_REGWR_EN` block.

## APIs And Data Defined

The chunk exports compile-time bit layout metadata for several NBIO/BIF/RCC register families:

- AID/XCC/PF/VF base-address windows: visible `AID*_VF6_BASE_ADDR`, `AID*_VF7_BASE_ADDR`, `AID*_XCC*_VF5/6/7_BASE_ADDR`, `AID0_NBIF/ATHUB/IH/HDP_VF5/6/7_BASE_ADDR`, and `AID*_PF_BASE_ADDR` families. Most use a 16-bit base-address mask; the visible `AID0_XCC0_VF6_BASE_ADDR` and `AID0_XCC0_VF7_BASE_ADDR` fields use a 17-bit `0x0001FFFFL` mask.
- RRMT, doorbell access, scratch, interrupt line, and outstanding-VC fields: `NBIF_RRMT_CNTL`, `BIFC_DOORBELL_ACCESS_EN_PF/VF0..VF7`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, and `OUTSTANDING_VC_ALLOC`.
- BIFC transaction, error, arbitration, PASID, SDP, ATHUB, and performance controls: `BIFC_MISC_CTRL0/1`, BME and RCCBIH BME error logs, DMA attribute override registers for device functions F0-F7, DMA attribute control, dummy BME response status, THT/HST/GSI controls, PASID check/status/error fields, ATHUB action controls, and MMIO/DMA performance counter controls and low/high counter-value registers.
- NBIF power, clock, virtual-wire, and timeout control fields: `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `NBIF_PWRBRK_REQUEST`, SMN/SDP virtual-wire value-change disable/reset/trigger controls, SHUB timeout detection, and sync-flood control/status fields.
- GMI, SMN, and self-ring fields: GMI WRR weight and pool-credit allocation registers, SMN master endpoint controls, self-ring buffer/vector controls, and doorbell/RAS interrupt client IDs.
- PCIe/RCC downstream, downstream-port, endpoint, and root-complex fields across address blocks `aid_nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `aid_nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, `aid_nbio_nbif0_rcc_ep_dev0_BIFDEC1`, and `aid_nbio_nbif0_rcc_dev0_BIFDEC1`. These cover PCIe control/status, straps, error controls, link speed/control, LTR, DPA capability and substate power allocation, bus numbers, peer ranges, config apertures, XDMA, feature controls, requester ID restore, margin parameters, and payload/read-request sizing fields.
- `BIF_BX1` system and BIF decoder fields: indexed PCIe access registers, BIOS/SBIOS/driver/firmware scratch banks, MMIO register CAM address/remap tables, PF1 indirect MM index/data fields, reset, interrupt, bus, clock-request pad, doorbell, BACO, memory type, FB enable, and transaction-pending status fields.
- `BIF_BX1_NBIF_GFX_ADDR_LUT_CNTL` and `BIF_BX1_NBIF_GFX_ADDR_LUT_0` through `BIF_BX1_NBIF_GFX_ADDR_LUT_15`, defining LUT enable/MSI/broadcast control and 24-bit address payload fields.

Many blocks are intentionally instance-patterned by AID, XCC, VF, PF, PCIe function, scratch index, LUT index, or DPA substate. The suffixes are part of the macro API because driver helpers and generated tables may paste exact register and field tokens.

## Control Flow

There is no runtime control flow in this chunk. It affects control flow indirectly when AMDGPU/NBIO code uses the macros to build or decode register values.

Typical consuming flow:

1. NBIO 7.9 code includes `nbio_7_9_0_offset.h` for register offsets and `nbio_7_9_0_sh_mask.h` for field shifts and masks.
2. Driver code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `WREG32_SOC15_EXT`, `WREG32_FIELD15_PREREG`, and `RREG32_SOC15` to compose, write, read, or update hardware register values.
3. The field masks in this chunk determine which bits are preserved, inserted, tested, cleared, or interpreted by those helpers.

Visible consumers of the NBIO 7.9.0 header pair include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`. The executable logic, including doorbell setup, aperture enablement, revision detection, memory access enablement, and RAS interrupt registration, is outside this chunk.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants describe mutable hardware state exposed through NBIO/BIF/RCC registers:

- Address translation and isolation state for AID, XCC, PF, VF, NBIF, ATHUB, IH, and HDP base-address regions.
- Doorbell access masks for PF and VFs, doorbell interrupt/monitor control, and BIF self-ring/RAS interrupt routing fields.
- PCIe/root-complex state including endpoint/downstream error reporting, link control, LTR, DPA power allocation, bus/devfunc lists, payload sizing, requester IDs, config aperture sizing, and peer register/framebuffer ranges.
- Error detection and clearing state for BME, atomic, DMA, PASID, SHUB timeout, RAS, ATHUB, and doorbell interrupt events.
- NBIF clock/power state for power gating, deep sleep, MGCG/FGCG, BACO entry/exit timers, power-break requests, and reset control.
- Transaction and performance state for outstanding VC allocation, DMA/MMIO counters, arbitration, pool credits, GMI WRR weights, SDP disconnect hysteresis, and transaction-pending flags.
- Scratch and indirect-index/data registers used as firmware, BIOS, driver, or indexed access mailboxes.

The main data effect is therefore compile-time: if a consumer uses the correct macro name, it receives the ASIC-specific bit position and mask needed to program NBIO 7.9.0 hardware.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk supplies only field masks and shifts, not MMIO offsets or base-index values.
- Direct NBIO 7.9 consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- The macros rely on common AMDGPU register helper conventions that paste `REGISTER` and `FIELD` tokens into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- IRQ source IDs used alongside these registers come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`.
- Nearby generated NBIO/NBIF headers such as `nbio_7_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, and `nbif_6_3_1_sh_mask.h` contain similar register families, but the values in this file are the NBIO 7.9.0 hardware contract and should not be substituted from another generation.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A one-bit error in a shift or mask can silently alter the wrong hardware field during MMIO updates.
- Macro spelling is API surface. Token-pasting helpers and generated register tables can break at compile time if a register or field macro is renamed, even if the numeric value is unchanged.
- Repeated instance blocks must remain aligned. AID, XCC, VF, PF, PCIe function, scratch, DPA substate, and LUT suffixes identify distinct hardware state; copying a mask to the wrong suffix would compile but program the wrong target.
- Full-register masks such as `0xFFFFFFFFL` are intentional for scratch, indexed-data, counter, and address payload fields. Consumers must not assume every field is narrow.
- Some fields have ASIC-specific widths that differ from neighboring instances, for example the visible `AID0_XCC0_VF6_BASE_ADDR` and `AID0_XCC0_VF7_BASE_ADDR` 17-bit masks among mostly 16-bit base-address fields.
- Error-log blocks commonly pair status bits in low positions with clear bits in high positions. Treating both halves as ordinary persistent status fields could create write-one-to-clear mistakes in consumers.
- This is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the corresponding offset header.
- The requested range is not a standalone header: it starts mid-register group and ends immediately before another group.

## Unresolved Cross-Chunk References

- The `AID2_XCC0_VF5_BASE_ADDR` comment heading and neighboring VF5 base-address macros are before line 17799; this chunk starts with that register's visible shift/mask definitions.
- The `BIF_BX1_VF_REGWR_EN` register-write enable block begins after line 20329 and is outside this chunk.
- Earlier and later parts of `nbio_7_9_0_sh_mask.h` contain the include guard, other NBIO/BIF/RCC register groups, MSI-X/vector tables, and the closing `#endif`.
- Absolute register addresses and base-index selectors are outside this file in `nbio_7_9_0_offset.h`; they cannot be derived from this chunk alone.
- The runtime paths that decide when to program RRMT, doorbell access, PCIe/RCC, BACO, power-gating, virtual-wire, performance-counter, timeout, and LUT registers are outside the requested range.
- The generator or source hardware register database for NBIO 7.9.0 is not visible here, so the reason for ASIC-specific width differences, reserved gaps, and repeated register shapes remains external.


### chunk_d328b988631b_0009 lines 20330-22710

# Chunk Research: chunk_d328b988631b_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 20330-22710

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header slice. It contains C preprocessor constants only: 2,169 `#define` entries in the inspected range, plus register and `addressBlock` comments. There are no functions, structs, enums, runtime branches, or direct MMIO operations in this chunk.

The exported macro API follows the local asic register convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset for a field.
- `REGISTER__FIELD_MASK` gives the field bit mask, generally with an `L` suffix.
- Register grouping is carried by preceding `//REGISTER` comments and address-space grouping by `// addressBlock: ...` comments.

## APIs And Register Groups

The chunk begins in the middle of `BIF_BX1_NBIF_GFX_ADDR_LUT_15`: line 20330 provides only `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR_MASK`; the paired `__ADDR__SHIFT` is immediately before this chunk at line 20329.

The first complete local block covers `BIF_BX1` virtual-function and BIF support registers:

- `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, and `BIF_BX1_VF_FB_EN` expose enable bits for VFs 0-30. `BIF_BX1_VF_DOORBELL_EN` also includes `VF_DOORBELL_RD_LOG_DIS` at bit 31.
- `BIF_BX1_VF_REGWR_STATUS`, `BIF_BX1_VF_DOORBELL_STATUS`, and `BIF_BX1_VF_FB_STATUS` mirror per-VF status bits for VFs 0-30.
- `BIF_BX1_REMAP_HDP_MEM_FLUSH_CNTL` and `BIF_BX1_REMAP_HDP_REG_FLUSH_CNTL` define an address field shifted by 2 and masked by `0x0007FFFCL`.
- `BIF_BX1_BIF_RB_*` defines ring-buffer control, base, read/write pointers, writeback address, overflow, interrupt arbitration, FLR reset behavior, and pointer writeback timer fields.
- `BIF_BX1_MAILBOX_INDEX`, `BIF_BX1_BIF_MP1_INTR_CTRL`, BIF pad controls, and VCN GPUIOV config-size fields complete the visible `BIF_BX1` support group.

The `aid_nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` address block starts at line 20784 and provides PF1-side fields:

- Bus master enable status and atomic error logging: `BIF_BX_PF1_BIF_BME_STATUS`, `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`.
- Doorbell self-ring GPA aperture base/control fields.
- HDP coherency flush/invalidate controls and large `GPU_HDP_FLUSH_REQ` / `GPU_HDP_FLUSH_DONE` bitmaps for CP0-CP9, SDMA0-1, and reserved engines 0-19.
- Transaction-pending status and GFX address LUT bypass.
- Four transmit and four receive mailbox DWORD buffers, mailbox valid/ack control bits, mailbox interrupt enable bits, and `BIF_VMHV_MAILBOX` packed data/valid/ack fields.
- Partition capability and status fields for compute modes (`SPX`, `DPX`, `TPX`, `QPX`, `CPX`) and memory modes (`NPS1`, `NPS2`, `NPS3`, `NPS4`, `NPS6`, `NPS8`).

The `aid_nbio_nbif0_rcc_strap_BIFDEC1:1` address block starts at line 21061 and is the largest part of the chunk. It defines strap fields for PCIe/BIF behavior:

- `RCC_BIF_STRAP0` through `RCC_BIF_STRAP6` cover link generation disable/kill bits, ROM/fuse strap validity, SWUS aperture settings, ASPM/L1/L0s/LDN timers, DLF, PHY 16GT/32GT enablement, S5 access controls, error response behaviors, power-break/deglitch controls, and power-reduction capability/init bits.
- `RCC_DEV0_PORT_STRAP*` covers downstream port identity and PCIe capability straps: device/subsystem IDs, ARI/ACS/AER, interrupt pin, max payload and link width, completion timeout ranges, LTR/OBFF, AER/ECRC controls, PME, ASPM, atomic op routing/blocking, PASID/ATS/PRI enablement, modified TS fields, reset timing, and alternate protocol metadata.
- `RCC_DEV0_EPF0_STRAP*` and `RCC_DEV0_EPF1_STRAP*` define endpoint-function capabilities for function 0 and function 1. Visible fields include MSI/MSI-X, FLR, PME, PASID, ATS, PRI, extended tags, atomic op support, BAR aperture controls, serial number, power/current fields, ASPM optionality, and miscellaneous error/status masks.
- Comments for `RCC_DEV0_EPF1_STRAP20` through `RCC_DEV0_EPF1_STRAP25` appear with no fields in this chunk, indicating reserved or generated-empty register placeholders.

The `aid_nbio_nbif0_gdc_hst_sion_SIONDEC` block starts at line 21794 and defines `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL`. Each entry has the same field layout: enable, AWID, fence enable, range offset, range size, 64-bit support disable, range-offset deduction control, and `AWADDR_31_28` value. `S2A_DOORBELL_COMMON_CTRL_REG` adds a common fence-once trigger disable bit.

The `aid_nbio_nbif0_gdc_GDCDEC` block starts at line 22072 and defines GDC/A2S, power, reset, and miscellaneous controls:

- `GDC1_A2S_CNTL_CL0` and `_CL1` map snoop, pass power, response, block-level, data-error, EXOKAY, RDRSP, and static VC behavior.
- `GDC1_A2S_CNTL3_CL0` and `_CL1` provide fail control and response selection bits.
- `GDC1_A2S_CNTL_SW0` through `_SW2`, tag allocation registers, and `GDC1_A2S_MISC_CNTL` define stream/write/read channel mappings, tag allocation, wait-state, urgent, credit-control, write-combine, and retry/LSB behavior.
- `GDC1_SHUB_REGS_IF_CTL`, `GDC1_NGDC_MGCG_CTRL`, reserved registers, doorbell status, ATDMA/S2A miscellaneous controls, early wakeup, and NGDC power-gating master/slave controls expose clock-gating, light sleep, local memory, port, and shutdown behavior bits.

The `aid_nbio_nbif0_gdc_sec_GDCSEC_DEC` block defines `XCC_DOORBELL_FENCE`, a repeated per-XCC doorbell fence bitmap for XCC0 through XCC19.

The `aid_nbio_nbif0_gdc_rst_GDCRST_DEC` block defines reset-related SHUB fields:

- `SHUB_PF_FLR_RST`, `SHUB_GFX_DRV_VPU_RST`, and `SHUB_LINK_RESET`.
- `SHUB_HARD_RST_CTRL` and `SHUB_SOFT_RST_CTRL` with XCD select, mode, reset, done, and reset-type fields.
- `SHUB_SDP_PORT_RST` fields for S2A/A2S SDP port reset control/status, XCD select, reset mode, credit count, and request-gated reset behavior.

The `aid_nbio_nbif0_syshub_mmreg_syshubdirect` block defines Syshub/direct NIC400 and clock controls:

- `HST_CLK0_SW*_CL*_CNTL` and `DMA_CLK0_SW0_CL*_CNTL` expose read/write/QoS/priority mapping and WRR weights.
- `NIC400_1_*_FN_MOD` and `NIC400_2_*_FN_MOD` expose read/write issuing override bits.
- `NIC400_2_ASIB_0_*` and `NIC400_2_ASIB_1_*` provide QoS enable/mode fields, max outstanding transaction limits, combined outstanding limits, AW/AR rate parameters, target flow-control latency, KI flow-control latency, and AW/AR QoS range fields.

The chunk ends in `aid_nbio_iohub_nb_misc_misc_cfgdec`. It includes `NB_NBCFG0_NBCFG_SCRATCH_4`, `NB_CNTL__HWINIT_WR_LOCK`, `NB_SPARE1`, and the first `NB_SPARE2__NB_SPARE2_RW1C_0` through `_13` shift definitions. The rest of `NB_SPARE2` continues after this chunk.

## Control Flow

There is no runtime control flow in this chunk. The control behavior is indirect and compile-time only:

- Client driver code includes this header and uses these macros to construct masks, shifts, and field values for NBIO MMIO/SMN register access.
- Any sequencing, polling, locking, or reset/flush protocol lives in consuming C files, not in this header.
- Repeated register families imply expected driver loops or repeated call sites, such as per-VF enable/status bitmaps, per-doorbell S2A entries, per-XCC doorbell fences, and per-engine HDP flush request/done bits.

## State Model

The macros describe hardware-visible state rather than storing software state:

- Per-VF authorization/state: register-write, doorbell, and framebuffer enable/status bitmaps.
- Flush and coherency state: HDP memory/register flush controls and per-engine flush request/done bits.
- Ring buffer state: enable, base, read/write pointer, overflow, writeback, and reset-related fields.
- Mailbox state: transmit/receive payload DWORDs, valid/ack handshakes, and interrupt enables.
- Partition state: compute and memory partition capabilities plus current partition/NPS mode status.
- Strap state: static boot/configuration values controlling PCIe/NBIO capabilities and feature exposure.
- Doorbell routing state: S2A port range, AWID, fence, 64-bit support, and high-address nibble fields.
- GDC/Syshub fabric state: QoS, outstanding transaction limits, flow-control latency, power-gating, clock-gating, reset, and error mapping controls.
- Northbridge scratch/spare state: scratch register, hardware-init write lock, and spare RW/RW1C bits.

## Dependencies

This header slice depends on the surrounding AMDGPU generated register-header ecosystem:

- Register offsets and address constants are expected to be supplied by companion generated headers, commonly the matching `nbio_7_9_0_offset.h` or equivalent address-definition file.
- Consuming code typically combines these `*_SHIFT` and `*_MASK` definitions with AMD register helpers such as field extraction/set macros or direct bit operations.
- The semantic correctness of these constants depends on the hardware register database that generated the header; the C compiler cannot validate that a mask/shift pair matches real silicon.
- The section is Linux-kernel C compatible and deliberately avoids runtime dependencies by exporting only preprocessor constants.

## Risks And Review Notes

- The chunk boundaries split register definitions. `BIF_BX1_NBIF_GFX_ADDR_LUT_15` is missing its shift macro inside this chunk, and `NB_SPARE2` is missing most remaining shifts and all masks inside this chunk. A merged report must reconcile adjacent chunks before treating those registers as complete.
- Many registers are dense bitfields with overlapping or packed multi-bit masks. Consumers must use the matching shift/mask pair for a field; hand-coded constants risk corrupting adjacent hardware controls.
- The generated names contain hardware-database spellings such as `CHANGE_STATUE`, `TRANSMITTER_PRECODEING`, `MODIFID`, and `INFOR`. These should not be casually corrected in code because consumers may depend on the generated identifiers.
- Several repeated families expose only numbered macro sets instead of aggregate masks or array metadata. Consumers that iterate VFs, XCCs, ports, or ASIB instances must keep loop bounds synchronized with the visible hardware range.
- VF enable/status bitmaps expose VFs 0-30 in these `BIF_BX1` groups, while bit 31 is either absent or reused for another purpose such as `VF_DOORBELL_RD_LOG_DIS`. Assuming 32 VF bits would be wrong for at least the doorbell enable register.
- Empty strap comments for `RCC_DEV0_EPF1_STRAP20` through `_25` may represent reserved addresses or omitted fields. Code should not infer writable fields from the presence of those register comments alone.
- `0xFFFFFFFFL` and other `L`-suffixed masks rely on C integer rules in kernel builds. They are conventional here, but downstream tooling that parses the header outside C may need to normalize the suffix.

## Unresolved Cross-Chunk References

- Lines before 20330 define the rest of the `BIF_BX1_NBIF_GFX_ADDR_LUT_*` sequence and the missing `BIF_BX1_NBIF_GFX_ADDR_LUT_15__ADDR__SHIFT`.
- Lines after 22710 continue `NB_SPARE2`, including shifts 14-31 and the corresponding masks.
- Whole-file consumers and include guards are outside this chunk; this slice alone does not show the file prologue, generated-warning comments, companion include relationships, or final footer.
- Address/offset definitions for every register named here are outside this `_sh_mask.h` file and must be resolved through adjacent generated offset headers during whole-file analysis.


### chunk_c8ec9250d126_0010 lines 22711-25144

# Chunk Research: chunk_c8ec9250d126_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 22711-25144

## Scope

This chunk is a generated AMD NBIO 7.9.0 register bitfield mask header slice. It contains C preprocessor constants only: `#define` entries for bit shifts and pre-shifted masks, plus `//REGISTER_NAME` and `// addressBlock:` separator comments. There are no C functions, structs, enums, variables, or executable statements in this range.

The public macro convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the field's in-register bit mask.

The chunk contains 2,170 `#define` entries and 262 comment/separator lines. It starts in the middle of `NB_SPARE2` and ends in the middle of `PARITY_ERROR_STATUS_UNCORR_GRP14`, so both boundaries are incomplete.

## API Surface

Major register groups visible in this chunk:

- NB miscellaneous/configuration fields: tail of `NB_SPARE2`, `NB_REVID`, `NBIO_LCLK_DS_MASK`, `NB_BUS_NUM_CNTL`, MMIO base/limit, DRAM2 top/base, DRAM3 top/base, southbridge/upstream-switch location, and programmable PBr device/function remap registers.
- Software interrupt/status controls: `SW_NMI_CNTL`, `SW_SMI_CNTL`, `SW_SCI_CNTL`, `APML_SW_STATUS`, `SW_GIC_SPI_CNTL`, and `SW_SYNCFLOOD_CNTL`.
- CAM/debug targeting registers: `CAM_CONTROL`, target index/data address ranges, data payloads, and masks.
- Dropped DMA logging: `P_DMA_DROPPED_LOG_LOWER/UPPER` and `NP_DMA_DROPPED_LOG_LOWER/UPPER`, each exposing 32 one-bit log fields.
- PCIe VDM and crossbar throttling: `PCIE_VDM_NODE0_CTRL4`, `PCIE_VDM_CNTL2`, `PCIE_VDM_CNTL3`, and `STALL_CONTROL_XBARPORT0_0` through `STALL_CONTROL_XBARPORT5_1`.
- PSP/SMU aperture and scratch/control registers: `PSP_BASE_ADDR_LO/HI`, `SMU_BASE_ADDR_LO/HI`, `SCRATCH_4`, `SCRATCH_5`, `SMU_BLOCK_CPU`, and `SMU_BLOCK_CPU_STATUS`.
- Trap request/response registers: `TRAP_STATUS`, request address/command/attribute/data registers, response control/status/data registers, and `TRAP0` through `TRAP15` match/control/address/command/mask sets.
- PCI bridge-style configuration fields: `SB_COMMAND`, bus number/latency, IO/memory/prefetchable windows, IRQ/bridge controls, slot/root/device controls.
- MCA SMN interrupt routing: `MCA_SMN_INT_REQ_ADDR`, `MCA_SMN_INT_MCM_ADDR`, `MCA_SMN_INT_APERTUREID`, and `MCA_SMN_INT_CONTROL`.
- RAS parity configuration/status block beginning at `aid_nbio_iohub_nb_rascfg_ras_cfgdec`: parity thresholds, error injection controls, severity controls for uncorrected/corrected/UCP parity groups, global RAS status, and uncorrected parity error status groups 0-7 and 10-14.

Common field layouts:

- Full-width 32-bit payload or status registers use `0xFFFFFFFFL` masks, such as MMIO base/limit, scratch registers, trap request/response data, and dropped-DMA log halves.
- Per-bit status/log fields use sequential shifts `0x0` through `0x1f` with masks `0x00000001L` through `0x80000000L`, as seen in DMA dropped logs and parity error status groups.
- Address split fields use low/high register pairs and alignment-aware masks, for example trap low addresses begin at shift `0x2` with mask `0xFFFFFFFCL`, while high address portions are full-width.
- Aperture/base fields often reserve low address bits for enable/lock state and place address bits at shift `0x14` with masks such as `0xFFF00000L`.
- Severity controls pack 2-bit fields per group across a 32-bit word; uncorrected and corrected severity controls cover groups 0-15, while the visible UCP control covers groups 0-12 in this chunk.

## Control Flow

There is no runtime control flow in this header slice. Its behavior is compile-time macro substitution by downstream register helpers.

The intended use pattern is:

1. NBIO 7.9 driver code includes `nbio_7_9_0_offset.h` for register addresses and this `nbio_7_9_0_sh_mask.h` file for field layouts.
2. Consumers use helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15*`, and `RREG32_SOC15*` to pack, write, read, or decode hardware register values.
3. Runtime ordering, polling, locking, interrupt registration, and hardware sequencing are implemented in C consumers, not in this macro header.

The two visible C include users are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`. The sampled NBIO C file uses the generated offset/mask family for NBIO register programming, while the RAS manager file currently registers NBIO RAS interrupt sources with dummy set/process callbacks rather than directly walking the parity status macros from this chunk.

## State Model

This chunk owns no software state. It describes hardware-backed NBIO state that other code may access:

- NB identity/addressing state: revision ID, bus/segment number, MMIO apertures, DRAM top/base boundaries, and bridge window configuration.
- Interrupt/status state: software NMI/SMI/SCI status, APML status, GIC SPI vector routing, sync flood controls, and RAS/global status bits.
- Fabric/debug state: CAM matching, cross-trigger selection, dropped DMA log bits, PCIe VDM routing/master configuration, and per-port VC stall request/response controls.
- PSP/SMU access state: base addresses, enable/lock bits, SMU CPU blocking, and related status.
- Trap fabric state: current trap request validity/numbering, captured request metadata and data, response metadata/data, and 16 programmable trap comparators with enable, SMU interrupt, stage-2 pointer, cross-trigger, address, command, and mask fields.
- RAS parity state: correction/UCP thresholds, injection selector/trigger permissions, severity policy, global parity/error indicators, and per-group uncorrected parity-detected bitmaps.

Actual state mutation occurs through MMIO/SMN register writes in consumers. The macros only preserve symbolic names and bit positions.

## Dependencies

Direct dependencies are limited to the C preprocessor and downstream code that expects the exact generated macro names. The masks in this chunk must be paired with register address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; examples include matching offsets for `regPCIE_VDM_NODE0_CTRL4`, `regSTALL_CONTROL_XBARPORT0_0`, `regTRAP_REQUEST0`, and `regPARITY_ERROR_STATUS_UNCORR_GRP0`.

Runtime consumers depend on AMDGPU register-access infrastructure and helper macros from the broader driver, including SOC15 register read/write helpers and field packing/unpacking helpers. The generated macro values also implicitly depend on the AMD register database/generator that produced this NBIO 7.9.0 header.

Sibling NBIO generated headers, especially `nbio_7_11_0_sh_mask.h`, show similar register families with ASIC-specific differences. Whole-file analysis should not assume all NBIO 7.x variants have identical fields; for example, `PCIE_VDM_CNTL2` and trap control fields differ between visible NBIO versions.

## Risks

- Boundary incompleteness: line 22711 starts after the `NB_SPARE2` register comment and after `NB_SPARE2_RW1C_0` through `_13` shift definitions; line 25144 stops before the remaining `PARITY_ERROR_STATUS_UNCORR_GRP14` shift definitions and all of that register's mask definitions.
- High-bit signedness risk: masks use an `L` suffix, including high-bit and all-bit values such as `0x80000000L`, `0xC0000000L`, `0xFF800000L`, `0xFFFFFFFCL`, and `0xFFFFFFFFL`. Consumers should operate on unsigned 32-bit register values to avoid sign-extension or signed comparison surprises.
- Repetition drift risk: many generated patterns repeat across log bits, trap instances 0-15, stall-control ports, and parity groups. A single generator error or manual edit could silently misalign one field while nearby instances look correct.
- Hardware sequencing risk: enable/lock fields for PSP/SMU base apertures, trap trigger/control fields, parity injection triggers, and bridge aperture controls can have ordering or privilege requirements that are not visible in this header.
- Address/alignment risk: trap and aperture address fields intentionally omit low bits. Consumers must pre-align addresses before packing; the macros do not validate alignment.
- RAS policy risk: parity severity, injection, and global status masks expose low-level error handling controls. Incorrect writes could alter interrupt/fatal/nonfatal behavior or inject errors unexpectedly.
- ASIC-variant risk: similarly named NBIO registers in other generated headers may have different fields or base indices. Cross-version reuse of numeric masks without including the matching 7.9.0 header would be unsafe.

## Unresolved Cross-Chunk References

- Previous chunk must provide the beginning of `NB_SPARE2`, including the register separator and `NB_SPARE2_RW1C_0` through `NB_SPARE2_RW1C_13` shift definitions.
- Next chunk must provide the rest of `PARITY_ERROR_STATUS_UNCORR_GRP14`, including shifts for IDs 14-31 and masks for IDs 0-31, then subsequent parity status groups.
- Whole-file analysis should correlate this mask slice with `nbio_7_9_0_offset.h` and any default/SMN headers for reset values, register base indices, and address spaces.
- Runtime meaning of trap fields, VDM routing, crossbar stall encodings, parity group IDs, and legal severity values must be resolved from AMD hardware documentation or C consumers outside this macro-only chunk.


### chunk_051f5261a4fc_0011 lines 25145-27421

# Chunk Research: chunk_051f5261a4fc_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 25145-27421

## Scope

This chunk is part of a generated AMD NBIO 7.9 register shift/mask header. It contains only preprocessor constants; there are no C functions, structs, enums, storage definitions, or runtime branches in the chunk. The API surface is the set of `#define` macros used by driver code together with companion register offset definitions.

The chunk begins in the middle of `PARITY_ERROR_STATUS_UNCORR_GRP14` and ends after only the first field of `PCIE0PortBExtCorr_ACTION_CONTROL`, so both boundaries depend on adjacent chunks for complete register-family coverage.

## APIs And Macro Families

### Uncorrected parity status continuation

Lines 25145-25324 define the tail of `PARITY_ERROR_STATUS_UNCORR_GRP14` and complete groups 15 and 16.

- `PARITY_ERROR_STATUS_UNCORR_GRP14__ParityErrDetected_Id14..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP14__ParityErrDetected_Id0..Id31_MASK`
- `PARITY_ERROR_STATUS_UNCORR_GRP15__ParityErrDetected_Id0..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP15__ParityErrDetected_Id0..Id31_MASK`
- `PARITY_ERROR_STATUS_UNCORR_GRP16__ParityErrDetected_Id0..Id31__SHIFT`
- `PARITY_ERROR_STATUS_UNCORR_GRP16__ParityErrDetected_Id0..Id31_MASK`

Each `ParityErrDetected_IdN` field maps one bit position to one parity-detection ID: shifts run from `0x0` through `0x1f`, and masks run from `0x00000001L` through `0x80000000L`. For group 14, this chunk does not include `Id0..Id13` shifts; those are immediately before the requested line range.

### Corrected parity status

Lines 25325-26364 define `PARITY_ERROR_STATUS_CORR_GRP*` fields for groups `0..7` and `10..17`.

- Present groups: `GRP0`, `GRP1`, `GRP2`, `GRP3`, `GRP4`, `GRP5`, `GRP6`, `GRP7`, `GRP10`, `GRP11`, `GRP12`, `GRP13`, `GRP14`, `GRP15`, `GRP16`, `GRP17`
- Each group exposes `ParityErrDetected_Id0..Id31__SHIFT` and `ParityErrDetected_Id0..Id31_MASK`
- Each group uses the same one-bit-per-ID layout: shift `N`, mask `1U << N`, expressed as hex literals with `L` suffix

Groups 8 and 9 are absent from this visible chunk. That may reflect omitted hardware groups in this ASIC register block, but the surrounding offset/default headers would need to confirm whether the groups are absent globally or simply defined elsewhere.

### Corrected parity counters

Lines 26365-26444 define `PARITY_COUNTER_CORR_GRP*` for the same corrected groups `0..7` and `10..17`.

Each counter group has:

- `ThresholdCounter__SHIFT` at `0x0`
- `ThresholdCounter_MASK` as `0x0000FFFFL`
- `ResetEn__SHIFT` at `0x1f`
- `ResetEn_MASK` as `0x80000000L`

The low 16 bits hold a threshold/counter value, while bit 31 is a reset-enable bit. Bits 16-30 are not named in this chunk.

### UCP parity status

Lines 26445-27159 define `PARITY_ERROR_STATUS_UCP_GRP*` fields for groups `0..7` and `10..12`.

- Present groups: `GRP0`, `GRP1`, `GRP2`, `GRP3`, `GRP4`, `GRP5`, `GRP6`, `GRP7`, `GRP10`, `GRP11`, `GRP12`
- Each group exposes `ParityErrDetected_Id0..Id31__SHIFT` and `ParityErrDetected_Id0..Id31_MASK`
- Layout again matches a 32-bit one-bit-per-ID status register

Groups 8 and 9 are absent here as well. UCP groups beyond 12 are not visible in this chunk.

### UCP parity counters

Lines 27160-27214 define `PARITY_COUNTER_UCP_GRP*` for UCP groups `0..7` and `10..12`.

The field layout matches corrected parity counters:

- `ThresholdCounter`: shift `0x0`, mask `0x0000FFFFL`
- `ResetEn`: shift `0x1f`, mask `0x80000000L`

### Miscellaneous RAS control

Lines 27215-27248 define small RAS control and scratch registers:

- `MISC_SEVERITY_CONTROL`
  - `ErrEventErrSev`: shift `0x4`, mask `0x00000030L`
  - `PcieParityErrSev`: shift `0x6`, mask `0x000000C0L`
- `MISC_RAS_CONTROL`
  - `PIN_NMI_SyncFlood_En`, `GNB_SB_LinkNeverDis`
  - output-disable controls for interrupt, link-disable, and sync-flood outputs
  - PCIe NMI/SCI/SMI enables
  - software SCI/SMI/NMI enables
- `RAS_SCRATCH_0` and `RAS_SCRATCH_1`
  - full-width 32-bit scratch fields: shift `0x0`, mask `0xFFFFFFFFL`

### Error action controls

Lines 27249-27421 define repeated action-control layouts for general RAS/parity events and PCIe port events:

- Generic event families: `ErrEvent_ACTION_CONTROL`, `ParitySerr_ACTION_CONTROL`, `ParityFatal_ACTION_CONTROL`, `ParityNonFatal_ACTION_CONTROL`, `ParityCorr_ACTION_CONTROL`
- PCIe0 Port A families: `PCIE0PortASerr_ACTION_CONTROL`, `PCIE0PortAIntFatal_ACTION_CONTROL`, `PCIE0PortAIntNonFatal_ACTION_CONTROL`, `PCIE0PortAIntCorr_ACTION_CONTROL`, `PCIE0PortAExtFatal_ACTION_CONTROL`, `PCIE0PortAExtNonFatal_ACTION_CONTROL`, `PCIE0PortAExtCorr_ACTION_CONTROL`, `PCIE0PortAParityErr_ACTION_CONTROL`
- PCIe0 Port B families visible before the chunk ends: `PCIE0PortBSerr_ACTION_CONTROL`, `PCIE0PortBIntFatal_ACTION_CONTROL`, `PCIE0PortBIntNonFatal_ACTION_CONTROL`, `PCIE0PortBIntCorr_ACTION_CONTROL`, `PCIE0PortBExtFatal_ACTION_CONTROL`, `PCIE0PortBExtNonFatal_ACTION_CONTROL`, and the beginning of `PCIE0PortBExtCorr_ACTION_CONTROL`

The repeated action-control layout is:

- `APML_ERR_En`: shift `0x0`, mask `0x00000001L`
- `IntrGenSel`: shift `0x1`, mask `0x00000006L`
- `LinkDis_En`: shift `0x3`, mask `0x00000008L`
- `SyncFlood_En`: shift `0x4`, mask `0x00000010L`

For `PCIE0PortBExtCorr_ACTION_CONTROL`, only `APML_ERR_En__SHIFT` is in the requested range. The remaining fields are in the following chunk.

## Control Flow

There is no executable control flow in this chunk. These macros feed compile-time expressions used by NBIO and RAS code to build register values, extract bitfields from register reads, or mask status bits. The effective runtime flow is external: driver code includes this header, selects a register offset from `nbio_7_9_0_offset.h`, then applies these shift/mask constants in read-modify-write or status-decoding logic.

## State Model

The represented hardware state is NBIO RAS/parity state:

- `PARITY_ERROR_STATUS_UNCORR_*`, `PARITY_ERROR_STATUS_CORR_*`, and `PARITY_ERROR_STATUS_UCP_*` expose 32 one-bit status slots per group, named `ParityErrDetected_Id0..Id31`.
- `PARITY_COUNTER_CORR_*` and `PARITY_COUNTER_UCP_*` expose low 16-bit threshold/counter state plus a bit-31 reset-enable control.
- `MISC_SEVERITY_CONTROL` stores severity selection for generic error events and PCIe parity errors.
- `MISC_RAS_CONTROL` controls RAS signaling outputs and interrupt/NMI/SCI/SMI routing knobs.
- `RAS_SCRATCH_0/1` are full-width software/hardware scratch registers.
- `*_ACTION_CONTROL` registers encode event reaction policy: APML error signaling, interrupt generation selection, link-disable enable, and sync-flood enable.

The header itself owns no mutable state. All state lives in device registers accessed by external code.

## Dependencies

Direct dependencies visible from repository search:

- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` includes `nbio/nbio_7_9_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes `nbio/nbio_7_9_0_sh_mask.h`.
- Companion offsets for registers in this area are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; for example `regMISC_RAS_CONTROL` and `regErrEvent_ACTION_CONTROL` are defined there with base index metadata.

These macros also mirror similarly named fields in other NBIO generation headers such as `nbio_7_0_sh_mask.h`, `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_7_11_0_sh_mask.h`. That indicates this is part of an ASIC-versioned generated register-description family, not a hand-written local API.

## Risks And Invariants

- Boundary risk: the chunk starts after the beginning of `PARITY_ERROR_STATUS_UNCORR_GRP14` and ends before the body of `PCIE0PortBExtCorr_ACTION_CONTROL`. A per-file merge must combine adjacent chunk reports before making completeness claims for those register families.
- Register width invariant: all parity status groups are 32-bit one-bit maps. Any consumer iterating over IDs must cap at 32 bits and use unsigned 32-bit operations to avoid sign/overflow surprises around `0x80000000L`.
- Naming invariant: the macros use generated names with exact case and spelling, including mixed-case names such as `ParityNonFatal_ACTION_CONTROL` and `SyncFldOutputDis`. Callers depend on these exact token names.
- Missing-group ambiguity: corrected groups include `0..7` and `10..17`, while UCP groups include `0..7` and `10..12`; groups 8 and 9 are not visible. This should not be normalized by code generation or documentation unless the offset header confirms the hardware has no such groups.
- Counter spare bits: counter registers name bits 0-15 and bit 31 only. Bits 16-30 are unnamed/reserved in this chunk and should be preserved in read-modify-write sequences unless hardware documentation says otherwise.
- Action-control repetition: many event families share the same four fields and masks. Copy/paste or generator mistakes would be hard to detect by type checking because all definitions are numeric macros.

## Unresolved Cross-Chunk References

- `PARITY_ERROR_STATUS_UNCORR_GRP14` begins before line 25145. This chunk contains only `Id14..Id31` shifts and all `Id0..Id31` masks for that group.
- `PCIE0PortBExtCorr_ACTION_CONTROL` continues after line 27421. This chunk contains only `PCIE0PortBExtCorr_ACTION_CONTROL__APML_ERR_En__SHIFT`.
- Earlier chunks likely contain uncorrected parity status groups before `GRP14` and may establish whether `GRP17` or other uncorrected groups exist.
- Later chunks likely finish Port B action controls and may continue into additional PCIe ports or RAS action-control families.
- The exact semantics of `CORR` versus `UCP`, severity encodings for `ErrEventErrSev`/`PcieParityErrSev`, and `IntrGenSel` value meanings are not defined in this mask header; they require hardware documentation or consuming driver code.


### chunk_91ad0f1f27a8_0012 lines 27422-29902

# Chunk Research: chunk_91ad0f1f27a8_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 27422-29902

## Scope

This chunk is a generated NBIO 7.9.0 register shift/mask header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts mid-register at `PCIE0PortBExtCorr_ACTION_CONTROL`, after that register's comment and `APML_ERR_En__SHIFT` definition in the previous chunk. It then covers PCIe/NBIF RAS action controls, sync flood/NMI/poison/APML status and control fields, device-indirect steering and RC bridge indirect access fields, IOMMU L2A/L2B/cache/page-walk/perf fields, IOAPIC feature bits, and a large root-complex PCI/PCIe configuration-space field map through per-lane PCIe equalization controls for lanes 0-15. The next chunk begins with ACS enhanced capability fields after line 29902.

## APIs And Data Defined

- The public API surface is 2,143 `#define` lines naming bit shifts and masks.
- Macro names follow the generated `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` convention used by AMDGPU register helpers such as `REG_GET_FIELD` and `REG_SET_FIELD`.
- This file supplies bit positions and masks only. The matching register offsets and base indexes come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`.
- The first visible block is a partial continuation of `PCIE0PortBExtCorr_ACTION_CONTROL`, with `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En` shifts/masks visible but `APML_ERR_En__SHIFT` outside this chunk.
- Repeated PCIe port action-control blocks cover `PCIE0PortBParityErr`, ports C-G `Serr`, `IntFatal`, `IntNonFatal`, `IntCorr`, `ExtFatal`, `ExtNonFatal`, `ExtCorr`, `ParityErr`, and NBIF1 port A equivalents. They all expose the same four action fields: APML error enable, interrupt generation select, link-disable enable, and sync-flood enable.
- RAS/system event blocks include `SYNCFLOOD_STATUS`, `NMI_STATUS`, `POISON_ACTION_CONTROL`, internal and egress poison status/mask/severity registers, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- Device-indirect and RC bridge indirect blocks include `NB_PCIE0DEVINDCFG[0-6]_STEERING_CNTL`, `NB_NBIF1DEVINDCFG0_STEERING_CNTL`, `NB_INTSBDEVINDCFG0_STEERING_CNTL`, `NB_PCIE0RCBDG_INDCFG[0-6]_RC_SMN_INDEX_EXTENSION/INDEX/DATA`, and `NB_NBIF1RCBDG_INDCFG0_RC_SMN_*`.
- IOMMU L2 blocks include L2 performance counters, L2A and L2B cache controls, DTC/ITC/PTC/PDC controls, page-size controls, clock/power gating, translation-walker controls, command-processor controls, credit controls, error rule controls, PPR interrupt coalescing, parity error enables, and ECO registers.
- The root-complex config-space block begins at `BIF_CFG_DEV0_RC_VENDOR_ID` and maps standard PCI header, bridge, PM capability, PCIe capability, MSI, SSID, vendor-specific, VC, device serial number, advanced error reporting, secondary enhanced capability, link control 3, lane error status, and lane equalization fields.
- PCIe lane equalization blocks repeat for lanes 0-15 with downstream/upstream 8.0 GT/s TX preset and RX preset hint fields.

## Control Flow

There is no runtime control flow in this chunk. The generated constants are consumed at compile time or in inline macro expansion by code that reads, writes, or updates hardware registers.

The typical consuming flow is:

1. NBIO 7.9 driver code includes `nbio_7_9_0_offset.h` and `nbio_7_9_0_sh_mask.h`.
2. A register access helper uses the offset macro, for example `regSYNCFLOOD_STATUS` or `cfgBIF_CFG_DEV0_RC_PCIE_LINK_CNTL3`, to reach the hardware register.
3. Field helpers paste the register and field names into this header's `__SHIFT` and `_MASK` macros.
4. The helper extracts or inserts the bitfield before issuing an MMIO/config-space read or write.

As a result, this chunk influences control flow indirectly. Incorrect masks or shifts can make later driver branches observe wrong status bits, program wrong RAS actions, corrupt IOMMU cache controls, or misconfigure PCIe root-complex capability fields even though this header itself has no branches.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the action-control blocks describe policy bits for APML error signaling, interrupt generation, link disable, and sync flood behavior for PCIe and NBIF error sources.
- Constants in status blocks describe hardware state reported by sync flood, NMI, poison, egress poison, APML, IOMMU L2, PCI status, PCIe link status, slot status, root error status, AER status, and lane error registers.
- Constants in mask/control blocks describe writable fields that can enable, disable, mask, or tune behavior in RAS poison handling, APML routing, devind steering, RC bridge indirect accesses, L2 cache/page-walk/credit behavior, IOAPIC features, PCI command/bridge control, PCIe device/link/slot/root controls, MSI, VC resources, AER masks/severity, and link equalization.
- Full-width masks such as `0xFFFFFFFFL` represent fields where the whole register value is meaningful. Narrow masks such as `0x000FL`, `0x0070L`, or `0xF8000000L` require callers to combine mask and shift correctly.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` is the key companion header. It provides addresses such as `regSYNCFLOOD_STATUS 0xe88200`, `regAPML_CONTROL 0xe88371`, `regL2_PERF_CNTL_0 0x1580000`, `regFEATURES_ENABLE 0x1080000`, `cfgBIF_CFG_DEV0_RC_VENDOR_ID 0x0000`, `cfgBIF_CFG_DEV0_RC_PCIE_LINK_CNTL3 0x0274`, and `cfgBIF_CFG_DEV0_RC_PCIE_LANE_15_EQUALIZATION_CNTL 0x029a`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes both the offset and sh/mask headers for the NBIO 7.9 implementation.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` also includes both headers while registering NBIO RAS interrupt sources. In the visible source, the exact macros from this chunk are not directly referenced by name, but the header remains part of the compiled NBIO 7.9 register namespace.
- Register access depends on AMDGPU helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_EXT`, `WREG32_SOC15_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- IRQ source IDs used by the RAS manager come from `sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h`, not from this header.

## Risks And Invariants

- The main invariant is exact bitfield-map fidelity. A one-bit shift error or mask typo can silently make all consumers read or write the wrong hardware field.
- The chunk begins mid-definition for `PCIE0PortBExtCorr_ACTION_CONTROL`. Any chunk-local completeness check must account for the missing comment and `APML_ERR_En__SHIFT` in the previous range.
- The chunk ends exactly after `BIF_CFG_DEV0_RC_PCIE_LANE_15_EQUALIZATION_CNTL`; the ACS enhanced capability fields are in the following range.
- Repeated action-control blocks intentionally share the same field layout. Automated deduplication or manual cleanup must not collapse names across ports or error classes because callers may depend on each concrete register symbol.
- Repeated PCIe lane equalization blocks intentionally share the same masks and shifts across lane numbers. Copy/paste mistakes in lane numbers would compile but target the wrong config-space field name.
- Some fields use 16-bit PCI config masks while others use 32-bit register masks. Consumers must preserve the generated literal widths and suffixes rather than normalizing all masks to one size.
- Several fields are named `Reserved` or include hardware-specific spellings such as `PTCAStoreFinalATSeperate`; generated names are part of the macro ABI and should not be corrected manually.
- This range is not a standalone header: the include guard is opened earlier and closed later, and many neighboring register groups are outside the requested slice.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `PCIE0PortBExtCorr_ACTION_CONTROL`, including its section comment and `APML_ERR_En__SHIFT`, is before line 27422.
- Previous chunk: ports before `PCIE0PortBExtCorr_ACTION_CONTROL`, including the start of the PCIE0 port B action-control sequence, are outside this report.
- Next chunk: `BIF_CFG_DEV0_RC_PCIE_ACS_ENH_CAP_LIST`, ACS capability/control, data link feature capability, and later root-complex config fields begin after line 29902.
- The numeric register addresses for all fields in this chunk must be resolved through `nbio_7_9_0_offset.h`; this sh/mask chunk cannot identify absolute MMIO/config addresses alone.
- Runtime semantics for which fields are programmed on which ASIC paths are outside this generated header and must be resolved from NBIO, RAS, PCIe, IOMMU, and platform initialization code.
- The hardware register database or generator that produced this file is not present in the chunk, so the authoritative reason for reserved fields, gaps, repeated layouts, and per-block naming is external.


### chunk_75a6ebbdfed0_0013 lines 29903-32341

# Chunk Research: chunk_75a6ebbdfed0_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 29903-32341

## Scope

This chunk is a middle slice of the generated NBIO 7.9.0 shift/mask header. It contains preprocessor constants for register bit positions and bit masks, not executable code. The slice starts at `BIF_CFG_DEV0_RC_PCIE_ACS_ENH_CAP_LIST` and ends exactly after `BIF_CFG_DEV0_EPF0_VF2_MSIX_TABLE__MSIX_TABLE_OFFSET_MASK`.

The visible content covers root-complex PCIe capability fields, 16 GT/s and 32 GT/s link/equalization/margining fields, then PCI configuration-space field definitions for EPF0 virtual functions VF0, VF1, and the beginning of VF2. There are 2,146 `#define` lines and 287 comment block markers in the requested range, including three `addressBlock` markers for VF0, VF1, and VF2.

## APIs And Data Defined

- The API surface is generated C preprocessor macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The `__SHIFT` macros give the least-significant bit position for a field; the `_MASK` macros give the field bit mask with an `L` integer suffix.
- The root-complex section defines PCIe ACS, Data Link Feature, 16 GT/s PHY/link status/equalization, margining, and 32 GT/s link capability/control/status fields.
- The per-lane 16 GT/s equalization controls define DSP/USP TX preset fields for lanes 0-15.
- The margining section defines port readiness/capability plus lane control/status pairs for lanes 0-15. Each lane has receiver number, margin type, usage model, and payload fields.
- The VF0 and VF1 address blocks each define the full visible PCI configuration layout in this chunk: vendor/device IDs, command/status, class/revision/header/BIST, BARs, ROM, capability pointers, PCIe capability/device/link cap-control-status, PCIe capability 2/link capability 2/control 2/status 2, MSI, MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI fields.
- The VF2 address block begins at line 31876 and is visible through MSI-X table fields at line 32341. It includes the same base PCI, PCIe, MSI, and MSI-X fields as VF0/VF1 up to `MSIX_TABLE`, but its later MSI-X PBA, vendor-specific, AER, ATS, and ARI blocks are outside this chunk.
- Repeated capability-list blocks use the common enhanced-capability shape: `CAP_ID`, `CAP_VER`, and `NEXT_PTR`.
- Repeated MSI/MSI-X blocks expose control flags, 32-bit and 64-bit message address/data/mask/pending fields, table BAR indicator, and table/PBA offsets.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants to code that includes `nbio_7_9_0_sh_mask.h`.

The typical consuming flow is:

1. NBIO v7.9 code includes `nbio_7_9_0_offset.h` for register addresses and this file for field masks/shifts.
2. Driver code reads or writes an NBIO/PCIe register through AMDGPU MMIO/config helpers.
3. Token-pasted register field macros or direct macro names select the field mask and shift.
4. The consumer masks, extracts, inserts, or updates a field in a 16-bit or 32-bit register value.

This chunk can therefore alter driver behavior indirectly. An incorrect field position or mask can make later code program the wrong PCIe capability bit, misread a status bit, or preserve/clear the wrong bits during a read-modify-write operation.

## State And Data Effects

- The chunk itself has no mutable state, memory access, function calls, or side effects.
- Its constants describe hardware state layout for NBIO PCIe root-complex and endpoint virtual-function configuration registers.
- Fields in this range map to PCIe access control state, P2P redirection/egress behavior, data-link feature negotiation, link equalization and parity status, PCIe lane margining control/status, 32 GT/s link behavior, PCI command/status bits, BAR and ROM aperture decode fields, MSI/MSI-X interrupt programming, AER status/mask/severity/logging, ATS enablement, and ARI function-group controls.
- VF0 and VF1 have complete visible state layouts for the PCIe capability sets in this chunk. VF2 is only partially represented because the range ends before the rest of its PCIe extended capability blocks.
- Many fields are status or capability bits and should normally be read or advertised; others are enable/control fields that consumers may write, such as ACS controls, PCI command bits, device/link control, MSI/MSI-X enable bits, AER masks, ATS control, and ARI control.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`; this chunk supplies field definitions but not register addresses.
- Direct includes of this shift/mask header are visible in `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` and `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c`.
- NBIO v7.9 dispatch is wired through `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_discovery.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.h`, and RAS NBIO v7.9 registration code.
- Consumers depend on AMDGPU register access helpers and macro conventions from the surrounding driver, including token-pasting patterns that expect exact generated register and field names.
- The field semantics align with PCI/PCIe configuration-space concepts: ACS, DLF, link equalization, lane margining, MSI, MSI-X, AER, ATS, and ARI. The header does not define the PCIe protocol meanings beyond the field names and bit layouts.
- Neighbor NBIO generated headers such as `nbio_7_7_0_sh_mask.h` and `nbio_7_11_0_sh_mask.h` contain similar field families, but this file is the NBIO 7.9.0 ASIC contract.

## Risks And Invariants

- Generated macro names are part of the API. Renaming `BIF_CFG_DEV0_EPF0_VF*_...` or changing the double-underscore field convention can break token-pasting users even if numeric values are unchanged.
- Shift/mask pairs must agree. A field mask that does not align with its shift can corrupt read-modify-write operations or cause extracted values to be wrong.
- Width matters across 16-bit and 32-bit PCI config registers. Several masks are 16-bit shaped, while BARs, logs, pending bits, table offsets, and error masks are 32-bit shaped.
- Repeated lane and VF blocks should remain structurally consistent. A copy/paste error in only one lane or VF may compile cleanly but target the wrong lane, VF, or PCIe capability bit.
- Some duplicated-looking names are intentional PCIe patterns. For example status, mask, and severity AER registers reuse the same bit positions but have different write/read semantics in consumers.
- Control fields can be security or routing sensitive. ACS, ARI, ATS, atomic operation, IDO, relaxed ordering, MSI/MSI-X, and BAR/ROM decode fields should not be altered casually.
- The range boundary at line 32341 is a real partial-block boundary for VF2. Chunk-local completeness checks must not assume VF2 has only the visible MSI-X table fields.
- This is a generated header with no include guard boundary in the chunk. It is not a standalone compilable unit.

## Unresolved Cross-Chunk References

- Lines before 29903 contain the preceding root-complex PCIe 8 GT/s lane equalization blocks; this chunk starts immediately after lane 15 of that earlier family.
- Lines after 32341 contain `BIF_CFG_DEV0_EPF0_VF2_MSIX_PBA`, VF2 vendor-specific enhanced capability, VF2 AER, VF2 ATS, VF2 ARI, and likely later VF/address blocks.
- Absolute register addresses for every field in this chunk require `nbio_7_9_0_offset.h`; this shift/mask file alone cannot resolve MMIO/config offsets.
- Runtime access paths, locking rules, and read/write semantics are outside the chunk in NBIO, PCIe, and RAS driver code.
- The ASIC register generator or source database is not present in this chunk, so the authoritative reason for reserved fields, capability availability, and VF count/ordering remains external.


### chunk_6f8a8c16d60d_0014 lines 32342-34765

# Chunk Research: chunk_6f8a8c16d60d_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 32342-34765

## Scope

This chunk is a generated AMD NBIO 7.9.0 register shift/mask header slice. It exports C preprocessor constants for bit-field extraction and construction, not functions or executable logic. The visible range contains 2,146 `#define` entries: 1,074 `__SHIFT` constants and 1,072 `_MASK` constants. The count is intentionally uneven in this chunk because the line range ends inside `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL`, after two shift defines and before the remaining shift/mask defines.

The chunk starts at the tail of virtual function 2 (`VF2`) PCIe extended capability definitions, fully covers virtual function 3 (`VF3`) and virtual function 4 (`VF4`) BIF config decode blocks, and covers most of virtual function 5 (`VF5`) through the first two ARI control shifts.

## APIs And Exports

The only exported interface is the macro namespace consumed by AMDGPU code and AMD register helpers:

- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT` gives a field bit offset.
- `BIF_CFG_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK` gives the field mask in the register word.
- Register groups are identified by nearby `//BIF_CFG...` comments and, for full VF blocks, `// addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf0_vf<n>_bifcfgdecp`.

The visible VF2 tail covers `MSIX_PBA`, vendor-specific enhanced capability headers, advanced error reporting, header/TLP prefix logs, ATS capability/control, and ARI capability/control masks.

The full VF3 and VF4 blocks each expose the same PCI/PCIe configuration register field families:

- Basic PCI config identity/control/status: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class code fields, cache/latency/header/BIST fields, BARs 1-6, CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their PCIe capability 2/link 2 variants.
- MSI/MSI-X fields: MSI capability list, message control, address/data fields, mask/pending fields, 64-bit aliases, MSI-X capability list, MSI-X message control, MSI-X table, and MSI-X pending bit array.
- Vendor-specific and AER fields: vendor-specific enhanced capability list/header/scratch registers, AER capability list, uncorrectable/correctable error status/mask/severity fields, AER capability/control, header logs, and TLP prefix logs.
- ATS/ARI extended capability fields: ATS enhanced capability list/cap/control and ARI enhanced capability list/cap/control.

The visible VF5 block repeats the same pattern as VF3/VF4 from `VENDOR_ID` through most of the ATS/ARI section, but the chunk cuts off in `PCIE_ARI_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The constants are compile-time data used by register access helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, and direct mask operations in AMDGPU NBIO code. Runtime behavior emerges only when consumers combine these masks with offset constants from the paired offset header and perform MMIO/config-space reads or writes.

The apparent ordering follows PCI configuration layout order inside each virtual function:

1. Conventional PCI header fields.
2. PCIe capability block.
3. MSI and MSI-X capabilities.
4. Vendor-specific and AER extended capabilities.
5. ATS and ARI extended capabilities.

## State Modeled

The macros describe hardware-visible state for SR-IOV-style virtual functions behind device 0, endpoint function 0:

- Enable/control bits such as memory access, bus mastering, interrupts, relaxed ordering, no-snoop, FLR initiation, completion timeout, LTR, atomic operations, OBFF, and ARI/ATS enables.
- Status bits for PCI errors, pending transactions, link training, negotiated link speed/width, data link active, correctable/uncorrectable PCIe AER events, and equalization status.
- Capability fields that report supported payload sizes, link widths/speeds, MSI/MSI-X structure, ATS invalidate queue depth, ARI next function number, and feature support.
- Log fields for PCIe AER TLP headers and TLP prefixes.
- BAR/ROM/table/PBA offset fields whose masks expose address-bearing register bits rather than ordinary boolean flags.

The header does not own state. It names and bounds fields that hardware/firmware/driver code can read, write, or decode elsewhere.

## Dependencies

Primary dependencies visible or implied by this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` provides the paired register offsets, with names such as `reg...`/`cfg...`; this chunk only provides field shifts and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_9.c` includes this header and uses NBIO masks with AMDGPU register helper macros for NBIO 7.9.0 programming.
- `sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_nbio_v7_9.c` also includes this header as part of NBIO RAS integration, although the visible RAS code mostly wires interrupt IDs rather than using the VF field macros directly.
- Common AMDGPU register macros (`REG_GET_FIELD`, `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and variants) depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention used here.
- Related generated NBIF/NBIO headers for other IP versions share nearly identical VF field names, so consumers may be conditionally compiled against several IP-specific register maps.

## Risks

- Because this is generated hardware-definition material, manual edits are high risk. A single wrong mask or shift silently corrupts register programming or field decoding.
- The VF blocks are repetitive. Copy/paste or generator drift can create subtle per-VF mismatches that are difficult to notice in review. VF3 and VF4 appear structurally complete in this chunk; VF5 is partial only because of the chunk boundary.
- Many masks use `L`-suffixed constants and include 32-bit high-bit masks such as `0x80000000L`. Type width and signedness assumptions should remain consistent with the existing AMDGPU register macros.
- Some register concepts intentionally overlap in PCI/MSI layouts, such as MSI 32-bit/64-bit address/data/mask aliases. Consumers must use the correct capability interpretation rather than assuming all names represent independent storage.
- The chunk has no local validation logic. Build success mainly verifies macro syntax, not semantic correctness against the NBIO 7.9.0 hardware specification.

## Unresolved Cross-Chunk References

- Lines before 32342 contain the beginning of the `VF2` block and the immediately preceding VF2 MSI-X capability/table definitions. This chunk begins at `BIF_CFG_DEV0_EPF0_VF2_MSIX_PBA`, so a complete VF2 summary requires the previous chunk.
- Lines 34766-34769 complete `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` with `ARI_FUNCTION_GROUP__SHIFT` and all three masks. The next chunk is needed for the complete VF5 ARI control register.
- Lines after 34772 begin the `VF6` address block, which is outside this chunk but likely repeats the same generated VF register layout.
- Whole-file integration also depends on the header guard, earlier non-VF NBIO register masks, and later VF blocks not visible here.


### chunk_a42e7f1a35a6_0015 lines 34766-37235

# Chunk Research: chunk_a42e7f1a35a6_0015

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`  
Line range: 34766-37235

## Scope

This chunk is a generated-style AMD NBIO 7.9.0 shift/mask header segment. It contains C preprocessor `#define` constants only; there are no functions, types, variables, includes, or executable statements.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL`, then contains the full PCI configuration field masks for `BIF_CFG_DEV0_EPF0_VF6_*` and `BIF_CFG_DEV0_EPF0_VF7_*`. It then covers repeated SR-IOV virtual-function BIF/RCC register masks for VF0, VF1, and VF2, and ends after the first few `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` shift definitions.

Major visible address blocks:

- `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `aid_nbio_nbif0_bif_bx_dev0_epf0_vf[0-2]_BIFPFVFDEC1`
- `aid_nbio_nbif0_bif_bx_dev0_epf0_vf[0-2]_SYSPFVFDEC`
- `aid_nbio_nbif0_rcc_dev0_epf0_vf[0-2]_BIFPFVFDEC1`
- `aid_nbio_nbif0_rcc_dev0_epf0_vf[0-2]_BIFDEC2`
- Beginning of `aid_nbio_nbif0_bif_bx_dev0_epf0_vf3_BIFPFVFDEC1`

## APIs And Macro Surface

The public surface is macro-only. Each hardware register field is represented by generated constants using the usual AMDGPU register-header convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these masks with matching NBIO 7.9.0 register offset/address definitions from sibling generated headers and with AMDGPU bitfield helpers or manual shift/mask operations.

The VF6 and VF7 PCI configuration portions expose field masks for standard and extended PCIe capability-space registers:

- Basic PCI config header fields: vendor/device ID, command/status, revision/class/interface IDs, cache line, latency, header/BIST, six BARs, CardBus CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list entries, device capabilities/control/status, link capabilities/control/status, second-generation device/link capability-control-status registers, and function-level reset related bits.
- MSI and MSI-X fields: MSI enable, multiple-message capability/enable, 64-bit address capability, per-vector mask capability, MSI address/data/mask/pending registers, MSI-X table/PBA offsets and BAR indicators, table size, function mask, and MSI-X enable.
- Vendor-specific, AER, ATS, and ARI extended capability fields: capability IDs/versions/next pointers, vendor-specific header sizing, uncorrectable/correctable error status/mask/severity bits, AER control/logging fields, ATS queue/page/global-invalidate/relaxed-ordering and enable fields, and ARI next-function/function-group controls.

The VF0-VF2 `BIF_BX` portions expose per-virtual-function BIF control/status surfaces:

- BME and atomic error logging: `DMA_ON_BME_LOW`, clear bits, unsupported atomic request classifications, and corresponding clear bits.
- Doorbell aperture controls: high/low GPA aperture base and aperture enable/mode/size.
- HDP coherency controls and GPU HDP flush request/done bitmaps. The request/done registers include CP0-CP9, SDMA0-SDMA1, and reserved engine bits through bit 31.
- Transaction and address translation status/control: master/slave transaction-pending bits and `NBIF_GFX_ADDR_LUT_BYPASS`.
- Mailbox transport/receive buffers: transmit and receive DWORD0-DWORD3 message buffer data, valid/ack handshakes, interrupt enables, and compact VMHV mailbox data/valid/ack fields.
- Indirect MMIO aperture registers: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.

The VF0-VF2 `RCC` portions expose SR-IOV and interrupt-table related fields:

- RCC error and configuration registers: invalid SR-IOV register access status, doorbell read access status, doorbell aperture enable, config memory size/reserved values, function identifier, and IOV enable.
- GFX MSI-X table entries for vectors 0-3: low/high message address, message data, per-vector mask bit, and PBA pending bits 0-1.

## Control Flow

There is no software control flow in this header. The implied control flow is hardware programming through external MMIO/config-space readers and writers:

- PCI capability discovery follows linked capability-list fields such as `CAP_ID`, `NEXT_PTR`, extended capability `CAP_VER`, and `NEXT_PTR` for VF6/VF7.
- Configuration flows can enable or disable IO, memory, bus mastering, parity/SERR handling, interrupts, MSI, MSI-X, ATS, ARI group behavior, PCIe error reporting, relaxed ordering, no-snoop, and FLR initiation through the exposed control bits.
- Error-handling flows can read status bits from PCI status, device status, AER status, BIF atomic error logs, RCC error logs, MSI/MSI-X pending bits, mailbox valid/ack bits, and transaction-pending bits; names with `CLEAR_` or `_CLR` imply external code writes clear bits after handling.
- HDP coherency flows request per-engine flushes via `GPU_HDP_FLUSH_REQ` and poll corresponding `GPU_HDP_FLUSH_DONE` bits for CP, SDMA, and reserved engine slots.
- Mailbox flows write transmit buffer DWORDs, assert transmit valid, observe/produce ACKs, read receive buffer DWORDs, and control valid/ack interrupt generation.
- Indirect MMIO flows set `MM_INDEX`/`MM_INDEX_HI` plus aperture selection and then read or write `MM_DATA`.
- MSI-X setup flows program vector address/data/control entries and observe PBA bits.

## State Represented

The constants describe bit-level state for several independent but mechanically repeated virtual-function register groups:

- VF6/VF7 PCI identity and resource state: IDs, class codes, BARs, ROM BAR, subsystem IDs, capability pointers, and interrupt pins.
- VF6/VF7 PCIe operational state: command/status bits, payload/read-request sizes, link speed/width, link training/clock/power-management indicators, completion timeout policy, atomic-operation support/control, LTR/TPH/OBFF related capability bits, FLR support/initiation, and AER state.
- Interrupt state: MSI and MSI-X enablement, vector table/PBA locations, per-message data/masks/pending fields, RCC GFX MSI-X vector entries, and mailbox interrupt-enable bits.
- Error-reporting state: PCI status errors, AER correctable/uncorrectable error status/mask/severity, AER header/TLP prefix logs, BIF atomic unsupported-request latches, BME-low DMA latches, and RCC SR-IOV/doorbell access status.
- Virtualization state: VF0-VF2 BIF/RCC PF/VF decode controls, function identifiers, IOV enable, doorbell aperture base/size/mode/enables, config memory sizing, and mailbox state.
- Coherency and transaction state: HDP register/memory flush controls, flush request/done bitmaps, master/slave transaction-pending bits, and GFX address LUT bypass.

## Dependencies

This chunk depends on the surrounding generated ASIC register ecosystem:

- Register address/offset definitions for NBIO 7.9.0 are required to use these shift/mask constants for actual MMIO or PCI config accesses.
- AMDGPU register helper macros or equivalent local bitfield code are needed to compose values from `__SHIFT` and `_MASK` constants and to preserve unrelated bits during read-modify-write operations.
- Correctness depends on consistency with the hardware register specification and the generator that emitted repeated VF6/VF7 and VF0-VF2 blocks.
- Adjacent chunks are needed for complete boundary registers: the range starts after the first part of `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` and ends before the rest of `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`.

No local C symbol dependency is introduced by this chunk itself because it defines only preprocessor constants.

## Risks

- The chunk begins mid-register. Only `ARI_FUNCTION_GROUP__SHIFT` and the masks for `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` are visible here; the preceding shifts and register comment are in the previous chunk.
- The chunk ends mid-register. For `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`, only the first four status shifts are visible; clear shifts and all masks continue beyond this range.
- VF6 and VF7 PCI config blocks are large repeated macro sets. A generator mismatch, stale offset pairing, or accidental VF index substitution would compile cleanly but target the wrong virtual function.
- Many fields imply different hardware semantics that the header cannot encode: read-only status, write-one-to-clear latches, self-clearing commands, capability-only readouts, and ordinary read/write controls all appear as plain masks.
- Error, FLR, ATS, ARI, MSI/MSI-X, and bus-mastering control bits can affect device isolation, interrupt delivery, and PCIe transaction behavior. External code must validate sequencing and access rights outside this header.
- The HDP flush request/done fields expose many one-bit engine slots, including reserved engines. Writers must avoid asserting reserved bits unless hardware documentation explicitly allows it.
- `0xFFFFFFFFL` masks and high-bit masks such as `0x80000000L` rely on consumers using unsigned-width-safe operations. Sign extension or wrong access width could corrupt field extraction in less careful code.

## Unresolved Cross-Chunk References

- Previous chunk: needed to complete `BIF_CFG_DEV0_EPF0_VF5_PCIE_ARI_CNTL` and confirm all visible VF5 ARI control fields.
- Previous chunks: needed to compare VF6/VF7 with VF0-VF5 PCI config blocks and confirm whether all virtual functions share identical field layouts.
- Next chunk: needed to complete `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` and continue the VF3 PF/VF decode block.
- Next chunks: needed to determine whether VF3 and later VF BIF/RCC blocks repeat the same BME, atomic, doorbell, HDP, mailbox, MMIO, RCC, and MSI-X patterns as VF0-VF2.
- External driver users: needed to determine which fields are actively referenced by runtime code, which are present only for generated completeness, and which names correspond to write-one-to-clear or read-only hardware behavior.


### chunk_6512bd8c5b5b_0016 lines 37236-38900

# Chunk Research: chunk_6512bd8c5b5b_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Line range: 37236-38900

## Scope And Role

This chunk is the final part of AMD NBIO 7.9.0's generated `*_sh_mask.h` register-field header. It contains only preprocessor definitions for register field shifts and masks, plus generated address-block comments and the closing `#endif` of the header guard. There are no functions, structs, enums, storage definitions, branches, loops, or direct MMIO accesses in this range.

The public surface is a generated C macro API following the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention. Runtime AMDGPU/NBIO code combines these constants with the matching register offset definitions from `nbio_7_9_0_offset.h` and register helper macros to compose, extract, clear, poll, or acknowledge hardware register fields.

The range starts in the middle of the `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` field set, then covers the remainder of VF3 and complete repeated register-field groups for virtual functions VF4, VF5, VF6, and VF7. The chunk ends at the file-level `#endif`.

## APIs And Register Macro Surface

The first visible lines complete `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`:

- Clear bits for unsupported-request atomic opcode, request-enable-low, length, and non-relaxed/order-related atomic status are shifted at bits `0x10` through `0x13`.
- Status masks for `UR_ATOMIC_OPCODE`, `UR_ATOMIC_REQEN_LOW`, `UR_ATOMIC_LENGTH`, and `UR_ATOMIC_NR` occupy low bits `0x00000001L` through `0x00000008L`.
- Clear masks occupy bits `0x00010000L` through `0x00080000L`.

For each visible BIF virtual function instance, the chunk defines the same main NBIF/BIFPFVFDEC1 register families. VF3 is partial because its `BIF_BME_STATUS` and the first `BIF_ATOMIC_ERR_LOG` shifts are before the chunk; VF4 through VF7 are complete in this range.

The BIF PF/VF decode register families include:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and `CLEAR_DMA_ON_BME_LOW` clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported atomic-request status bits and matching high-bit clear fields.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH` and `_LOW`: full-width doorbell self-ring GPA aperture base fields.
- `DOORBELL_SELFRING_GPA_APER_CNTL`: aperture enable, mode, and size fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`: one-bit flush or invalidate address/control fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: per-engine request and done bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines `RSVD_ENG0` through `RSVD_ENG19`, covering all 32 bits of the register.
- `BIF_TRANS_PENDING`: master and slave transaction-pending status bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: single `LUT_BYPASS` control bit.
- `MAILBOX_MSGBUF_TRN_DW0` through `DW3` and `MAILBOX_MSGBUF_RCV_DW0` through `DW3`: full-width mailbox transmit and receive data words.
- `MAILBOX_CONTROL`: transmit valid/ack and receive valid/ack handshake bits.
- `MAILBOX_INT_CNTL`: valid and ack interrupt enable bits.
- `BIF_VMHV_MAILBOX`: VM-to-hypervisor mailbox interrupt enables, transmit/receive data fields, valid bits, and ack bits.

For each visible `SYSPFVFDEC` address block, the chunk exposes:

- `MM_INDEX`: `MM_OFFSET` in bits 0-30 and `MM_APER` in bit 31.
- `MM_DATA`: full-width indexed MMIO data.
- `MM_INDEX_HI`: full-width high offset component.

For each visible RCC `BIFPFVFDEC1` block, the chunk exposes:

- `RCC_ERR_LOG`: invalid register access in SR-IOV status and doorbell read access status.
- `RCC_DOORBELL_APER_EN`: `BIF_DOORBELL_APER_EN`.
- `RCC_CONFIG_MEMSIZE` and `RCC_CONFIG_RESERVED`: full-width configuration fields.
- `RCC_IOV_FUNC_IDENTIFIER`: function identifier in bit 0 and `IOV_ENABLE` in bit 31.

For each visible RCC `BIFDEC2` block, the chunk exposes MSI-X table/PBA fields:

- `GFXMSIX_VECT0` through `GFXMSIX_VECT3` address-low, address-high, message-data, and control registers.
- Address-low fields use `MSG_ADDR_LO` shifted by 2 with mask `0xFFFFFFFCL`, reflecting the aligned low-address encoding.
- Address-high and message-data fields are full-width.
- Vector control exposes the one-bit `MASK_BIT`.
- `GFXMSIX_PBA` exposes pending bits 0 and 1.

## Control Flow

There is no executable control flow in this header chunk. All behavior is indirect: consumers include this header and use the macros in compile-time expressions when performing register read/modify/write operations.

The field names imply several hardware workflows implemented elsewhere:

- BME and atomic error handling code may read status bits, then write the corresponding clear fields.
- Doorbell aperture setup code may program GPA base high/low fields and aperture enable/mode/size controls per virtual function.
- HDP coherency code may request register or memory flush/invalidate operations and then observe `GPU_HDP_FLUSH_DONE` bits after writing matching request bits.
- BIF transaction quiesce paths may poll master/slave pending status before reset, power, or virtualization transitions.
- Mailbox users may write transmit data dwords, set transmit valid, wait for transmit ack, observe receive valid, read receive dwords, and issue receive ack.
- VMHV mailbox users may use a compact data/valid/ack protocol with optional transmit-ack and receive-valid interrupts.
- Indexed MMIO paths may select an offset with `MM_INDEX`/`MM_INDEX_HI` and transfer payload through `MM_DATA`.
- RCC/SR-IOV management code may inspect invalid-access and doorbell-read violations, enable doorbell apertures, expose memory size/reserved configuration, and identify whether a function is IOV-enabled.
- MSI-X setup code may program per-vector message address/data, mask individual vectors, and inspect pending bits.

The required ordering, locking, write-one-to-clear semantics, delays, polling intervals, and register access permissions are not represented in the macro constants.

## State And Invariants

This chunk defines state layout only. The hardware state represented by the macros is per-virtual-function NBIF/BIF/RCC register state for VF3 through VF7.

Important state classes include:

- Error and clear state: BME-low DMA status, unsupported atomic request causes, invalid SR-IOV register access, doorbell read access, and the corresponding clear fields where present.
- Doorbell state: self-ring GPA aperture base high/low, aperture enable, mode, and size, plus RCC doorbell aperture enable.
- Coherency flush state: HDP register/memory flush and invalidate controls and per-engine GPU HDP flush request/done bits.
- Engine bitmap state: `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` consistently map bit 0-9 to CP engines, bit 10-11 to SDMA engines, and bit 12-31 to reserved engine slots.
- Transaction state: BIF master and slave pending indicators.
- Address translation state: NBIF graphics address LUT bypass.
- Mailbox state: transmit and receive message buffers, valid/ack handshakes, interrupt enables, and VMHV compact mailbox valid/ack/data bits.
- Indirect MMIO state: low offset, aperture selector, high offset, and data register for indexed accesses.
- RCC configuration state: memory size, reserved config, function identifier, and IOV enable.
- MSI-X state: four vector address/data/control entries and a two-bit pending-bit array.

The repeated generated pattern is a key invariant: for VF4, VF5, VF6, and VF7, the register families and field layouts are structurally identical except for the `VF<n>` prefix. VF3 follows the same pattern but this chunk begins after the first few VF3 fields. Any code generation, parser, or documentation merger should preserve that per-VF regularity while respecting the chunk boundaries.

## Dependencies

The macros depend only on the C preprocessor and the surrounding include guard at compile time. They are useful only with external register-address and helper context:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h` supplies the matching `reg...` register offsets and base-index macros for these field names.
- AMDGPU register helper macros provide field insertion/extraction and read/modify/write mechanics using this `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` scheme.
- Runtime NBIO, SR-IOV, doorbell, HDP flush, mailbox, indirect-MMIO, and MSI-X handling code determines when these fields are read or written.
- Hardware generator inputs or AMD register specifications are needed for reset values, read/write permissions, enumerated values, clear semantics, and timing requirements.

Neighboring NBIO generated headers for other ASIC versions may have similar names, but they are not interchangeable ABI contracts. The `nbio_7_9_0` offset and mask headers must be used together.

## Risks And Edge Cases

- Generated shift/mask headers compile even if a constant is wrong. An incorrect mask can corrupt neighboring hardware fields, miss a status bit, fail to clear an error, or acknowledge the wrong interrupt/condition.
- The chunk starts inside `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG`; the register comment and first status shifts are outside this range. A per-register summary must merge with the previous chunk.
- VF3 lacks visible `BIF_BME_STATUS` definitions in this chunk, while VF4-VF7 include them. This is a chunk-boundary artifact, not necessarily a hardware layout difference.
- Several field names imply clear or acknowledge semantics, but the header does not say whether writes are write-one-to-clear, self-clearing, read-only, sticky, or require a readback.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` expose full 32-bit bitmaps including reserved engines. Consumers should avoid treating reserved bits as usable engine identifiers without hardware guidance.
- Address-low MSI-X fields mask off low alignment bits with `0xFFFFFFFCL`; callers must not assume this macro stores the complete raw low address without alignment handling.
- High-bit and full-width masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. Existing AMD helper conventions should be followed to avoid signedness and promotion issues in generic tooling.
- The final line is `#endif`; appending generated content or merging chunks incorrectly around this boundary can break the header guard structure.

## Unresolved Cross-Chunk References

- Lines before 37236 contain the start of `BIF_BX_DEV0_EPF0_VF3_BIF_ATOMIC_ERR_LOG` and the VF3 `BIF_BME_STATUS` definitions, needed for a complete VF3 BIFPFVFDEC1 register summary.
- Earlier chunks likely contain the corresponding VF0-VF2 register groups. This chunk only covers the tail of VF3 and VF4-VF7.
- The matching offset definitions in `nbio_7_9_0_offset.h` are outside this chunk and are required to map these field layouts to actual register addresses and base indices.
- Runtime consumers are not visible here. Any behavioral claims about doorbell setup, HDP flush polling, mailbox handshakes, SR-IOV error handling, indirect MMIO, or MSI-X programming are inferred from generated register and field names, not from executable code in this chunk.
- Reset defaults, access permissions, enumerated field meanings, and required sequencing are not present in this `*_sh_mask.h` range.

