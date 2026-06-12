# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_08bcb7d1a117_0001: lines 1-2526
- chunk_837a288b8d92_0002: lines 2527-5055
- chunk_272fe4c6dd20_0003: lines 5056-7582
- chunk_74f432e8daf0_0004: lines 7583-10033
- chunk_1024d8b39bcb_0005: lines 10034-12482
- chunk_90fe2f593b11_0006: lines 12483-14945
- chunk_9c2c68ed44fc_0007: lines 14946-17473
- chunk_9141e0256e74_0008: lines 17474-19914
- chunk_50376df135d8_0009: lines 19915-22338
- chunk_59ae4c404a8b_0010: lines 22339-24758
- chunk_15da81e59173_0011: lines 24759-27185
- chunk_9c5b7f288ddf_0012: lines 27186-29605
- chunk_e7004dfe06c6_0013: lines 29606-31992
- chunk_45e7ba53c46d_0014: lines 31993-34376
- chunk_58f42a65dd25_0015: lines 34377-36840
- chunk_3179f6957278_0016: lines 36841-39261
- chunk_2503172ef76f_0017: lines 39262-41698
- chunk_dfe81e0a9a91_0018: lines 41699-44121
- chunk_d87c49dd24e0_0019: lines 44122-46554
- chunk_bcaf83c90c4d_0020: lines 46555-48982
- chunk_af024d1a1517_0021: lines 48983-51443
- chunk_ddead815a6a1_0022: lines 51444-54410
- chunk_cb3b90fc44fe_0023: lines 54411-56956
- chunk_7a24c79111ee_0024: lines 56957-59434
- chunk_ff7e6cb18017_0025: lines 59435-61898
- chunk_a4595c4dfd65_0026: lines 61899-64332
- chunk_c8ea7de44237_0027: lines 64333-66794
- chunk_8483d997a219_0028: lines 66795-69224
- chunk_2ca7ff990858_0029: lines 69225-71656
- chunk_0775429ce19c_0030: lines 71657-74080
- chunk_3f89dee318e4_0031: lines 74081-76498
- chunk_0733f6f1f1d3_0032: lines 76499-78926
- chunk_6525819174a7_0033: lines 78927-81381
- chunk_a92aed168f03_0034: lines 81382-82050

## Synthesized Findings

### chunk_08bcb7d1a117_0001 lines 1-2526

# Chunk Research: chunk_08bcb7d1a117_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 1-2526

## Scope

This chunk is the opening slice of the generated AMD NBIO 4.3.0 register field mask header. It begins with the AMD/MIT-style license and the `_nbio_4_3_0_SH_MASK_HEADER` include guard, then defines compile-time C preprocessor constants for NBIO/BIF/RCC/GDC register bit positions and masks.

The range contains 2,103 visible `#define` entries: 1 include-guard define plus 1,051 `__SHIFT` constants and 1,051 `_MASK` constants. There are no functions, structs, enums, inline helpers, executable statements, or runtime declarations. The macro API follows the generated AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index and `REGISTER__FIELD_MASK` gives the packed field mask.

## APIs And Data Defined

The chunk exports field metadata for these address blocks:

- `nbio_nbif0_bif_bx_SYSDEC`: indirect PCIe index/data windows, BIOS/SBIOS/driver/FW scratch registers, graphics MMIO CAM address/remap/control fields, and scratch blocks.
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, and `nbio_nbif0_rcc_ep_dev0_BIFDEC1`: downstream/downport/endpoint PCIe controls for error reporting, hidden config decode, link-generation straps, LTR, DPA, requester ID, RX/TX policy, interrupt enable/status, PME, and endpoint capability straps.
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`: PF MMIO indirect index/data fields, including `MM_OFFSET`, `MM_APER`, and high offset metadata.
- `nbio_nbif0_bif_bx_BIFDEC1`: core BIF controls including bus coherency/stall behavior, reset/link train bits, interrupt control, clock request pad control, feature control, doorbell control and interrupts, framebuffer read/write enable, transaction pending fields, graphics address LUT entries, ring-buffer control/base/read/write pointers, and MP1 interrupt control.
- `nbio_nbif0_rcc_dev0_BIFDEC1` and `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`: RCC device-level SR-IOV, BACO, reset, VDM, margining, GPU IOV, console IOV, peer register and framebuffer windows, bus number capture/listing, XDMA aperture, config aperture, peer BAR offsets, MSI-X vector/PBA table fields, and several endpoint function controls.
- `nbio_nbif0_rcc_strap_BIFDEC1`: strap-derived capability/configuration fields for BIF, port, and endpoint functions. This is the largest visible group and includes PCIe generation enable/disable straps, ROM/VGA/GPU IOV related straps, LTR/ASPM/timer settings, ACS/AER/ARI/ATS/PASID/VC/DPA/MSI/MSI-X/PME capability straps, BAR sizing, subsystem/device IDs, alternate protocol/RTR/DOE controls, and endpoint function 0/1 strap fields.
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`: PF-visible BIF status and error logs, doorbell self-ring GPA aperture, HDP coherency flush controls, per-engine GPU HDP flush request/done bits, transaction pending bits, and address LUT bypass.
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`: PF endpoint RCC error log, doorbell aperture enable, config memory size/reserved fields, and IOV function identifier.
- `nbio_nbif0_gdc_GDCDEC`: GDC fields for SHUB non-PF MMREG request handling, NBIF graphics doorbell status, ATDMA arbitration/misc control, and GDC ATOMIC-related controls.
- `nbio_nbif0_bif_bx_dev0_epf0_vf0_BIFPFVFDEC1`: VF0 BIF equivalents for HDP flush request/done, transaction pending, LUT bypass, mailbox transmit/receive buffers, mailbox handshakes, mailbox interrupt enable, and compact VM/HV mailbox fields.
- `nbio_nbif0_bif_bx_dev0_epf0_vf0_SYSPFVFDEC`: VF0 MMIO indirect index/data/high-index fields.
- `nbio_nbif0_rcc_dev0_epf0_vf0_BIFPFVFDEC1`: the first VF0 RCC error-log and doorbell-aperture-enable fields; this block continues beyond the requested range.

Some comment-only register headings have no field defines in this chunk, for example `BIF_BX0_BIF_RLC_INTR_CNTL`, `BIF_BX0_BIF_VCE_INTR_CNTL`, `BIF_BX0_BIF_UVD_INTR_CNTL`, `BIF_BX0_CC_BIF_BX_PINSTRAP0`, `RCC_STRAP0_RCC_DEV0_EPF1_STRAP20` through `STRAP25`, and `RCC_STRAP0_RCC_DEV0_EPF1_STRAP7`. These likely represent reserved, absent, or generated-empty register definitions.

## Control Flow

There is no runtime control flow in this chunk. It contributes to driver control flow only through compile-time constants used by AMDGPU register helpers.

Typical consuming flow:

1. NBIO 4.3.0 implementation code includes `nbio_4_3_0_offset.h` for register addresses and this `nbio_4_3_0_sh_mask.h` file for field masks and shifts.
2. Driver code builds or decodes register values with token-pasting helpers such as `REG_SET_FIELD`/`REG_GET_FIELD`, or with direct mask/shift expressions.
3. The resulting values are read from or written to MMIO/SMN/PCIe-facing hardware registers by the relevant NBIO, BIF, RCC, SMU, SR-IOV, doorbell, interrupt, or HDP-flush paths.

Within this range, the implied hardware flows are register programming flows rather than software algorithms: PCIe capability/strap interpretation, SR-IOV PF/VF configuration, endpoint/downstream error handling, BIF bus and reset controls, doorbell routing, mailbox handshakes, HDP coherency flush request/done synchronization, and GPU IOV/peer aperture setup.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable hardware state:

- Scratch registers provide firmware, BIOS, SBIOS, and driver communication/storage fields.
- PCIe/RCC controls affect error reporting, hidden configuration register decode, link generation capability, LTR/DPA/PME behavior, requester IDs, RX/TX policy, atomic/PASID/TPH handling, and interrupt status/enable/clear bits.
- BIF control fields affect MMIO indirect access, VGA/GPU memory coherency, HDP flush behavior, doorbell monitor and interrupt behavior, framebuffer enable, transaction-pending status, reset behavior, and BIF ring-buffer operation.
- Strap fields model latched hardware/platform capabilities, including PCIe generation support, BAR sizing, virtual function mapping, SR-IOV/GPUIOV, ACS/AER/ATS/PASID/DPA/MSI/MSI-X/PME/DOE/RTR capability exposure, and endpoint/port identity values.
- PF/VF mailbox fields encode transmit/receive message buffers plus valid/ack handshakes; misuse can desynchronize host/guest or PF/VF communication.
- HDP flush request/done fields expose per-engine bits for CP0-CP9, SDMA0-SDMA1, and reserved engine slots, providing synchronization state for cache/coherency operations.

Because all data is compile-time macro data, failures manifest in consumers as incorrect hardware programming or incorrect status decoding rather than local memory corruption.

## Dependencies

- Direct in-tree includes found for this header are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- These consumers include the matching `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies register address macros. This chunk supplies only bitfield positions and masks.
- Common AMDGPU register helper macros and generated-access patterns depend on exact macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The register names overlap conceptually with other generated NBIF/NBIO generations, but this file is ASIC-specific contract data. Similar macro names in other headers, such as `nbif_6_3_1_sh_mask.h`, must not be assumed interchangeable because masks can differ.
- The header guard opened in this chunk is closed much later in the 82,050-line source file, outside the requested range.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single incorrect shift or mask can silently target the wrong hardware bit, especially for control fields that enable/disable error reporting, SR-IOV access, doorbells, resets, or HDP flushes.
- Macro spelling is part of the API. Token-pasting consumers will fail to compile if a register or field macro is renamed even when the numeric value is unchanged.
- Repeated indexed register families must remain aligned. Examples include BIOS/SBIOS/driver/FW scratch registers, GFX MMIO CAM entries, NBIF GFX address LUT entries, DPA substate power allocation entries, peer framebuffer offsets, MSI-X vectors, power-budget strap entries, HDP flush engine bits, and mailbox DW0-DW3 buffers.
- Some masks are full-width `0xFFFFFFFFL`, while others are one-bit or narrow multi-bit fields. Consumers must preserve reserved bits appropriately when doing read-modify-write sequences.
- Several fields are status/clear or request/done pairs. Examples include PCIe error-received clear bits, doorbell interrupt clear/status bits, BIF atomic error clear bits, HDP flush request/done, and mailbox valid/ack bits. Treating them as ordinary persistent configuration bits can lose events or wedge handshakes.
- Strap fields represent latched hardware or firmware policy. Runtime code should normally treat them as capability inputs, not arbitrary software configuration knobs.
- Comment-only register headings may tempt consumers to assume missing masks exist. Absence of field macros in this chunk means code cannot use standard generated field helpers for those headings without definitions elsewhere.
- This is generated-style hardware data. Manual edits risk diverging from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The chunk starts at the file prologue and opens the include guard, but the closing `#endif` is outside this range.
- The source file continues for tens of thousands of lines after line 2526 with additional NBIO 4.3.0 field definitions. This chunk is not a complete per-file model.
- Line 2526 ends immediately after `RCC_DEV0_EPF0_VF0_RCC_DOORBELL_APER_EN__BIF_DOORBELL_APER_EN_MASK`. The same VF0 RCC block continues at line 2527 with `RCC_DEV0_EPF0_VF0_RCC_CONFIG_MEMSIZE`, `RCC_DEV0_EPF0_VF0_RCC_CONFIG_RESERVED`, `RCC_DEV0_EPF0_VF0_RCC_IOV_FUNC_IDENTIFIER`, and then a VF0 BIFDEC2 MSI-X block.
- Register addresses, base indexes, and address-block offsets are not available from this chunk alone; they must be resolved from `nbio_4_3_0_offset.h` and surrounding AMDGPU register access code.
- Actual programming paths for the visible masks are outside this header. The direct consumers include the header, but the chunk itself does not show which fields are actively used by NBIO 4.3.0 initialization, SMU PPT logic, SR-IOV setup, reset handling, or interrupt paths.
- The generated-empty/comment-only register headings need cross-file or later-source confirmation before concluding whether they are intentionally reserved, unsupported in NBIO 4.3.0, or represented by address-only macros in the matching offset header.


### chunk_837a288b8d92_0002 lines 2527-5055

# Chunk Research: chunk_837a288b8d92_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 2527-5055

## Scope

This chunk is a generated AMD NBIO 4.3.0 register field mask header section. It contributes preprocessor constants only: `__SHIFT` values and `_MASK` values for fields in SR-IOV virtual-function NBIF/RCC register blocks. There are no C functions, structs, or executable statements in the range.

The chunk starts inside the VF0 RCC PF/VF decode block at `RCC_DEV0_EPF0_VF0_RCC_CONFIG_MEMSIZE`, covers the VF0 RCC MSI-X table block, then covers complete VF1 through VF7 register mask sets, and ends inside the VF8 `GPU_HDP_FLUSH_DONE` definitions. Within this line range there are 2,065 `#define` lines grouped under 374 register comments.

## APIs And Macro Surface

The exported API is the macro namespace consumed by driver code and register helper macros. Each register field appears as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit position of the field.
- `<REGISTER>__<FIELD>_MASK`, the already-shifted bitmask for that field.

Register families visible in this chunk include:

- VF0 partial RCC fields: `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, `RCC_IOV_FUNC_IDENTIFIER`, and `GFXMSIX_*`.
- VF1-VF7 full BIF PF/VF decode fields: BME status, atomic error logging, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done, transaction pending, GFX address LUT bypass, mailbox data/control/interrupt fields, VM/HV mailbox fields, and MM index/data access fields.
- VF1-VF7 full RCC PF/VF decode fields: SR-IOV error logging, doorbell aperture enable, config memory size/reserved, IOV function identifier, and graphics MSI-X vector/PBA fields.
- VF8 partial BIF PF/VF decode fields through the start of `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_DONE`.

The complete VF1-VF7 sets are mechanically repeated. Each complete VF contributes the same 274 field macros, with the virtual-function number embedded in the macro prefix. VF0 contributes only 44 macros in this chunk because earlier VF0 BIF/RCC fields are above the requested range; VF8 contributes 103 macros because its register block continues below the requested range.

## Control Flow

There is no runtime control flow in this chunk. It is declarative data exposed to the C preprocessor.

The implied use flow is external: code includes `nbio_4_3_0_offset.h` for register offsets and this file for field layout, then uses register helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, or related AMDGPU access macros to pack, mask, read, and write hardware register fields. The addressBlock comments indicate hardware decode regions, not executable branches.

## State And Hardware Semantics

The macros describe state held in NBIO/RCC hardware registers:

- BME and atomic error state: `BIF_BME_STATUS` exposes `DMA_ON_BME_LOW` and a clear bit; `BIF_ATOMIC_ERR_LOG` exposes unsupported-request atomic error bits plus per-bit clear fields.
- Doorbell state: `DOORBELL_SELFRING_GPA_APER_*` holds a guest-physical aperture base, enable, mode, and size; `RCC_DOORBELL_APER_EN` controls RCC doorbell aperture exposure.
- HDP coherency state: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, flush-only, invalidate-only, `GPU_HDP_FLUSH_REQ`, and `GPU_HDP_FLUSH_DONE` expose per-engine CP0-CP9, SDMA0-SDMA1, and reserved-engine bits.
- Transaction/mailbox state: `BIF_TRANS_PENDING`, mailbox transmit/receive data words, mailbox control valid/ack bits, mailbox interrupt enables, and `BIF_VMHV_MAILBOX` VM/HV handshake fields.
- MM indirect access state: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` expose offset, aperture, data, and high-offset fields.
- RCC SR-IOV/config state: invalid-register-access and doorbell-read error log bits, config memory size/reserved fields, function identifier, and IOV enable.
- MSI-X state: four `GFXMSIX_VECT*` entries per visible RCC BIFDEC2 block, each with low/high message address, message data, and mask control, plus `GFXMSIX_PBA` pending bits.

These definitions do not allocate or mutate state themselves; they define bit positions for hardware state manipulated elsewhere.

## Dependencies

This header depends on the surrounding generated AMD ASIC register convention:

- The include guard and license are defined at the top of `nbio_4_3_0_sh_mask.h` outside this chunk.
- Register offsets and base indices are in the sibling `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`.
- Direct C includes of this mask header in the tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` and two SMU13 power-management files, `smu_v13_0_0_ppt.c` and `smu_v13_0_7_ppt.c`.
- Driver consumers rely on AMDGPU/SOC15 register access and field-packing helpers; this chunk supplies the mask/shift constants those helpers need.

The field names mirror hardware specification names. Meaning beyond bit placement, access permissions, reset values, and write-one-to-clear behavior is not encoded in this header and must be confirmed against the generated offset file, hardware docs, or consuming driver logic.

## Risks And Edge Cases

- This is generated register metadata. Manual edits risk desynchronizing field masks from the ASIC register database and from `nbio_4_3_0_offset.h`.
- The chunk boundaries split logical generated blocks. VF0 definitions in this report are incomplete without the previous chunk, and VF8 definitions are incomplete without the following chunk.
- Many fields are single-bit control/status fields, but some masks are full-width `0xFFFFFFFFL` fields. Callers must avoid applying `REG_SET_FIELD` assumptions where a raw full-register value is expected.
- Clear fields such as `CLEAR_DMA_ON_BME_LOW` and `CLEAR_UR_ATOMIC_*` are distinct from status fields. Treating clear masks as ordinary persistent state could acknowledge or clear hardware errors unintentionally.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE` have identical per-engine bit layouts for complete VFs. Consumers must pair request and done registers correctly and use the right VF/PF namespace.
- MSI-X low address fields start at bit 2 with mask `0xFFFFFFFC`, so low two address bits are intentionally not represented. Code that builds message addresses must preserve the alignment semantics.
- The `L` suffix on masks means the literal type follows C `long` sizing rules. Kernel code typically handles these as unsigned 32-bit register values, but generated constants should not be widened or sign-interpreted carelessly.

## Unresolved Cross-Chunk References

- The VF0 BIFPFVFDEC1, VF0 SYSPFVFDEC, and beginning of VF0 RCC BIFPFVFDEC1 definitions are above line 2527.
- The VF8 `GPU_HDP_FLUSH_DONE` masks, remaining VF8 register families, and later VF blocks continue below line 5055.
- PF-level equivalents such as `BIF_BX_PF_GPU_HDP_FLUSH_DONE__CP*_MASK` and non-VF NBIO/RCC register fields are outside this chunk but are used by `nbio_v4_3.c`.
- Offset macros with `reg...` prefixes and `*_BASE_IDX` definitions are not in this file; they must be merged from `nbio_4_3_0_offset.h` to form concrete MMIO addresses.
- Runtime policy for SR-IOV VF setup, mailbox protocols, interrupt/MSI-X programming, and HDP flush polling lives in driver code and firmware interactions outside this generated header.


### chunk_272fe4c6dd20_0003 lines 5056-7582

# Chunk Research: chunk_272fe4c6dd20_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 5056-7582

## Scope And Purpose

This chunk is part of a generated AMD NBIO 4.3.0 shift/mask header. It exports C preprocessor constants for hardware register bitfield shifts and masks. The visible register families are for NBIF/RCC PCIe SR-IOV virtual functions, mainly `BIF_BX_DEV0_EPF0_VF8` through `VF15`, with the range starting inside VF8 and ending inside VF15.

There are no functions, structs, enums, runtime branches, local variables, or include statements in this range. The public API is entirely macro based:

- `<REGISTER>__<FIELD>__SHIFT` defines the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` defines the field mask in the same 32-bit register.
- Register block comments such as `// addressBlock: nbio_nbif0_bif_bx_dev0_epf0_vf10_BIFPFVFDEC1` group macros by generated hardware address block.

The chunk is declarative data for AMDGPU register programming code. It must be paired with register offset/address definitions elsewhere; this `*_sh_mask.h` file names fields and bit positions only.

## Register Family Map

- Lines 5056-5182: tail of `BIF_BX_DEV0_EPF0_VF8` BIF/PFVF definitions. The range starts after the `CP0` shift for `GPU_HDP_FLUSH_DONE`, then includes the rest of the `GPU_HDP_FLUSH_DONE` shifts and masks, `BIF_TRANS_PENDING`, `NBIF_GFX_ADDR_LUT_BYPASS`, four transmit and four receive mailbox message-buffer DWORDs, mailbox control/interrupt fields, and `BIF_VMHV_MAILBOX`.
- Lines 5184-5195: `nbio_nbif0_bif_bx_dev0_epf0_vf8_SYSPFVFDEC` indirect MMIO aperture fields: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`.
- Lines 5198-5273: `RCC_DEV0_EPF0_VF8` RCC status/configuration and MSI-X field definitions, including `RCC_ERR_LOG`, doorbell aperture enable, config memory size/reserved fields, IOV function identifier, MSI-X vectors 0-3, and pending-bit array.
- Lines 5276-5608: complete visible `VF9` pattern, covering BIF/PFVF fields, indirect MM fields, RCC status/configuration, and RCC MSI-X vectors/PBA.
- Lines 5611-5943: complete visible `VF10` pattern with the same BIF, mailbox, MM, RCC, and MSI-X groups.
- Lines 5946-6278: complete visible `VF11` pattern with the same groups.
- Lines 6281-6613: complete visible `VF12` pattern with the same groups.
- Lines 6616-6948: complete visible `VF13` pattern with the same groups.
- Lines 6951-7283: complete visible `VF14` pattern with the same groups.
- Lines 7286-7582: first part of the `VF15` pattern, through `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI__MSG_ADDR_HI__SHIFT`. The matching mask and later VF15 MSI-X vector fields continue after this chunk.

## API Surface

The macros exported in this chunk define bit encodings for several recurring virtual-function register groups:

- `BIF_BME_STATUS`: `DMA_ON_BME_LOW` status and `CLEAR_DMA_ON_BME_LOW` clear bit.
- `BIF_ATOMIC_ERR_LOG`: unsupported-request atomic error bits for opcode, request-enable-low, length, and non-relaxed/non-request attributes, plus clear bits in the upper halfword.
- `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `..._BASE_LOW`, and `..._CNTL`: 64-bit doorbell aperture base components and enable/mode/size control fields.
- `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL`, and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL`: one-bit HDP flush/invalidate trigger address fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: 32 one-bit slots for engines `CP0`-`CP9`, `SDMA0`, `SDMA1`, and `RSVD_ENG0`-`RSVD_ENG19`.
- `BIF_TRANS_PENDING`: master/slave transaction-pending bits.
- `NBIF_GFX_ADDR_LUT_BYPASS`: one-bit LUT bypass control.
- `MAILBOX_MSGBUF_TRN_DW0`-`DW3` and `MAILBOX_MSGBUF_RCV_DW0`-`DW3`: full 32-bit message payload fields.
- `MAILBOX_CONTROL` and `MAILBOX_INT_CNTL`: transmit/receive valid/ack handshake bits and interrupt enables.
- `BIF_VMHV_MAILBOX`: compact VM/HV mailbox control with interrupt enables, 4-bit transmit/receive data fields, valid bits, and ack bits.
- `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`: indirect MM register address/data interface, including a 31-bit offset, aperture select bit, full data field, and high offset field.
- `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`: RCC-side SR-IOV error/configuration fields.
- `RCC_GFXMSIX_VECT<n>_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` and `RCC_GFXMSIX_PBA`: MSI-X table/PBA field definitions for vectors 0-3 where complete in this chunk.

## Control Flow

There is no runtime control flow. The ordering is generated and structural:

1. Each virtual function's BIF/PFVF decode block defines status, error, doorbell, HDP flush, transaction, LUT, and mailbox fields.
2. Each visible `SYSPFVFDEC` block defines the indirect MM aperture fields for the same virtual function.
3. Each RCC `BIFPFVFDEC1` block defines error/config/identity fields.
4. Each RCC `BIFDEC2` block defines MSI-X vector and pending-bit fields.
5. The pattern repeats by incrementing the virtual-function suffix from `VF8` to `VF15`.

The chunk boundaries interrupt this declarative order: the first line is not the start of the VF8 register family, and the final line is not the end of the VF15 MSI-X family.

## State And Data Model

This header stores no mutable software state. It models hardware state as compile-time constants for read, write, and read-modify-write operations performed elsewhere.

The modeled hardware state includes:

- Per-VF PCIe bus-master, atomic-error, transaction-pending, and SR-IOV access state.
- Per-VF doorbell aperture base/control state, including size and mode fields.
- Per-VF HDP coherency flush request/done state, split by graphics command processors, SDMA engines, and reserved engine slots.
- Per-VF mailbox payload and handshake state for guest/host or VM/HV communication.
- Per-VF indirect MM aperture state used to index and read/write larger register spaces.
- RCC-side error logging, doorbell aperture gating, memory-size/configuration, IOV identity, and MSI-X interrupt-delivery state.

The critical invariant is the pairing of every `*_MASK` with its corresponding `*__SHIFT`. Callers can compile successfully while extracting or composing incorrect register values if a mask from one VF, vector, or field is paired with a shift from another.

## Dependencies And Integration Points

- Direct language dependency is only the C preprocessor; these macros are consumed by C source and other headers.
- The surrounding file-level include guard and earlier macro definitions are outside this chunk.
- Register offset/address headers for NBIO 4.3.0 are required to turn these field definitions into actual MMIO accesses.
- AMDGPU register helpers and low-level SR-IOV, PCIe, mailbox, interrupt, doorbell, and HDP-flush code depend on these names and bit encodings.
- The repeated naming convention ties these macros to generated ASIC register databases; downstream code often constructs register operations by combining a register address macro from another file with the `__SHIFT` and `_MASK` macros here.

## Risks

- Boundary truncation: line 5056 omits `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_DONE__CP0__SHIFT`, which is on line 5055, and the final VF15 MSI-X vector definitions continue after line 7582.
- Generated-data drift: this file is likely generated from hardware register descriptions. Manual edits or regeneration from the wrong NBIO database would silently misprogram hardware while still compiling.
- Repetition risk: the VF9-VF14 blocks are highly repetitive. A single off-by-one suffix, vector number, mask, or shift can be hard to detect visually.
- Full-width field risk: payload/config macros using `0xFFFFFFFFL` represent intentional full-register fields, not missing subfield definitions.
- Reserved engine bits: `RSVD_ENG0`-`RSVD_ENG19` are exposed as bit definitions. Callers need external hardware knowledge before treating reserved engine slots as programmable features.
- Handshake semantics are not encoded: mailbox valid/ack and interrupt-enable fields require ordering and polling rules from driver code or hardware documentation; this chunk only gives bit locations.
- MSI-X address alignment is implied by masks: `MSG_ADDR_LO` uses shift `0x2` and mask `0xFFFFFFFCL`, so callers must preserve the low alignment bits according to PCIe MSI-X semantics.

## Unresolved Cross-Chunk References

- Earlier lines define the start of the `VF8` block, including `BIF_BX_DEV0_EPF0_VF8_GPU_HDP_FLUSH_REQ` and the first `GPU_HDP_FLUSH_DONE` shift.
- Later lines finish `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`, the rest of VF15 MSI-X vectors, and the subsequent address blocks.
- The file-level header guard, license/provenance comments, and preceding NBIO register families are outside this chunk.
- Register address macros and call sites that use these masks are outside this `*_sh_mask.h` chunk.
- Runtime sequencing for HDP flushes, mailbox handshakes, doorbell aperture programming, SR-IOV error clearing, and MSI-X table programming must be resolved from other driver code and hardware documentation.


### chunk_74f432e8daf0_0004 lines 7583-10033

# Chunk Research: chunk_74f432e8daf0_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 7583-10033

## Scope

This chunk is part of a generated AMD NBIO register shift/mask header. It exposes C preprocessor constants for bit positions and masks, not callable functions or runtime data structures. The chunk begins inside the `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI` register definition, covers the tail of the VF15 GFX MSI-X table, then covers most of the `PSWUSCFG0_0` PCIe upstream-switch configuration block and the beginning-to-mid portion of the `BIF_CFG_DEV0_RC0` root-complex configuration block.

The visible address blocks are:

- `nbio_pcie0_pswuscfg0_cfgdecp`, starting at line 7621.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, starting at line 9321.

## APIs And Exports

The public surface is a large set of `#define` constants following the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask value, usually with an `L` suffix.

Important register families visible in this chunk:

- `RCC_DEV0_EPF0_VF15_GFXMSIX_*`: MSI-X vector register field masks for VF15, including vector address high/low, message data, vector mask bit, and pending-bit array fields.
- `PSWUSCFG0_0_*`: PCI-compatible and PCIe capability/config-space field masks for an upstream-switch configuration endpoint. This includes vendor/device IDs, command/status, bus ranges, memory/prefetchable windows, MSI, PM, PCIe capabilities, AER, VC, ACS, multicast, LTR, ARI, DLF, 16 GT/s PHY, lane equalization, lane margining, and 32 GT/s PHY fields.
- `BIF_CFG_DEV0_RC0_*`: root-complex PCI/PCIe config-space field masks. The chunk includes conventional PCI header fields, PM/PCIe capabilities, link/device/slot capabilities and controls, MSI fields including extended message data, SSID, vendor-specific enhanced capability, VC capability/resource fields, and the first macro for device serial number enhanced capability.

There are no inline helper macros, function-like macros, typedefs, enums, structs, or exported symbols in this chunk. Consumers are expected to combine these mask/shift constants with offset definitions from the paired `nbio_4_3_0_offset.h` header and with register access helpers elsewhere in the AMDGPU driver.

## Control Flow

There is no executable control flow. The file is compile-time data for register field extraction and construction.

The logical flow of the chunk is register-table ordering:

1. Finish a previous MSI-X VF15 register table. The first line in range is only the mask part of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`; its shift macro and preceding vector register context are outside the chunk.
2. Define complete VF15 MSI-X vector 1 message data/control, vectors 2 and 3, and the pending-bit array.
3. Enter `PSWUSCFG0_0` and enumerate config-space fields in PCI capability order, moving from basic header fields through PCIe capabilities, advanced error reporting, secondary PCIe capabilities, lane equalization and margining, and 32 GT/s capability support.
4. Enter `BIF_CFG_DEV0_RC0` and start a similar root-complex config-space register map, including bridge/root-port fields such as slot capability/control/status that do not appear in the same way in the upstream-switch block.
5. End inside `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`; only its `CAP_ID` shift macro is included in this chunk, while the rest of that register continues in the next chunk.

## State And Data Semantics

The constants encode hardware register state layout:

- Address/data fields are often full-width masks such as `0xFFFFFFFFL`; low-address fields for MSI/MSI-X use a shift of `0x2` and masks ending in `...FFFCL`, reflecting alignment.
- Boolean controls and statuses use one-bit masks, such as MSI enable, interrupt disable, link-training flags, VC negotiation pending, ACS enables, and per-vector MSI-X mask bits.
- Multi-bit fields describe capability values or selectors, including PCIe max payload/request size, link speed/width, ASPM/L1 controls, error severities, ECRC capabilities, VC arbitration, traffic-class maps, lane equalization presets, margining controls/status, and 32 GT/s control/status values.
- Capability-list registers consistently provide `CAP_ID`, `CAP_VER` where applicable, and `NEXT_PTR` masks. Software traversing capability structures depends on these fields matching the paired config-space offsets.
- Status fields for PCIe/AER, link state, lane equalization, margining, VC negotiation, and power management are read/clear or read-only in hardware, but this header itself does not encode access policy.

Because this is a generated mask header, the "state" lives in hardware registers; the file only records how software should isolate or position individual bits.

## Dependencies

Direct compile-time dependencies are minimal:

- The chunk is guarded by the file-level include guard defined outside this range.
- Register addresses for these names are defined separately in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk supplies only field layout, not addresses.
- The full header is included by at least AMDGPU NBIO and SMU source files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- The same generated register families appear in related ASIC headers, for example NBIF/NBIO offset and mask headers for other versions. Those are useful for consistency checks but are not included by this file.

Runtime use depends on AMDGPU register read/write helpers, bitfield helper macros, and PCIe/NBIO programming paths outside this chunk. This chunk does not show those users directly.

## Risks

- Boundary risk: line 7583 starts in the middle of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI`, and line 10033 starts but does not complete `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`. Any merged file report must stitch those split definitions with adjacent chunks.
- Generated-header drift: masks and shifts must stay synchronized with `nbio_4_3_0_offset.h` and with hardware register XML/spec sources. Manual edits would be high risk because consumers rely on exact bit positions.
- Silent compile-time failure modes: wrong masks generally compile cleanly but can corrupt PCIe configuration, error handling, MSI/MSI-X routing, virtual-channel setup, lane equalization, or margining behavior at runtime.
- Width/suffix sensitivity: these macros mix 8-, 16-, and 32-bit fields while using C integer constants with an `L` suffix. Call sites must use suitable integer widths and must not assume all masks are 32-bit register masks.
- Repetition risk: `PSWUSCFG0_0` and `BIF_CFG_DEV0_RC0` have many parallel PCIe capability definitions with similar names but different prefixes and sometimes different applicable fields. Copy/paste or automated-generation mistakes can be hard to spot in review.
- Hardware-side semantics are not visible here. The header cannot distinguish read-only, write-one-to-clear, reserved, strap-derived, or side-effecting fields.

## Unresolved Cross-Chunk References

- The start of `RCC_DEV0_EPF0_VF15_GFXMSIX_VECT1_ADDR_HI` is in the previous chunk, along with VF15 vector 0 and vector 1 address-low context.
- The complete `RCC_DEV0_EPF0_VF15` address block begins before this chunk and should be summarized with earlier VF/PF/SR-IOV related chunks.
- The `PSWUSCFG0_0` block probably continues or has neighboring address definitions in the paired offset header outside this chunk. Its complete role needs correlation with the previous and next chunks of this same header.
- The `BIF_CFG_DEV0_RC0` root-complex block continues after line 10033. Device serial number, AER continuation, and later enhanced capabilities are unresolved here.
- Actual driver control paths using these masks are outside this header. The per-file report should correlate this mask chunk with `nbio_4_3_0_offset.h`, `nbio_v4_3.c`, and SMU PPT files that include the header.


### chunk_1024d8b39bcb_0005 lines 10034-12482

# Chunk Research: chunk_1024d8b39bcb_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 10034-12482

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, include directives, or include-guard boundaries are visible in this range.

The range defines 2,124 `#define` entries for PCI/PCIe configuration-space bit positions and masks. The naming convention follows the rest of AMD's generated ASIC headers: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the field mask. Consumers combine these macros with matching register-address constants from `nbio_4_3_0_offset.h` and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## APIs And Data Defined

The chunk exports compile-time field metadata for two adjacent NBIO configuration address blocks:

- The first part continues the `BIF_CFG_DEV0_RC0` PCIe root-complex capability region. It starts inside the Device Serial Number enhanced capability list and covers serial-number data words, Advanced Error Reporting status/mask/severity/control/header-log/TLP-prefix-log fields, Secondary PCIe capability and lane equalization controls for lanes 0-15, ACS capability/control, Data Link Feature capability/status, 16 GT and 32 GT PHY/link/equalization fields, margining controls/status for lanes 0-15, alternate protocol fields, and RTR fields.
- Line 11082 marks a new address block, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, after which the chunk defines `BIF_CFG_DEV0_EPF0_0` endpoint/PF0-style PCI configuration and PCIe extended capability fields.
- The EPF0 section includes standard PCI configuration fields: vendor ID, device ID, command, status, revision, class code, cache line/latency/header/BIST, BARs, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency, and vendor/adapter capability metadata.
- It then defines power-management capability/status-control fields, PCIe capability/device/link fields, MSI and MSI-X capability/table/PBA fields, vendor-specific enhanced capability fields, virtual-channel resources, device serial number, Advanced Error Reporting, BAR capability controls, power budget capability/data, Dynamic Power Allocation, Secondary PCIe lane equalization, ACS, PASID, Multicast, LTR, ARI, SR-IOV, Data Link Feature, and the first line of the EPF0 16 GT PHY enhanced capability list.

The repeated families are part of the macro API. Examples include lane equalization blocks for lanes 0-15, margining control/status pairs for lanes 0-15, BAR capability/control pairs for BAR1-BAR6, DPA substate power allocation entries 0-7, SR-IOV VF BAR entries 0-5, and VC0/VC1 resource blocks.

## Control Flow

There is no runtime control flow in this chunk. The visible macros affect driver control flow indirectly by allowing consuming C code to compose, update, and decode register values.

Typical consuming flow is:

1. NBIO 4.3 C code includes `nbio/nbio_4_3_0_offset.h` for register addresses and `nbio/nbio_4_3_0_sh_mask.h` for field layouts.
2. The code reads an MMIO or PCI configuration register, uses generated masks/shifts through field helpers, and writes the result back if it is programming hardware state.
3. Error-handling or feature-discovery paths may decode status/capability fields such as AER status bits, PCIe link/equalization status, ACS/PASID/ARI/SR-IOV capabilities, MSI/MSI-X layout, or power-management capability state.

Within this range, the implied hardware flows are PCIe configuration and capability management rather than algorithmic software logic: capability-list traversal, PCI command/status programming, link training/equalization reporting, AER status/masking/severity handling, virtualization setup through SR-IOV fields, interrupt capability setup through MSI/MSI-X fields, and optional PCIe feature controls for ACS, PASID, LTR, ARI, DPA, DLF, BAR sizing, and multicast.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable NBIO/PCIe hardware state:

- PCI command/status fields control or report I/O space, memory space, bus mastering, special cycles, parity response, SERR, fast back-to-back behavior, interrupt disable, detected parity error, signaled target abort, received target/master abort, signaled system error, and parity error detection.
- PCIe device/link capability and control fields describe payload size, phantom functions, extended tags, L0s/L1 latency, ASPM, read request size, common clock, retraining, slot clock, link bandwidth management, equalization status, completion timeout behavior, atomic operation support, OBFF, LTR, TPH, emergency power reduction, 10-bit tags, and other feature bits.
- AER fields describe uncorrectable and correctable error status, masks, severity policy, ECRC controls, header logs, TLP prefix logs, and root/endpoint reporting metadata.
- MSI/MSI-X fields describe message-control capabilities, message address/data registers, mask/pending bits, table offsets/BIRs, and PBA offsets/BIRs.
- SR-IOV fields describe VF enable/migration/MSE/ARI/10-bit-tag controls, VF counts and strides, VF device IDs, page-size negotiation, VF BARs, and migration-state array location.
- ACS, PASID, ARI, multicast, LTR, DPA, DLF, power-budget, BAR-control, lane equalization, lane margining, 16 GT, and 32 GT fields represent optional PCIe feature state that can change link behavior, routing/isolation, latency tolerance, virtualization exposure, diagnostics, and power behavior.

The main practical effect of these definitions is correctness of bit packing. A wrong shift or mask would not corrupt memory in this header, but it could cause consumer code to set, clear, preserve, or test the wrong hardware bit.

## Dependencies

- Direct NBIO 4.3 consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`; each includes both `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h`.
- Display resource files `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c` include the matching offset header but not this shift/mask header in the checked include search.
- The matching offset header supplies `reg...`, `mm...`, or similar address constants for the same register names. This chunk alone cannot identify absolute offsets or base indices.
- Register field helpers depend on the exact macro spelling and token-pasting convention. A helper call naming `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL` and `MAX_PAYLOAD_SIZE` expects both `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- Many values mirror standardized PCI/PCIe capability layouts, but the generated names and availability are ASIC-specific. Similar groups appear in other NBIO generation headers, yet NBIO 4.3.0 values should be treated as the authoritative map for this ASIC generation.

## Risks And Invariants

- Numeric fidelity is the primary invariant. Any mask/shift mismatch can silently program or decode the wrong PCIe/NBIO field.
- Macro names are a stable API for generated and hand-written consumers. Renaming a field, even with the same numeric value, can break token-pasting helpers or direct macro references.
- Repeated lane, BAR, DPA, VC, and SR-IOV blocks must remain instance-aligned. Copy/paste drift across lane 0-15, BAR1-BAR6, DPA substate 0-7, or VF BAR 0-5 groups would compile but affect the wrong hardware instance.
- Field widths vary widely. Some masks are single bits, some are packed multi-bit fields, and many payload fields use full-width `0xFFFFFFFFL`; consumers must not assume all fields are narrow control bits.
- Several definitions describe status or write-one-to-clear style hardware registers by naming convention, especially AER status fields. Correct clear semantics are determined by hardware and consuming code, not by this mask header.
- The line range starts and ends mid-capability block. Chunk-local completeness checks must account for field groups split across neighboring chunks.
- This is generated-style hardware contract data. Manual edits risk divergence from the source register database, matching offset header, defaults, and other NBIO generation headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the start of `BIF_CFG_DEV0_RC0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST`, including its `CAP_ID` shift at line 10033. This chunk starts with the remaining fields and masks for that same capability-list register.
- Earlier chunks contain the beginning of the `BIF_CFG_DEV0_RC0` configuration/capability space, including standard PCI fields and the VC1 resource-control fields immediately preceding this range.
- Line 11082 switches to the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block. The relationship between this EPF0 block and preceding RC0 block is visible only as generated address-block comments; address offsets and base-index metadata are outside this chunk.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST` by adding `CAP_VER`, `NEXT_PTR`, and masks, then continue into EPF0 16 GT link capability/control/status and lane equalization definitions.
- The full header's include guard, initial register groups, later register groups, and closing `#endif` are outside this chunk.
- Actual programming paths for PCIe capabilities, AER, SR-IOV, MSI/MSI-X, ACS, PASID, link equalization, margining, DLF, and DPA are outside this header. The chunk exposes the field API but does not show which features are enabled on a given board or ASIC instance.


### chunk_90fe2f593b11_0006 lines 12483-14945

# Chunk Research: chunk_90fe2f593b11_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 12483-14945

## Scope

This chunk is part of a generated AMD NBIO 4.3.0 register shift/mask header. It contains C preprocessor macro definitions for PCIe/NBIO configuration-space bit fields, mostly as paired `__SHIFT` and `_MASK` constants. The slice contains 2,121 macro definitions: 1,068 shift macros and 1,053 mask macros.

The visible register families cover:

- The tail of `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST`, then 16 GT/s link capability/control/status, parity mismatch, and per-lane 16 GT/s equalization fields.
- EPF0 PCIe margining enhanced capability, port capability/status, and per-lane margining control/status fields for lanes 0-15.
- EPF0 VF resizable BAR enhanced capability and BAR1-BAR6 capability/control fields.
- EPF0 PCIe 32 GT/s enhanced capability, link capability/control/status, modified TS data, and per-lane 32 GT/s equalization fields.
- EPF0 AP and RTR enhanced capability data fields.
- Full start of the `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` address block, including EPF1 standard PCI config header fields, PMI, PCIe capability, MSI/MSI-X, vendor/device serial/AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, PASID, multicast, LTR, ARI, SR-IOV, VF resizable BAR, and RTR fields.
- Start of the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block through the first portion of EPF2 `DEVICE_CAP2`.

## APIs

The API surface is macro-only. Each register comment names a hardware register group, and each macro names a field within that register:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask after placement in the register value.

Consumers typically combine these with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`, together with the matching offset header `nbio_4_3_0_offset.h`. This chunk does not define register addresses; it defines only field layout.

Direct translation units including this header are visible in:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

No callable functions, structs, enums, or inline helpers are introduced in this chunk.

## Control Flow

There is no runtime control flow in this range. The file is a declarative hardware register map. Compile-time behavior is limited to exposing macro constants to C files that include the header.

The only ordering logic is the generated register layout order:

- EPF0 capability blocks continue from the prior chunk.
- EPF1 begins at line 13181 with an address-block marker and proceeds in PCI configuration-space order.
- EPF2 begins at line 14580 and follows the same standard PCI/PCIe capability layout pattern as EPF1 until the chunk boundary interrupts `DEVICE_CAP2`.

## State

The chunk does not allocate or mutate software state. It describes hardware-visible state in PCIe configuration registers:

- Link state and equalization status for 16 GT/s and 32 GT/s operation.
- Per-lane equalization preset values and margining command/status payloads.
- PCI command/status bits that control memory, I/O, bus mastering, SERR, interrupt disable, and error reporting.
- Capability advertisement bits for PCIe features such as FLR, LTR, ARI, ACS, PASID, SR-IOV, MSI/MSI-X, AER, power budgeting, DPA, and resizable BARs.
- BAR and VF BAR sizing/control fields.

Macros for control registers can correspond to writable hardware state, while status/capability macros usually correspond to read-only or write-one-to-clear fields depending on the PCIe register semantics. The header itself does not encode access permissions.

## Dependencies

This chunk depends on the generated naming contract shared by AMD ASIC register headers:

- Matching register offsets are expected in `nbio_4_3_0_offset.h`.
- Default reset values, when needed, are expected in the corresponding `*_default.h` files rather than this `*_sh_mask.h` file.
- Field access relies on AMDGPU register helper macros that know how to use `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming.

The macro names are ASIC/version-specific. Similar or identical field layouts appear in other NBIO headers, but consumers must include the header matching the active ASIC register block to avoid mixing offsets and masks from different generations.

## Risks

- The chunk starts and ends inside register groups. Automated analysis or generated documentation that treats this slice as self-contained can miss adjacent field definitions.
- Because this is generated register metadata, manual edits would be risky: a one-bit shift or mask error can silently corrupt PCIe configuration access.
- Many EPF1 and EPF2 fields share standard PCIe names. Using the wrong endpoint-function prefix (`EPF0`, `EPF1`, `EPF2`) would target a different function's configuration register.
- Control fields such as command bits, link retraining/disable controls, SR-IOV controls, VF BAR controls, ACS/PASID/ARI controls, and DPA controls can affect enumeration, isolation, interrupt delivery, or link behavior if used incorrectly.
- Some error-status fields are likely write-one-to-clear by PCIe convention, but the header does not mark that semantic. Callers must rely on the PCIe spec, hardware docs, or existing driver patterns.
- Macro-only dependencies are compile-time fragile: duplicate register field names from another included ASIC header could cause redefinition conflicts if mismatched headers are combined.

## Unresolved Cross-Chunk References

- Lines 12481-12482, immediately before this chunk, contain the `BIF_CFG_DEV0_EPF0_0_PCIE_PHY_16GT_ENH_CAP_LIST` group comment and `CAP_ID__SHIFT`. This chunk begins with `CAP_VER__SHIFT`, so the full enhanced-capability list definition is split across chunks.
- Lines after 14945 complete `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2` masks, including the remaining atomic, LTR, TPH, tag, OBFF, TLP prefix, emergency power reduction, and FRS masks. This chunk ends after `ATOMICOP_ROUTING_SUPPORTED_MASK`.
- The continuation after `DEVICE_CAP2` likely includes EPF2 `DEVICE_CNTL2`, `DEVICE_STATUS2`, link capability/control/status 2, and additional PCIe capability blocks, mirroring EPF1. Those are outside this slice.
- Offsets for all named registers are not in this chunk and must be resolved from `nbio_4_3_0_offset.h`.
- Runtime usage is indirect: the direct include sites are known, but no direct references to the sampled chunk macro names were found in `amdgpu` or `pm/swsmu` C sources during this pass. Some macros may be unused, reserved for debug paths, or consumed indirectly by generated/helper patterns outside this slice.


### chunk_9c2c68ed44fc_0007 lines 14946-17473

# Chunk Research: chunk_9c2c68ed44fc_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 14946-17473

## Scope

This chunk is a middle slice of the generated AMD NBIO 4.3.0 register shift/mask header. It starts inside the `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2` mask block and ends inside the `BIF_BACO_EXIT_TIMER1` mask block, so it is not a standalone syntactic or semantic unit.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, branches, or executable statements. The visible definitions are `#define` constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used by AMDGPU/NBIO code to pack and unpack PCIe/NBIO register fields.

The visible register coverage includes the tail of EPF2 PCIe device capability 2, the rest of the EPF2 function configuration capability blocks, a full EPF3 function configuration block, NBIO/BIF scratch and MMIO index/data registers, downstream and endpoint PCIe control blocks, strap controls, interrupt controls, doorbell controls, framebuffer access enables, transaction-pending status, and the start of BACO power-management exit timer fields.

## APIs And Data Defined

- The public macro API consists of generated bitfield constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros encode the least-significant bit position for a field, for example `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN__SHIFT 0x2`.
- Mask macros encode the field bitmask in the target register width, for example `BIF_CFG_DEV0_EPF3_0_COMMAND__BUS_MASTER_EN_MASK 0x0004L`.
- This chunk has 1,059 visible `__SHIFT` macros and 1,070 visible `_MASK` macros under 387 register-comment markers. The mismatch is expected at chunk boundaries because the range starts after some EPF2 `DEVICE_CAP2` shifts and ends before the remaining `BIF_BACO_EXIT_TIMER1` masks.
- EPF2 and EPF3 macros dominate the chunk. EPF2 contributes the continuation of PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, ARI, and RTR field definitions. EPF3 contributes a complete visible PCI config-function macro set from vendor/device/command/status fields through the same PCIe capability families.
- The non-EPF address blocks define BIF-wide or PCIe-port fields such as `PCIE_INDEX`, `PCIE_DATA`, `BIOS_SCRATCH_*`, `DRIVER_SCRATCH_*`, `FW_SCRATCH_*`, `DN_PCIE_*`, `EP_PCIE_*`, `BUS_CNTL`, `INTERRUPT_CNTL`, `BIF_DOORBELL_CNTL`, `BIF_DOORBELL_INT_CNTL`, `BACO_CNTL`, and `BIF_BACO_EXIT_*`.

Major visible field families include:

- Standard PCI configuration fields: vendor/device IDs, command/status bits, revision/class fields, BARs, ROM BAR, capability pointer, interrupt line/pin, and vendor-specific capability headers.
- PCIe capability fields: device/link capabilities and controls, link status, MSI and MSI-X configuration, AER uncorrectable/correctable status/mask/severity fields, header/TLP prefix logs, resizable BAR controls, power budgeting, DPA substates, ACS, PASID, ARI, and RTR timing data.
- Downstream and endpoint PCIe control: error reporting disable/clear bits, AER timeout controls, RX ignore/error controls, link speed strap enables through Gen5, link bandwidth notification controls, LTR message handling, PME, TX requester ID, and DVSEC privilege controls.
- BIF system controls: indexed PCIE access registers, BIOS/SBIOS/driver/firmware scratch registers, GFX MMIO register CAM mapping, bus control flags, interrupt dummy-read and ring-buffer ordering controls, CLKREQB pad controls, doorbell monitor/interrupt controls, framebuffer read/write enables, and pending VF transaction masks.
- BACO controls: enable/power-off/mode/auto-exit bits, power-good status, RCU config-done, and partial BACO exit timer fields.

## Control Flow

There is no runtime control flow in this chunk. These macros affect control flow only through code that includes this header and uses the constants in register read/modify/write paths.

Typical consuming flow is:

1. AMDGPU/NBIO source includes this generated `*_sh_mask.h` header with a matching offset header for NBIO 4.3.0.
2. Register helpers read a 16-bit or 32-bit PCIe/NBIO register value from MMIO, indirect PCIe config space, or an indexed register aperture.
3. Callers isolate a field with `<REGISTER>__<FIELD>_MASK` and shift by `<REGISTER>__<FIELD>__SHIFT`, or build an update value by shifting data and applying the mask.
4. The resulting value controls PCIe capabilities, error reporting, interrupts, link behavior, doorbells, scratch state, BACO state, or related NBIO hardware features.

Because this is a generated mask header, the branch decisions are in external C files. A wrong mask or shift can still change those decisions indirectly, for example by misreading an interrupt status bit, enabling a PCIe control bit at the wrong position, or polling the wrong BACO status field.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware reads or writes.
- Its constants are compile-time data used to interpret and update mutable hardware register state.
- State affected by consumers includes PCIe function configuration for EPF2/EPF3, MSI/MSI-X enable and masking state, AER status/mask/severity state, link training/status information, DPA and power budgeting fields, ACS/PASID/ARI routing capabilities, endpoint/downstream error policy, scratch registers shared among BIOS/driver/firmware, interrupt generation and clear bits, doorbell monitor interrupts, BIF framebuffer access enables, VF transaction pending status, and BACO entry/exit control.
- Many registers have paired status/clear/disable/enable fields in the same word, especially `EP_PCIE_INT_STATUS`, `PCIE_ERR_CNTL`, and `BIF_DOORBELL_INT_CNTL`. Consumers must preserve unrelated fields during read/modify/write operations.
- Several visible fields are full-register masks such as scratch registers and header logs (`0xFFFFFFFFL`), while many PCI config fields are 16-bit masks. The macro values encode register width assumptions that callers rely on.

## Dependencies

- This header depends on the matching NBIO 4.3.0 offset/address definitions to identify where each register lives; this file only defines field layout.
- Consumers are expected to be AMDGPU NBIO, PCIe, interrupt, RAS, doorbell, SR-IOV, BACO, and power-management code that uses AMD register helper macros or direct mask/shift operations.
- PCIe semantics come from the hardware register map and PCIe capability layout: MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power budgeting, link controls, and device capabilities have standard or AMD-specific meanings outside this chunk.
- The visible `addressBlock` comments show generated source database groupings such as `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, `nbio_nbif0_rcc_ep_dev0_BIFDEC1`, and `nbio_nbif0_bif_bx_BIFDEC1`.
- Neighbor chunks define the start of the EPF2 block before line 14946 and the rest of BACO and later BIF fields after line 17473.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A one-bit error in a mask or shift can silently misprogram PCIe/NBIO hardware while still compiling cleanly.
- Shift and mask pairs must stay aligned by field name. Automated checks must account for the chunk starting after several `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2__*__SHIFT` definitions and ending before several `BIF_BACO_EXIT_TIMER1__*_MASK` definitions.
- The generated naming convention is part of the API. Token-pasting register helpers and table initializers may depend on exact prefixes such as `BIF_CFG_DEV0_EPF3_0_`, `EP_PCIE_`, `DN_PCIE_`, and suffixes such as `__SHIFT` and `_MASK`.
- EPF2 and EPF3 contain highly repetitive PCIe capability layouts. Copy/paste or generator drift between functions can be hard to detect because many field names and masks are intentionally identical except for the endpoint-function number.
- Some fields are write-one-to-clear, write-enable, disable, status, or strap-derived controls. The header does not encode access type, reset value, side effects, or whether fields are read-only, so consumers must get those semantics from hardware documentation or existing driver patterns.
- Full-width scratch and log masks are intentional. Duplicate `0xFFFFFFFFL` masks are not evidence of aliasing bugs.
- PCIe error and interrupt controls have high operational risk: misusing `*_DIS`, `*_CLR`, `*_STATUS`, or `*_INT_EN` fields could hide errors, fail to clear interrupts, or route events to the wrong interrupt path.
- BACO fields affect power-state transitions. This chunk ends before all `BIF_BACO_EXIT_TIMER1` masks are visible, so local-only edits or validators can leave that register definition incomplete.

## Unresolved Cross-Chunk References

- Lines before 14946 contain the beginning of `BIF_CFG_DEV0_EPF2_0_DEVICE_CAP2`, including the matching shifts for the first visible masks in this chunk.
- Lines after 17473 contain the remaining `BIF_BACO_EXIT_TIMER1` masks, later BACO exit timers, memory type controls, and the rest of the generated header.
- The matching offset header for NBIO 4.3.0 is outside this chunk and is required to resolve register addresses.
- The C code that consumes these macros is outside the requested range, so actual access width, read/write order, polling loops, and register side-effect handling cannot be verified here.
- The generator or ASIC register database that produced this header is not visible in the chunk, so reset values, access permissions, and field descriptions remain external.


### chunk_9141e0256e74_0008 lines 17474-19914

# Chunk Research: chunk_9141e0256e74_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 17474-19914

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header for AMDGPU. It contains C preprocessor definitions for register bitfield shifts and masks, grouped by register-name comments and address-block comments. It does not define functions, structs, enums, inline helpers, or runtime logic.

The range starts inside the `BIF_BACO_EXIT_TIMER1` field list, after some of that register's shift definitions and first mask already appeared in the previous chunk. It then covers BACO exit timers, GFX address LUT fields, SR-IOV VF enable/status bitmaps, reset/ring-buffer/mailbox/pad/power-control fields, RCC device and strap fields, PF/VF BIF mailbox and HDP flush fields, GDC/SUM/SUC/shadow indexed access fields, PF1 MM index/data fields, and the beginning of the VF0 PCI configuration-space field map. The chunk ends inside `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`; the remaining `LINK_CNTL` masks and following VF0 PCIe config registers are outside the requested range.

## APIs And Data Defined

- The public API surface is 2,164 `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants encode the low bit position of a field. `*_MASK` constants encode the already-shifted mask value, with a trailing `L` suffix on most 32-bit values.
- There are 253 visible register-comment groups and 8 visible address-block comments:
  - pre-address-block NBIF/BIF fields before line 18194, including BACO, LUT, VF, ring-buffer, pad, GPIO, CLDO, and S5 controls.
  - `nbio_nbif0_rcc_dev0_BIFDEC1` for RCC control, bus, aperture, host/peer, link, and requester-id fields.
  - `nbio_nbif0_rcc_strap_BIFDEC1` for RCC global strap, port strap, EPF0 strap, and EPF1 strap fields.
  - `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1` for PF BME/atomic error, doorbell selfring GPA aperture, HDP coherency/flush, transaction-pending, LUT bypass, mailbox, interrupt, and VMHV mailbox fields.
  - `nbio_nbif0_gdc_GDCDEC` for SHUB/GDC clock-gating, power-gating, arbitration, wakeup, and doorbell-status fields.
  - `nbio_nbif0_bif_swus_SUMDEC` and `nbio_nbif0_rcc_shadow_reg_shadowdec` for indexed data access and shadowed PCI bridge window fields.
  - `nbio_nbif0_bif_bx_pf_SYSPFVFDEC:1` for PF1 MM index/data fields.
  - `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` for VF0 PCI config-space fields.
- Repeated bitmap APIs include `VF_REGWR_EN`, `VF_DOORBELL_EN`, `VF_FB_EN`, and corresponding `*_STATUS` registers. These expose one bit per VF0 through VF30; `VF_DOORBELL_EN` also exposes `VF_DOORBELL_RD_LOG_DIS` at bit 31.
- The NBIF GFX address LUT APIs include `NBIF_GFX_ADDR_LUT_CNTL` fields for enable, MSI address mode, and broadcast mode, plus `NBIF_GFX_ADDR_LUT_0` through `_15` `ADDR` fields.
- RCC APIs expose control/state fields for SR-IOV invalid-access interrupts, BACO request disables, DB aperture reset enable, VDM support, PCIe margining capability parameters, GPUIOV region selection, host VM enable, console IOV mode/stride, peer register ranges, bus-control policy, VGA/config apertures, XDMA bounds, feature-control quirks, bus/device-function lists, link control, and LTR/MH arbitration.
- Strap APIs encode hardware configuration straps for BIF-wide behavior, port capabilities, EPF0, and EPF1. Visible fields cover PCIe generation support, PX/ROM/VGA/GPUIOV capabilities, BAR sizing, SR-IOV page/VF counts and VF mapping, AER/ACS/ATS/PASID/MSI/MSI-X/FLR/power-management features, class/vendor/device IDs, RTR timing, link width/speed, equalization presets, LTR/OBFF/atomic/TPH/DOE support, and power-budget data.
- PF/VF BIF APIs expose BME-low status/clear bits, unsupported atomic error logging and clearing, doorbell selfring GPA aperture base/control fields, HDP flush/invalidate selectors, GPU HDP flush request/done bitmaps for CP0-CP9, SDMA0-SDMA1, and reserved engines 0-19, transaction-pending bits, PF mailbox message buffers, mailbox control/interrupt bits, and VMHV mailbox handshaking.
- VF0 PCI config APIs mirror standard PCI/PCIe config fields: vendor/device ID, command/status, revision/class/cache/latency/header/BIST, BAR1-BAR6, CIS pointer, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, grant/latency, PCIe capability header, device capability/control/status, link capability, and the first part of link control.

## Control Flow

There is no executable control flow in this chunk. Its control-flow impact is indirect through consumers that include `nbio_4_3_0_sh_mask.h` with the matching offset header and use register helper macros.

Typical consuming flow:

1. A C source includes `nbio/nbio_4_3_0_offset.h` and this shift/mask header.
2. Code reads or writes an NBIO register through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, or `REG_SET_FIELD`.
3. The offset macro identifies the register address, while these `__SHIFT` and `*_MASK` macros isolate, test, update, or compose individual hardware fields.
4. Hardware state changes then drive later driver decisions, for example BACO/power-management sequencing, SR-IOV VF access policy, PCIe feature enablement, mailbox handshakes, HDP flush completion polling, and config-space capability exposure.

Because these are preprocessor constants, a wrong mask or shift does not create a local branch bug; it causes downstream reads/writes to inspect or modify the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- The constants describe mutable hardware state in NBIO/RCC/BIF/GDC/register-shadow blocks.
- SR-IOV state represented here includes per-VF register-write, doorbell, and framebuffer enable/status bitmaps, console IOV mode, VF offsets/strides, SR-IOV total VF and page-size straps, VF BAR aperture sizes, VF reset/FLR/D3 timing, and VF0 PCI config fields.
- PCIe and platform state represented here includes BACO exit timers, PCIe generation and lane/equalization strap settings, link power-management capabilities, margining support, payload/read-request sizing, ACS/AER/ATS/PASID/atomic capabilities, and device/link control/status bits.
- Memory and coherency state represented here includes GFX address LUT entries, LUT bypass, HDP flush/invalidate control, GPU HDP flush request/done state, BAR/base-address fields, peer framebuffer offsets, XDMA aperture bounds, and shadow bridge memory/IO windows.
- Mailbox and interrupt state represented here includes PF message-buffer transmit/receive DWORDs, mailbox control/interrupt bits, VMHV mailbox valid/ack bits, MP1 interrupt control, and invalid-register-access interrupt enable.
- Power, reset, and clock state represented here includes BACO controls, S5 memory controls, CLDO controls, GPIO/pad controls, NGDC clock gating, NGDC power gating, early wakeup, and reset-related straps.

## Dependencies

- The matching offset API is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk only defines fields, not register addresses.
- Direct in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, which includes this header and uses fields such as `BIF_BX_PF_GPU_HDP_FLUSH_DONE__CP*_MASK`/`SDMA*_MASK` for HDP flush handling and RCC strap masks for revision/capability reads.
- SMU 13 power-management files such as `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the NBIO 4.3.0 offset and sh/mask headers for NBIO strap/power-management queries.
- Display resource files for DCN 3.2 generation include the NBIO 4.3.0 offset header; field-level uses may be indirect through shared AMDGPU register macros and tables.
- Register access depends on AMDGPU SOC15 helpers and field helpers outside this header, especially `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- Hardware meaning depends on the generated NBIO 4.3.0 register database. This header is the generated contract; it does not document reset values, access type, side effects, or legal value ranges.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. Any changed shift or mask can silently corrupt hardware access while still compiling.
- Macro names are part of the API. Consumers rely on token-pasted and direct names matching the offset header and SOC15 register helpers.
- Shift and mask pairs must stay consistent. For a field at shift `n` with width `w`, the mask should cover exactly those shifted bits; manual edits risk mismatched pairs.
- The range starts mid-register. `BIF_BACO_EXIT_TIMER1` is incomplete locally, so chunk-local completeness checks must account for previous lines.
- The range ends mid-register. `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL` has only shift definitions through `HW_AUTONOMOUS_WIDTH_DISABLE` in this chunk; its later shifts/masks are in the next chunk.
- Repeated VF and HDP engine bitmaps are intentionally regular. Off-by-one errors in VF number, CP number, SDMA number, or reserved-engine number would compile but change isolation or coherency behavior.
- Several strap groups have sparse numbering or comment-only placeholders, for example some `RCC_DEV0_EPF1_STRAP*` comments appear without fields. A generator or validator must not assume every numbered strap has visible fields in this slice.
- Strap fields describe hardware capabilities and policy defaults. Treating them as ordinary writable runtime controls can be risky unless the corresponding register access semantics are known externally.
- PCI config-space fields use 8-bit, 16-bit, and 32-bit mask widths. Consumers must preserve the register width and write-one-to-clear or side-effect semantics defined outside this header.
- Some fields are clear bits, status bits, or request/done handshake bits. Reusing a mask without understanding its access semantics can clear latched errors or deadlock polling code.

## Unresolved Cross-Chunk References

- Lines before 17474 contain the beginning of `BIF_BACO_EXIT_TIMER1`, including its register comment and earlier shift/mask definitions.
- Lines after 19914 contain the rest of `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`, including masks, plus subsequent VF0 PCIe config registers such as link status and later extended capabilities.
- Register offsets for every field in this report are outside this file slice and must be resolved through `nbio_4_3_0_offset.h`.
- Runtime access semantics, reset values, legal values, and side effects are not present in this header; they require the hardware register specification or generated metadata source.
- The actual driver flows that use these constants are outside this chunk, primarily NBIO initialization, BACO/power management, SR-IOV/GPUIOV setup, mailbox handling, HDP flush handling, and PCIe config/capability code.
- The header-level include guard and full file structure are outside this middle slice; this chunk is not a standalone compilable header.


### chunk_50376df135d8_0009 lines 19915-22338

# Chunk Research: chunk_50376df135d8_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 19915-22338

## Scope and Role

This chunk is part of a generated AMD GPU NBIO 4.3.0 register shift/mask header. It exposes preprocessor constants for bitfield extraction and construction against PCI/PCIe configuration-space style registers under `BIF_CFG_DEV0_EPF0_VF*_0_*`. The visible API is entirely macro definitions: each register field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL` register definitions and ends in the middle of `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS`. Within the range there are 2,143 `#define` entries, mostly arranged by `//REGISTER_NAME` comment headers.

## API Surface

The chunk provides bitfield constants for four virtual function blocks:

- `VF0`: partial tail of PCIe link control/status and extended capabilities, covering `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, MSI/MSI-X fields, vendor-specific capability fields, AER status/mask/severity/capability/log fields, ARI capability/control fields, and routing data fields.
- `VF1`: a complete block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, including standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/cache/latency/header/BIST, BARs, ROM, capability pointer, interrupt line/pin, min/max latency), PCIe capability fields, MSI/MSI-X fields, vendor-specific enhanced capability fields, AER fields, ARI fields, and router data fields.
- `VF2`: a complete block with the same visible register families and field layout as `VF1`, under the `BIF_CFG_DEV0_EPF0_VF2_0_*` prefix.
- `VF3`: a partial block beginning at `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, including the standard config header, PCIe capability, MSI/MSI-X, vendor-specific capability fields, and the beginning of AER uncorrectable error status definitions.

Important register families visible in this chunk:

- PCI command/status and identification: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`.
- BAR and expansion-ROM decoding fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, and adapter ID fields.
- PCIe capability and link management: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their version 2 counterparts.
- MSI and MSI-X programming: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability support: vendor-specific capability headers/data, advanced error reporting enhanced capability headers, AER uncorrectable/correctable status, masks, severity, AER capability/control, header logs, TLP prefix logs, ARI capability/control, and router capability/data.

These macros do not define register offsets. They are the companion shift/mask layer expected to be used with address/offset macros from adjacent generated NBIO headers.

## Control Flow

There is no executable control flow in this chunk. The only sequencing is declarative:

1. Register comment header.
2. One or more `__SHIFT` constants.
3. Matching `MASK` constants for the same fields.
4. Repeat for the next register and VF instance.

Consumers are expected to apply these constants in register read/modify/write code, usually by masking raw register values and shifting them into field positions. Any actual hardware access, branching, or synchronization occurs in C files that include this header, not in this chunk.

## State and Data Model

The state modeled here is hardware register state, not software-owned storage. The constants describe stable bit positions and masks for NBIO PCIe configuration and capability registers associated with device 0, endpoint function 0, virtual functions 0 through 3.

The repeated VF blocks imply a generated register schema where each VF has the same logical config-space layout but different macro prefixes. Software must select the correct prefix for the targeted VF; the preprocessor cannot enforce that a `VF1` mask is used only with a `VF1` register offset.

Most values are hexadecimal integer constants with an `L` suffix on masks. Fields include:

- single-bit enable/status flags, such as memory access enable, bus mastering, MSI enable, MSI-X function mask, ECRC enable, and link training state.
- packed multi-bit fields, such as link speed/width, capability IDs, next pointers, class codes, BAR address bits, MSI vector counts, table/PBA offsets, and AER first-error pointer.
- full-width pass-through fields, such as header logs, TLP prefix logs, MSI masks/pending bits, and vendor-specific scratch fields.

## Dependencies and Integration Points

The file is guarded by `_nbio_4_3_0_SH_MASK_HEADER`, so these macros are intended for broad inclusion without multiple-definition risk. In the visible repository, `nbio_4_3_0_sh_mask.h` is included by at least:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

The chunk depends conceptually on the matching NBIO address/header files for register offsets and on AMDGPU register access helpers for reads/writes. The macro names are also mirrored across other NBIO versions, which suggests this generated layout is part of a larger ASIC-register compatibility strategy.

## Risks and Edge Cases

- Boundary truncation: the chunk begins mid-`VF0_0_LINK_CNTL` and ends mid-`VF3_0_PCIE_UNCORR_ERR_STATUS`; a merged per-file report must reconcile these partial register definitions with adjacent chunks.
- Generated duplication risk: `VF1`, `VF2`, and `VF3` blocks repeat many fields with only the VF number changed. Manual edits would be error-prone, and any generator bug would propagate across multiple VF definitions.
- Prefix mismatch risk: shift/mask constants are not type-safe. Accidentally combining a `VF2` mask with a `VF1` offset would compile and could target the wrong hardware state.
- Width and suffix assumptions: masks use `L` constants. Code that stores them in narrower or signed types could truncate or sign-extend unexpectedly, especially for high-bit masks such as `0x80000000L` and full-width masks.
- Hardware semantics are external: write-one-to-clear, read-only, sticky status, and side-effect behavior cannot be inferred from this header alone. Consumers must rely on register specs and access helpers.
- Capability-chain fields such as `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and extended capability `NEXT_PTR` are only bit descriptions; the chunk does not validate whether the capability list layout is enabled, present, or safe to walk for a given ASIC/runtime mode.

## Unresolved Cross-Chunk References

- Lines before 19915 contain the start of the `VF0` config-space block and the earlier fields of `BIF_CFG_DEV0_EPF0_VF0_0_LINK_CNTL`; this chunk only sees the tail of that register and following VF0 capability definitions.
- Lines after 22338 contain the rest of `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS`, including later shifts and masks, followed by the remaining `VF3` AER/ARI/router definitions.
- Register offset definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are outside this `_sh_mask` header and must be correlated with the matching generated offset header.
- Higher-level AMDGPU code that decides when to read or write these VF PCIe configuration fields is outside this chunk; this report can identify the available bitfield API but not the runtime policy.


### chunk_59ae4c404a8b_0010 lines 22339-24758

# Chunk Research: chunk_59ae4c404a8b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 22339-24758

## Scope

This chunk is a generated AMD NBIO 4.3.0 register field-mask header slice for NBIF/BIF PCI configuration-space virtual-function registers. It exports preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. There are no C functions, structs, enums, branches, loops, storage objects, locks, or direct register accesses in this range.

The range starts inside the VF3 AER uncorrectable-error status register, at `BIF_CFG_DEV0_EPF0_VF3_0_PCIE_UNCORR_ERR_STATUS__CPL_TIMEOUT_STATUS__SHIFT`. It then completes the rest of the visible VF3 AER/log/ARI/RTR tail, covers full generated blocks for VF4, VF5, and VF6, and starts VF7 through the first four `STATUS` shift macros. The chunk contains 2,142 `#define` entries, split evenly into 1,071 shift macros and 1,071 mask macros.

## Exported APIs and Macro Families

- `BIF_CFG_DEV0_EPF0_VF3_*` macros in this chunk cover the tail of VF3: the later uncorrectable AER status shifts and masks, uncorrectable error mask/severity fields, correctable status/mask fields, AER capability/control, four PCIe header log dwords, four TLP prefix log dwords, ARI enhanced capability header/capability/control, RTR enhanced capability header, and RTR timing data registers.
- `BIF_CFG_DEV0_EPF0_VF4_*`, `BIF_CFG_DEV0_EPF0_VF5_*`, and `BIF_CFG_DEV0_EPF0_VF6_*` each define a complete repeated virtual-function BIF config block under their address-block comments. Each block covers identity, command/status, class code bytes, header/BIST, BARs, subsystem adapter ID, ROM BAR, capability pointer, interrupt/min/max latency fields, PCIe capability structures, MSI/MSI-X, vendor-specific enhanced capability, AER, header/TLP-prefix logs, ARI, and RTR timing data.
- `BIF_CFG_DEV0_EPF0_VF7_*` begins at the `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` address-block marker. This chunk includes VF7 `VENDOR_ID`, `DEVICE_ID`, the full `COMMAND` field set, and only the opening `STATUS` shifts through `PCI_66_CAP`.
- Standard PCI config macros include `COMMAND` bits for I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, snoop, parity response, SERR, fast back-to-back, and interrupt disable; `STATUS` bits for readiness, interrupt status, capability-list presence, DEVSEL timing, abort/system-error/parity conditions; class/revision/header/BIST fields; BAR and ROM base-address masks; subsystem adapter ID fields; and interrupt line/pin/min/max latency bytes.
- PCIe capability macros include capability-list headers, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2. These expose payload/read-request sizing, phantom functions, extended tags, error-reporting enables, FLR capability/initiation, ASPM, link speed and width, retraining, data-link activity, bandwidth notification, completion-timeout controls, atomic operation controls, LTR/OBFF, 10-bit tags, TLP prefix support/blocking, supported link speeds, SKP ordered-set controls, crosslink bits, and deemphasis/compliance controls.
- Interrupt capability macros cover MSI and MSI-X structures: capability headers, MSI enable and multiple-message fields, 64-bit capability, per-vector masking, MSI message address/data/mask/pending registers, MSI-X table size/function mask/enable, MSI-X table BIR/offset, and PBA BIR/offset.
- Error-reporting and diagnostic macros cover vendor-specific enhanced capability headers and scratch registers, AER uncorrectable status/mask/severity fields, correctable status/mask fields, AER capability/control bits for ECRC and multi-header logging, header log dwords, TLP prefix log dwords, and RTR timing data.
- ARI macros cover enhanced capability list fields, MFVC/ACS function-group capability bits, next-function number, MFVC/ACS enable bits, and ARI function-group selection. No ATS macro family is visible in this NBIO 4.3.0 slice.

## Control Flow and Programming Model

This chunk has no executable control flow. The effective programming model is a generated hardware-layout API consumed by driver code elsewhere:

- Callers combine a companion register offset/base-index macro with these field constants to read, update, or decode PCI config-space shadow registers for the selected VF instance.
- Field writes are normally built by shifting a value by `*_SHIFT`, masking with `*_MASK`, and merging it into a read-modify-write value while preserving unrelated bits.
- Field reads mask the register value with `*_MASK` and shift it back by `*_SHIFT`.
- PCI enumeration/resource flows are represented by vendor/device IDs, class code, BAR/ROM base-address fields, command/status bits, capability pointers, and interrupt line/pin fields.
- PCIe setup flows are represented by device/link capability and control fields such as payload size, read-request size, relaxed ordering/no-snoop, FLR, link retraining, ASPM, link speed/width, completion timeout, atomic operations, LTR/OBFF, 10-bit tags, and TLP prefix controls.
- Interrupt setup flows are represented by MSI/MSI-X capability fields, vector count and enable bits, message address/data registers, mask/pending bits, and MSI-X table/PBA descriptors.
- Error handling flows are represented by AER status/mask/severity registers, ECRC enable/check controls, first-error pointer, correctable/uncorrectable error fields, and diagnostic header/TLP-prefix logs.

## State Represented

- Identity and enumeration state: vendor ID, device ID, revision, programming interface, subclass, base class, header type, BIST capability/start/completion, capability pointers, and enhanced capability headers.
- Resource mapping state: BAR1-BAR6 base addresses, ROM base address, CardBus CIS pointer, subsystem adapter vendor/device ID, and PCI interrupt line/pin/grant/latency bytes.
- Command/status state: I/O and memory access enables, bus mastering, parity/SERR behavior, interrupt disable/status, capability-list presence, readiness, target/master aborts, system-error signaling, parity detection, transaction pending, and DRS signaling.
- PCIe device/link state: payload and read-request sizing, phantom functions, extended tags, relaxed ordering, no-snoop, auxiliary power, FLR, ASPM, clock power management, common-clock config, retraining, link speed/width, data-link active status, bandwidth management, autonomous bandwidth status/interrupts, and link-speed vector fields.
- PCIe extended state: completion timeout support/value/disable, ARI forwarding, atomic operation support/control, ID-based ordering, LTR, OBFF, 10-bit tag requester/completer support, emergency power reduction, FRS support, TLP prefix support/blocking, SKP ordered-set support, link equalization, crosslink, and deemphasis/compliance settings.
- Interrupt state: MSI/MSI-X capability IDs, chaining pointers, vector counts, enable bits, 64-bit MSI address support, per-vector masking, message address/data, masks, pending bits, MSI-X table and PBA location, function mask, and enable state.
- Error/log state: AER uncorrectable and correctable status bits, error mask bits, severity selection, ECRC generation/check capability and enable bits, multi-header receive/logging flags, first-error pointer, full-width header and TLP-prefix log dwords, and vendor-specific scratch registers.
- ARI/RTR state: ARI next-function and function-group fields plus reset, data-link-up, FLR, and D3hot-to-D0 timing values with RTR validity bits.

## Dependencies and Consumers

This chunk depends only on the C preprocessor and AMD's generated register-header naming convention. It is not directly useful without companion NBIO 4.3.0 register offset/base-index definitions that bind each `BIF_CFG_DEV0_EPF0_VF*_0_*` register name to an address or index.

Expected consumers are AMDGPU NBIO/BIF, PCIe configuration, and SR-IOV-related code paths that compose bitfields, decode config-space state, mask or unmask PCIe errors, configure MSI/MSI-X, or inspect per-VF AER/link/resource state. The generated macro namespace is the API boundary; the header itself does not encode access widths, reset values, valid enumerations, write-one-to-clear behavior, ownership rules, or sequencing constraints.

The repeated VF4/VF5/VF6 layouts imply generated virtual-function instances for device 0 endpoint function 0. Consumers must select the matching VF namespace and matching register address together; the C preprocessor provides no type checking to prevent mixing a VF5 field mask with a VF6 register address.

## Risks and Invariants

- The chunk begins mid-register. VF3 `PCIE_UNCORR_ERR_STATUS` shifts for DLP, surprise-down, poisoned/nonfatal status, and flow-control errors are immediately before line 22339 and are not part of this report's range.
- The chunk ends mid-register. VF7 `STATUS` continues after line 24758 with additional shifts and masks; this chunk does not contain a complete VF7 `STATUS` register or any later VF7 capability blocks.
- Every complete field in this generated header should have a matching `__SHIFT` and `_MASK` macro. Broken pairing would cause downstream read/modify/write helpers or field decoders to compile-fail or silently use stale definitions.
- Some names intentionally contain repeated `MASK`, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`, because the register or hardware field name already includes `MASK` and the generator appends the macro-kind suffix.
- Many fields are write-sensitive hardware controls: BARs, bus mastering, memory access, interrupt disable, MSI/MSI-X enable and masks, FLR initiation, link retraining, completion-timeout controls, AER masks/severity, ARI controls, atomic operation controls, and TLP prefix blocking.
- Error status and log fields may have hardware-specific clear, latch, or write-one-to-clear behavior not visible in this mask header. Treating all status bits as ordinary persistent software state would be unsafe.
- Multi-bit fields expose bit positions and widths but not legal encodings or units. Payload size, read-request size, ASPM, link speed/width, completion timeout, OBFF, function group, capability pointers, BAR attributes, and RTR timing values require PCIe/AMD hardware context.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` should be used with unsigned-aware expressions in consumers to avoid promotion or sign-extension surprises.
- The VF blocks are highly repetitive. Copy/paste or generator drift across VF4/VF5/VF6 would compile cleanly if a caller uses the wrong instance-specific macro family.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of VF3's generated block and the first four `PCIE_UNCORR_ERR_STATUS` shift definitions needed to describe VF3 completely.
- The following chunk continues VF7 `STATUS` and likely the rest of VF7's standard PCI, PCIe, MSI/MSI-X, vendor-specific, AER, ARI, and RTR macro families.
- Companion NBIO 4.3.0 offset/base-index headers are required to attach these field masks and shifts to concrete register addresses.
- Driver source outside this generated header is needed to resolve legal values, register access permissions, SR-IOV virtualization ownership, write-clear semantics, polling/timeout expectations, and sequencing for FLR, link retraining, AER handling, MSI/MSI-X programming, ARI, and RTR timing.


### chunk_15da81e59173_0011 lines 24759-27185

# Chunk Research: chunk_15da81e59173_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 24759-27185

## Scope

This chunk is a generated-style AMD NBIO register shift/mask header segment. It contains only C preprocessor constants, no functions, types, storage, or executable statements. The visible API is the set of `#define` names that describe bit positions (`__SHIFT`) and bit masks (`_MASK`) for PCI configuration and PCIe capability registers under `BIF_CFG_DEV0_EPF0_VF*_0`.

The chunk covers:

- Tail of `BIF_CFG_DEV0_EPF0_VF7_0_STATUS`, then most of the remaining VF7 PCI/PCIe capability mask definitions.
- Complete VF8 and VF9 macro blocks from `VENDOR_ID` through router data registers.
- Beginning of VF10 macro blocks from `VENDOR_ID` through the shift half of `DEVICE_CAP2`.

## API Surface

The API is macro-only. Consumers are expected to combine these constants with register reads/writes from companion AMDGPU register access code and address headers.

Primary naming pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

Visible VF instances:

- `VF7`: begins mid-`STATUS` at line 24759 and continues through `RTR_DATA2` at lines 25439-25446.
- `VF8`: full repeated block from `VENDOR_ID` at line 25447 through `RTR_DATA2` at lines 26161-26168.
- `VF9`: full repeated block from `VENDOR_ID` at line 26169 through `RTR_DATA2` at lines 26883-26890.
- `VF10`: starts at `VENDOR_ID` at line 26891 and reaches only `DEVICE_CAP2` shift definitions by line 27185.

Major register groups exposed:

- Standard PCI header/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1..6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, `MIN_GRANT`, and `MAX_LATENCY`.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X fields for VF7-VF9: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data, mask/pending variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capability and AER fields for VF7-VF9: vendor-specific capability headers/data, advanced error reporting capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, TLP prefix logs, ARI capability/control/list, router enhanced capability list, and router data registers.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is the declaration order of macro blocks, which mirrors PCI configuration-space layout and repeats the same layout per virtual function.

Within each register block, definitions generally follow this order:

1. All field `__SHIFT` constants for that register.
2. All corresponding `_MASK` constants for the same fields.
3. A `//BIF_CFG...` comment introducing the next register block.

This ordering matters for human/generated diff readability but has no preprocessor dependency: each macro is independent and can be referenced after the header is included.

## State And Data Model

The represented state is hardware register state, not software-owned memory.

- `COMMAND` and `DEVICE_CNTL*` fields represent writable/controllable PCIe state such as memory access, bus mastering, error reporting enables, relaxed ordering, payload size, read request size, FLR initiation, completion timeout controls, ARI forwarding, atomic operation controls, LTR, OBFF, and TLP prefix behavior.
- `STATUS`, `DEVICE_STATUS*`, `LINK_STATUS*`, and AER status fields represent observed or latched device/link/error state such as parity/system errors, pending transactions, link training, negotiated link width/speed, correctable and uncorrectable error bits, and emergency power reduction indicators.
- `DEVICE_CAP*`, `LINK_CAP*`, MSI/MSI-X capability, ARI, router, and vendor-specific blocks represent advertised capabilities and table/vector geometry.
- `BASE_ADDR_*`, `ROM_BASE_ADDR`, MSI addresses/data, MSI-X table/PBA offsets, header logs, and TLP prefix logs expose address, offset, payload, or log fields as full-width or bitfield masks.

The masks are literal constants with `L` suffixes. Some are 8/16-bit logical PCI fields, but many are 32-bit masks such as `0xFFFFFFFFL`, `0xFFFFF800L`, or AER masks. Consumers must use a type wide enough for the mask value on their target compiler and avoid signed-extension assumptions.

## Dependencies

Direct dependencies in this chunk are limited to the C preprocessor. There are no included headers, functions, structs, or enum dependencies inside the range.

External dependencies are implied:

- Register address/offset definitions for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are expected in companion AMD ASIC register headers, typically the corresponding offset header for NBIO 4.3.0.
- Callers need AMDGPU/DRM MMIO or PCI config access helpers to read/modify/write the actual registers.
- Consumers must pair each `_MASK` with the matching `__SHIFT` for field extraction or insertion.
- The macro names are part of a generated hardware-interface contract; renaming or deduplicating the repeated VF blocks would break existing include users.

## Risks

- Boundary truncation: this chunk starts after the first four `VF7_0_STATUS` shift definitions and ends before any `VF10_0_DEVICE_CAP2` mask definitions. A merged per-file analysis must not treat either boundary register as complete from this chunk alone.
- Repetition risk: VF7, VF8, and VF9 mostly repeat the same register layout. Copy-generation errors would be hard to spot manually because the values are nearly identical across virtual functions.
- Mask/shift pairing risk: consumers using a mask from one VF/register with a shift from another may compile cleanly but access the wrong field.
- Width/sign risk: constants with high bits set, especially AER masks and `0xFFFFFFFFL`, should be handled with unsigned-compatible types in consumers.
- Hardware semantic risk: writable control bits such as `INITIATE_FLR`, `LINK_DIS`, `RETRAIN_LINK`, interrupt enables, MSI/MSI-X controls, and AER masks can alter PCIe behavior if used in read-modify-write paths without preserving reserved bits.
- Generated-header maintenance risk: manual edits in this file can diverge from the ASIC register source of truth and from companion offset headers.

## Unresolved Cross-Chunk References

- Lines before 24759 contain the start of the VF7 config block, including `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, and the first `STATUS` shifts: `IMMEDIATE_READINESS`, `INT_STATUS`, `CAP_LIST`, and `PCI_66_CAP`.
- Lines after 27185 contain the `VF10_0_DEVICE_CAP2` masks that correspond to the visible shift definitions at lines 27166-27185, followed by `VF10_0_DEVICE_CNTL2` and likely the rest of the VF10 MSI/MSI-X/AER/ARI/router blocks.
- The VF7, VF8, VF9, and VF10 register addresses are not in this chunk; they must be resolved from the adjacent register offset header or earlier/later parts of the same generated register set.
- Higher-level usage patterns are not visible here. Any determination of which fields are read-only, write-one-to-clear, or reserved must come from hardware documentation or driver call sites using these macros.


### chunk_9c5b7f288ddf_0012 lines 27186-29605

# Chunk Research: chunk_9c5b7f288ddf_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 27186-29605

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header slice. It contains only preprocessor `#define` constants and register/address-block comments; there are no C functions, structs, enums, executable statements, or conditional compilation directives in the requested range.

The slice covers PCIe configuration-space field definitions for SR-IOV-style virtual functions under `BIF_CFG_DEV0_EPF0_VF*_0`. It starts in the middle of VF10 `DEVICE_CAP2`, after that register's `__SHIFT` definitions, then covers the rest of VF10 PCIe capability/error/logging tail. It then covers the full visible VF11 and VF12 config-space blocks, and most of VF13 up through the shift definitions for `PCIE_UNCORR_ERR_MASK`. The chunk ends before VF13 `PCIE_UNCORR_ERR_MASK` mask constants and before the later VF13 AER continuation.

## APIs And Exports

The exported API surface is 2,140 global C preprocessor macros. They follow the generated AMD register-field convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are not type-safe and have no linkage. Consumers combine them with corresponding config/MMIO offset macros from `nbio_4_3_0_offset.h` and register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32*`, and `WREG32*`.

Within this chunk the macros define bit positions and masks for PCI configuration registers for `BIF_CFG_DEV0_EPF0_VF10_0`, `VF11_0`, `VF12_0`, and `VF13_0`. A search of AMDGPU C sources in this repository found no direct users of the specific `BIF_CFG_DEV0_EPF0_VF1[0-3]_0_*` macro names, but the header is included by NBIO 4.3.0 code and SMU 13 code paths. The definitions therefore appear to be part of the generated ASIC register contract and may be available for diagnostics, firmware-facing code, future enablement, or code that is compiled outside the searched subset.

## Register Coverage

The visible VF10 tail contains:

- The mask half of `BIF_CFG_DEV0_EPF0_VF10_0_DEVICE_CAP2`, including completion timeout support, ARI, AtomicOp, CAS128, LTR, TPH, 10-bit tags, OBFF, extended format/TLP prefix support, emergency power reduction, and FRS support.
- `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`, describing PCIe capability 2 controls and status such as target link speed, compliance entry, de-emphasis, equalization status, crosslink resolution, downstream presence, and DRS message reception.
- MSI/MSI-X capability fields, message address/data/mask/pending registers, table and PBA descriptors.
- Vendor-specific enhanced capability header and scratch registers.
- Advanced Error Reporting capability list, uncorrectable/correctable error status, mask, severity, AER capability/control, header logs, TLP prefix logs, ARI enhanced capability/control, routing ID interpretation capability, and RTR data registers.

The VF11 and VF12 sections each start at their address-block comments and include a full PCI configuration function layout:

- Standard PCI header fields: vendor/device ID, command, status, revision/class code, cache line, latency, header type, BIST, BARs 1-6, CardBus CIS pointer, subsystem/adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list pointer, capability flags, device capability/control/status, link capability/control/status, and the PCIe capability 2 registers.
- MSI/MSI-X fields: capability list IDs and next pointers, MSI enable/multiple-message/64-bit/per-vector/extended-data controls, low/high message addresses, data, masks, pending bits, MSIX table size, function mask, enable bit, table BAR indicator, table offset, PBA BAR indicator, and PBA offset.
- Vendor-specific enhanced capability, AER enhanced capability, AER uncorrectable/correctable error controls and logs, ARI capability/control, and RTR data fields.

The VF13 section repeats the same standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, and AER setup through `PCIE_UNCORR_ERR_STATUS`. It then begins `PCIE_UNCORR_ERR_MASK` with shift constants for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked fields.

## Control Flow

There is no local control flow in this chunk. Runtime behavior is implied by downstream code that uses the constants to pack or extract PCIe configuration fields:

1. Driver or firmware-facing code selects the matching NBIO 4.3.0 config-space register offset from the offset header.
2. The code uses the field `__SHIFT` and `_MASK` macro pair to encode a write value, decode a read value, or build a bitmask for read-modify-write.
3. Hardware state changes are observed through PCIe/NBIO configuration registers, interrupt status, AER status, or MSI/MSI-X state. Any polling, acknowledgement, or write-one-to-clear behavior is implemented by the caller and is not described in this header slice.

The main implied flows are PCI command/status programming, BAR and ROM-base sizing or aperture setup, PCIe link capability/control/status inspection, MSI/MSI-X setup, AER error masking and severity selection, AER log capture, ARI capability management, and RTR/routing-related capability reads.

## State

This chunk stores no software state. It describes hardware-backed configuration and status state for NBIO virtual-function PCIe config blocks.

Important hardware state represented here includes:

- Device identity and PCI header state: vendor ID, device ID, revision/class codes, command enables, status flags, BAR register contents, ROM base, subsystem/adapter ID, capability pointer, and interrupt routing fields.
- PCIe capability state: max payload/read request sizes, relaxed ordering, no-snoop, AUX power PM, phantom functions, extended tags, role-based error reporting, link speed/width/aspm/L0s/L1/link-disable/retrain/common-clock/extended-sync controls, slot clock, data link active, bandwidth management/autonomous bandwidth status, and PCIe capability 2 fields such as AtomicOp, ARI, LTR, OBFF, 10-bit tags, TLP prefixes, and FRS.
- Interrupt state: MSI/MSI-X enable bits, multiple-message controls, 64-bit address support, per-vector masking, message addresses/data, masks, pending bits, MSIX table metadata, and MSIX PBA metadata.
- AER state: uncorrectable status/mask/severity bits, correctable status/mask bits, first error pointer, ECRC generation/check controls, multi-header recording controls, completion timeout log capability, header log dwords, and TLP prefix log dwords.
- Capability-chain state: capability IDs, versions, and next pointers for PCIe, MSI/MSI-X, vendor-specific enhanced capabilities, AER, ARI, and RTR blocks.

## Dependencies

Direct dependencies are the paired NBIO 4.3.0 offset header and the AMDGPU register access/bitfield helper macros that consume these shift/mask constants. This file names field positions but does not define register offsets, access widths, reset values, legal enumerations, side effects, or sequencing constraints.

The definitions are tied to the NBIO 4.3.0 hardware register layout. The same logical PCIe config fields appear repeatedly for each virtual function and in other NBIO-generation headers, so consumers must include the ASIC-matched header and avoid mixing fields from a different NBIO version.

The chunk also depends on adjacent portions of the same generated file for complete logical register blocks: VF10 `DEVICE_CAP2` starts before this line range, and VF13 `PCIE_UNCORR_ERR_MASK` continues after this line range.

## Risks

- **Generated-header integrity:** A wrong mask or shift can silently target the wrong PCIe config bit, potentially breaking VF enumeration, interrupt delivery, AER policy, link control, or capability reporting.
- **Partial boundary risk:** The chunk begins with only the VF10 `DEVICE_CAP2` masks; its shift constants are in the previous chunk. It ends with only VF13 `PCIE_UNCORR_ERR_MASK` shift constants; the masks are in the next chunk.
- **Repeated VF layout drift:** VF11, VF12, and VF13 repeat nearly identical config layouts. Manual edits or partial regeneration could leave one VF inconsistent while names still compile.
- **Access semantic opacity:** The macros do not identify read-only, read/write, sticky, write-one-to-clear, reserved, or hardware-owned fields. A caller needs the PCIe spec, AMD register spec, or established driver flow before writing status/error registers.
- **High-bit and full-width literals:** Many masks use `0x80000000L` or `0xFFFFFFFFL`. Consumers should keep values in unsigned 32-bit register types to avoid sign-extension or truncation surprises.
- **Cross-generation collision:** These are unscoped macros. Similar register/field names exist in other NBIO headers, so include ordering and ASIC selection matter.
- **No direct in-tree users found for VF10-VF13 names:** The specific macros may be generated for completeness. Lack of visible users makes stale or incorrect fields less likely to be caught by ordinary build or runtime paths.

## Unresolved Cross-Chunk References

- The previous chunk is required for the `BIF_CFG_DEV0_EPF0_VF10_0_DEVICE_CAP2` comment and all of that register's `__SHIFT` definitions through `FRS_SUPPORTED__SHIFT`.
- The next chunk is required for `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` mask constants, including the poison/TLP-prefix-related masks, and for subsequent VF13 AER severity/correctable/log/ARI/RTR fields.
- `nbio_4_3_0_offset.h` is required to map the field names in this chunk to actual config-space offsets such as the standard PCI header registers, PCIe capability offsets, MSI/MSI-X offsets, vendor-specific capability offsets, and AER offsets.
- Legal field values, reset defaults, privilege/SR-IOV ownership, host-versus-guest accessibility, write-one-to-clear behavior, and hardware sequencing rules are not visible in this shift/mask-only slice.
- Runtime behavior for NBIO 4.3.0 PCIe programming is implemented in other AMDGPU, SMU, PCI, firmware, or hypervisor-facing code; this chunk only exposes the generated bit layout.


### chunk_e7004dfe06c6_0013 lines 29606-31992

# Chunk Research: chunk_e7004dfe06c6_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 29606-31992

## Scope

This chunk is a middle slice of the generated AMD NBIO 4.3.0 shift/mask header. It is pure C preprocessor data: 2,157 visible `#define` macros and block-label comments, with no functions, structs, enums, executable statements, or include logic.

The range starts inside the `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` field set, continues through the tail of VF13 PCIe Advanced Error Reporting and ARI/RTR masks, then covers complete PCIe config-space field masks for virtual functions VF14 and VF15. It then switches to the `nbio_pcie0_pswusp0_pciedir_p` address block and defines field shifts/masks for PCIe port, RX, error injection, link control, speed, lane, equalization, CDR, bandwidth-change, SRIS, and retimer-related registers. The chunk ends inside the `PCIE_LC_CNTL7` shift list before its remaining shifts and all masks.

## APIs And Data Defined

- The public API is a generated macro namespace. Each register field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The VF13 portion includes the end of uncorrectable AER mask fields, full uncorrectable severity fields, correctable status/mask fields, AER capability/control bits, TLP header log words, TLP prefix log words, ARI enhanced capability/control fields, RTR enhanced capability list fields, and RTR timing data fields.
- VF14 and VF15 each define a near-identical PCI config capability surface:
  - Standard PCI header fields: vendor/device IDs, command/status, revision/class code, cache/latency/header/BIST, six BARs, CIS pointer, subsystem adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
  - PCIe capability fields: capability list header, capability register, device capability/control/status, link capability/control/status, device/link capability 2, control 2, status 2.
  - MSI and MSI-X capability fields: message control, address/data/mask/pending registers, table and PBA BAR/offset fields.
  - Vendor-specific enhanced capability fields and AER enhanced capability fields, including uncorrectable status/mask/severity, correctable status/mask, AER capability/control, TLP header logs, TLP prefix logs, ARI, and RTR timing data.
- The `nbio_pcie0_pswusp0_pciedir_p` portion defines low-level PCIe port and link-controller field APIs:
  - `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_REQUESTER_ID`, and `PCIE_P_PORT_LANE_STATUS`.
  - `PSWUSP0_PCIE_ERR_CNTL`, `PSWUSP0_PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, credit-allocation registers, physical/transaction error injection, and NAK counter fields.
  - `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PSWUSP0_PCIE_LC_SPEED_CNTL`, link-controller state registers 0-5, `PSWUSP0_PCIE_LC_CNTL2`, bandwidth-change control, CDR control, lane control, `PCIE_LC_CNTL3` through the visible start of `PCIE_LC_CNTL7`, and equalization force/best-setting registers.
- Numeric values are field bit positions and bit masks, not register addresses. Address offsets are expected to come from the matching `nbio_4_3_0_offset.h` header.

## Control Flow

There is no runtime control flow in this chunk. It influences compiled driver behavior through token-pasted register helpers and field update macros that combine a register symbol, a field symbol, a shift, and a mask.

The usual consumer flow is:

1. AMDGPU/NBIO code includes the generated offset and shift/mask headers for NBIO 4.3.0.
2. Register-access helpers select a register offset from the offset header and a field's shift/mask from this header.
3. Code reads, writes, or updates MMIO/config-space register values using these constants to isolate or position individual fields.
4. Hardware state changes in PCIe config capabilities, AER handling, MSI/MSI-X setup, virtual-function config exposure, link training, equalization, lane configuration, error injection, and link power/speed management.

Bad constants in this chunk would not create direct C control-flow errors, but they can redirect control decisions in the hardware by causing consumers to read the wrong bit, clear the wrong status, mask the wrong interrupt/error, or program the wrong link-training option.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its compile-time constants describe hardware-visible state fields for PCIe virtual functions and the physical PCIe/link-controller block.
- VF14/VF15 field state includes PCI command enable bits, status/error indications, BAR sizing/type bits, ROM aperture bits, MSI/MSI-X routing and masking state, PCIe capability negotiation fields, AER status/mask/severity bits, header/prefix log capture words, ARI controls, and reset-time reporting.
- Port/link-controller field state includes requester IDs, lane reversal/width, AER private masks, RX error dropping/generation controls, advertised/negotiated credits, explicit error-injection controls, NAK counters, link training timers, link width and speed controls, equalization settings, bandwidth-change signaling, CDR behavior, SRIS/SRNS configuration, hot-plug/native PME controls, ASPM/L1 behavior, retimer presence controls, and debug/status fields.
- Many masks describe multi-bit fields rather than single flags. Consumers must pair each mask with its corresponding shift before comparing or composing values.
- Several status fields are hardware-owned or write-one-to-clear in the underlying register contract; this chunk does not encode access type, reset value, or side-effect semantics.

## Dependencies

- The matching register-offset definitions should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk supplies field positions only.
- Consumers are NBIO/PCIe portions of AMDGPU that use generated register macros through helpers such as `RREG32`, `WREG32`, SOC15/NBIO register accessor macros, and field helpers that expect `__SHIFT`/`_MASK` naming.
- PCIe and SR-IOV code depends on the VF14/VF15 config-space macro families matching the same field layout used by neighboring VF chunks.
- AER, MSI/MSI-X, ARI, RTR, link training, speed switching, equalization, and retimer handling depend on PCIe architectural definitions plus AMD-specific PSWUSP0/LC register semantics.
- This header depends on generated-name consistency across the whole file. The adjacent chunks provide the earlier VF13 fields and the rest of `PCIE_LC_CNTL7` plus later PCIe/NBIO blocks.

## Risks And Invariants

- Register-map fidelity is the central invariant. Any numeric shift or mask change can silently corrupt PCIe config, AER classification, MSI/MSI-X masking, link training, or lane/speed programming.
- Shift/mask pairs must stay synchronized. A correct mask with an incorrect shift, or the reverse, will compile cleanly but extract or write the wrong value.
- VF14 and VF15 are intentionally repetitive. Copy/paste or generator drift between VF instances is high risk because differences may compile while exposing the wrong virtual-function capability or error behavior.
- The chunk starts mid-register: only the final shift and masks for `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK` are visible here. Local completeness checks must not treat the absent earlier shifts as deletion.
- The chunk ends mid-register: visible `PCIE_LC_CNTL7` contains only shifts through `LC_WAIT_FOR_LANES_IN_CONFIG`; its remaining shifts and all masks are outside the range.
- Long masks ending in `L` are intended C integer constants. Mechanical conversions that drop suffixes or narrow types could affect build warnings or expression typing on some configurations.
- Some fields are reserved, debug, strap, or error-injection controls. Accidentally using them in normal paths can alter link behavior or create artificial PCIe errors.
- This header does not define access permissions or write side effects. Consumers must still know which fields are read-only, sticky, write-one-to-clear, strap-derived, or safe to update.

## Unresolved Cross-Chunk References

- Lines before 29606 contain the beginning of `BIF_CFG_DEV0_EPF0_VF13_0_PCIE_UNCORR_ERR_MASK`, including most of its shift definitions.
- Lines after 31992 contain the rest of `PCIE_LC_CNTL7`, including additional shift definitions and the matching mask definitions for the visible fields.
- Neighbor chunks are needed to verify that VF13, VF14, VF15, and subsequent VF/register families remain complete and consistently generated.
- The matching `nbio_4_3_0_offset.h` chunk is needed to map these field macros to concrete register offsets and base indices.
- Runtime use sites in AMDGPU NBIO, PCIe, SR-IOV, AER, and link-management code are outside this header chunk, so field access direction and sequencing cannot be proven here.
- The generator or hardware register database that produced this header is not present in the chunk, so reserved-bit meanings, reset values, and access attributes remain external.


### chunk_45e7ba53c46d_0014 lines 31993-34376

# Chunk Research: chunk_45e7ba53c46d_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 31993-34376

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header segment. It contains only preprocessor constants, primarily `#define <REGISTER>__<FIELD>__SHIFT` and `#define <REGISTER>__<FIELD>_MASK`, plus register and address-block comments. There are no C functions, structs, enums, inline helpers, or executable statements in this slice.

The line range starts inside the `PCIE_LC_CNTL7` register definition: earlier fields and the `//PCIE_LC_CNTL7` marker are above the chunk, while this chunk contains later `PCIE_LC_CNTL7` shifts and all of its masks. The line range ends inside `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY`: it includes the register comment and three shift fields, but its remaining shift/mask fields continue after this chunk.

## Macro API Surface

- The public API of this chunk is a flat macro namespace for register field packing and extraction. Callers combine a `_MASK` constant with a matching `__SHIFT` constant to set, clear, or decode bitfields in MMIO/config-space registers whose base addresses are defined elsewhere.
- The covered register groups include PCIe link-control (`PCIE_LC_*`), strap (`PCIEP_STRAP_*`, `PCIE_STRAP_*`, `PSWUSP0_PCIEP_STRAP_MISC`), TX/RX datapath/control/status (`PCIE_TX_*`, `PCIE_RX_*`, `PCIE_P_*`, `PCIE_SDP_*`, `PCIE_CI_CNTL`), flow-control and credits (`PCIE_FC_*`, `PCIE_TX_CREDITS_*`), performance counters (`PCIE_PERF_*`), PRBS test registers (`PCIE_PRBS_*`), software reset (`SWRST_*`), clock/power management (`CPM_*`, `LC_CPM_*`, `LNCNT_CONTROL`), SMN aperture and SMU fenced/interrupt registers, and HIP aperture translation registers (`PCIE_HIP_REG0` through `PCIE_HIP_REG8`).
- Address-block comments show the chunk transitions from an earlier PCIe register area into `nbio_pcie0_pciedir` at line 32686 and then into `nbio_pcie0_pswuscfg0_cfgdecp` at line 34372.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time flow is simple textual inclusion by driver code that needs NBIO 4.3.0 register field constants. The ordering still matters for research because it mirrors hardware register layout:

- The chunk begins with link-training and strap-related link controller fields.
- It proceeds into PCIe TX credit, RX completion/control, config, power-management, and diagnostic state registers for `nbio_pcie0_pciedir`.
- It then lists repeated counter families: previous LTSSM state history registers, PRBS lane error counters, reset command/control bitmaps, per-port clock-gating masks, and TXCLK performance counter instances.
- The final lines introduce the next address block and the beginning of config-decode primary/secondary/subordinate bus-number latency fields.

## State Represented

- Link training and equalization state: `PCIE_LC_CNTL7` through `PCIE_LC_CNTL12`, force coefficient registers for 16 GT/s and 32 GT/s (`PCIE_LC_FORCE_COEFF2/3`, `PCIE_LC_FORCE_EQ_REQ_COEFF2/3`), scheduled RXEQ evaluation, ESM entry/rates/recalibration, loopback equalization, LSLD fields, and lane-management behavior.
- L1 PM substates and clock request behavior: `PCIE_LC_L1_PM_SUBSTATE` through `PCIE_LC_L1_PM_SUBSTATE5`, including L1.1/L1.2 override/powerdown/defer controls, `T_POWER_ON` values and FCH target addresses, LTR thresholds, CLKREQ filtering, refclk increment modes, and L1SS electrical-idle handling.
- Strap and capability state: `PCIEP_STRAP_LC`, `PCIEP_STRAP_LC2`, `PSWUSP0_PCIEP_STRAP_MISC`, `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, and `PCIE_STRAP_I2C_BD` expose lane reversal/negotiation, compliance, OBFF/LTR/CCIX support, I2C board straps, PME/DPC/ACS/AER-style capability enables, speed support, BAR sizing, and other port identity/capability fields.
- TX/RX and flow-control state: TX sequence/replay/ACK latency, NOP DLLP, outstanding request number, advertised/initial/actual credits for posted, non-posted, and completion traffic, VC1 credit fields, RX NAK counters, last RX/TX TLP snapshots, RCB completion behavior, ATS/LTR handling, sideband arbitration, SDP controls, and master/slave idle/credit status.
- Reset and power/clock state: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0/1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, endpoint reset command/control, `CPM_CONTROL`, `CPM_CONTROL_EXT`, `CPM_SPLIT_CONTROL`, and `LC_CPM_CONTROL_0/1` define software reset requests, reset enable classes, wait/complete/status bits, port and PCS reset bitmaps, dynamic TXCLK/RXP clock gating, CPM hysteresis/latency, and split clock-power gating options.
- Diagnostics and test state: `PCIE_LC_STATE6` through `PCIE_LC_STATE11` expose previous link-controller states 24-47; `PCIE_LC_STATUS1/2` expose lane reversal and active/inactive lane width state; `PCIE_PRBS_*` exposes clear/status/freerun/misc/user-pattern/bit-count/error-count fields for lanes 0-15; `PCIE_PERF_CNTL_TXCLK1` through `TXCLK10` and count registers expose event selectors, full bits, and 32-bit counters.
- Aperture/security/fenced state: `SMN_APERTURE_ID_A/B`, `PCIE_HIP_REG0` through `PCIE_HIP_REG8`, `PCIE_WPR_CNTL`, `SMU_PCIE_FENCED1_REG`, and `SMU_PCIE_FENCED2_REG` describe aperture IDs, HIP APT base/limit/enable/PASID/request mode fields, write-protect reset controls, and SMU-controlled crossfire/overclocking gate bits.

## Dependencies

- This header depends on the companion NBIO address header for register offsets; this chunk only provides field positions and masks, not register addresses.
- Consumers are expected to use AMDGPU register access helpers and normal C bit manipulation. The macros do not themselves enforce read-modify-write ordering, access width, privilege, reset sequencing, or hardware side effects.
- Field names assume AMD's generated ASIC register naming contract. Repeated register families rely on naming consistency, for example `SWRST_COMMAND_*` versus `SWRST_CONTROL_*`, `PCIE_PERF_CNTL_TXCLKn` plus `PCIE_PERF_COUNT0/1_TXCLKn`, and `_ADVT`, `_INIT`, and status variants for PCIe credit registers.
- Hardware semantics are external to the header. For example, whether a bit is read-only, write-one-to-clear, strap-sampled, sticky, dangerous during link training, or only valid for certain ports/speeds is not encoded in these macros.

## Risks and Invariants

- The chunk is generated data, so correctness depends on exact bit positions. Any drift between `_SHIFT` and `_MASK` for the same field would silently corrupt register programming. Multi-bit fields such as scheduled RXEQ intervals, LTR thresholds, credit counts, reset bitmaps, APT request modes, and per-port gating masks are especially sensitive.
- Several registers control disruptive hardware behavior: software resets, PHY/PCS resets, strap toggles, link disable/down/hot-reset selection, L1/L1.2 powerdown behavior, clock gating, overclocking gates, and write-protect reset causes. Incorrect writes can hang PCIe links, lose devices, or interfere with firmware-managed sequencing.
- Many fields are status or diagnostic snapshots, including last TLP, PRBS counters, state-history registers, credit status, and performance counter full bits. Treating status fields as writable control bits would be a caller bug; the header does not distinguish access type.
- The software reset families encode similar bit positions across command and enable/control registers. Callers must use the correct family: `SWRST_COMMAND_*` triggers or reports reset actions, while `SWRST_CONTROL_*` variants enable reset classes such as RCEN/ATEN-style controls.
- Repeated lane/port bitmaps assume the hardware lane/port mapping used by NBIO 4.3.0. Examples include `RESETPCS0` through `RESETPCS15`, port 0-8 CFG reset bits, TXCLK port A-P gating fields, and PRBS error counters 0-15.
- The beginning and ending of this chunk are not self-contained. `PCIE_LC_CNTL7` starts before line 31993, and `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` continues after line 34376.

## Unresolved Cross-Chunk References

- `PCIE_LC_CNTL7` is partially defined before this chunk. Its early `__SHIFT` fields and register marker are above line 31993; this chunk only contains later shifts and the masks.
- `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` is partially defined after this chunk. This line range includes `PRIMARY_BUS`, `SECONDARY_BUS`, and `SUB_BUS_NUM` shifts, but not the `SECONDARY_LATENCY_TIMER` shift or any masks.
- Register address definitions, register instance mapping, and actual AMDGPU call sites are outside this source slice. To determine who reads or writes these fields, inspect the matching `nbio_4_3_0_offset.h`/related headers and AMDGPU NBIO/PCIe implementation files.
- Access semantics such as read-only, write-one-to-clear, firmware ownership, reset defaults, and clock-domain constraints are not present in this generated mask header and must be resolved from hardware documentation or driver usage in other chunks.


### chunk_58f42a65dd25_0015 lines 34377-36840

# Chunk Research: chunk_58f42a65dd25_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 34377-36840

## Scope

This chunk is a generated-style AMD NBIO 4.3.0 shift/mask header slice. It defines C preprocessor constants for bit positions (`__SHIFT`) and bit masks (`_MASK`) used to pack and decode PCI/PCIe configuration-space and NBIO register fields.

The requested range is data-only preprocessor content. It contains no functions, structs, enums, storage objects, conditionals, loops, calls, or direct MMIO operations. The range contains 2,133 `#define` lines and 325 comment markers. Most visible registers have both shift and mask definitions, but the chunk starts and ends mid-register: it begins in `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` after several earlier shift definitions, and ends in the shift portion of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2` before that register's remaining shifts and masks.

Visible address-block comments divide the content into:

- Tail of `nbio_pcie0_pswuscfg0_cfgdecp`, covering PCI bridge-style bus, I/O, memory, prefetchable-memory, secondary-status, and subsystem-ID fields.
- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, covering root-complex bridge window/status fields, slot capability/control/status fields, and root-complex subsystem-ID capability fields.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, covering endpoint function 0 PCI config header fields, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific and virtual-channel enhanced capabilities, device serial number, AER, resizable BARs, power budgeting, dynamic power allocation, secondary PCIe capability, lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, PCIe margining, VF resizable BAR, and 32 GT/s link capability/control/status fields.
- Start of `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`, covering virtual-function 0 config header fields and PCIe capability fields through the beginning of `DEVICE_CAP2`.

## APIs And Data Defined

The exported API is a flat generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: low bit position for a named field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Major register families visible in this chunk:

- PCI bridge and root-complex windowing: `PSWUSCFG0_*` and `BIF_CFG_DEV0_RC_*` macros define primary/secondary/subordinate bus numbers, secondary latency timer, I/O base/limit, memory base/limit, prefetchable base/limit including upper 32-bit pieces, secondary status, SSID capability list, and subsystem vendor/device IDs.
- Slot capability/control/status: `SLOT_CAP`, `SLOT_CNTL`, `SLOT_STATUS`, and version-2 slot fields describe hotplug indicators, power controls, attention button events, MRL/presence/power-fault events, command-completed and data-link-change interrupts, slot power limit fields, physical slot number, and interlock controls.
- Endpoint config header: `BIF_CFG_DEV0_EPF0_*` and `BIF_CFG_DEV0_EPF0_VF0_*` define vendor/device IDs, command/status bits, class-code bytes, cache/latency/header/BIST, BARs 1-6, CardBus CIS pointer, adapter/subsystem ID, ROM base address and validation fields, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI power-management capability: PM capability list, PM capability flags, data select/scale, PME support/status/enable, power-state control, bridge extensions, B2/B3 support, and soft-reset controls.
- PCIe base capability: PCIe capability list/header, device capability/control/status, link capability/control/status, device/link capability 2, device/link control 2, and link status 2 fields. These include payload sizes, read request size, relaxed ordering, no-snoop, FLR, completion timeout, LTR enable, atomic operation enablement, link speed/width, ASPM/PM state, retrain/link disable, equalization state, DRS, OBFF, emergency power reduction, and lane/equalization telemetry.
- Interrupt capabilities: MSI fields cover message control, 32-bit and 64-bit message address/data, mask, and pending bits. MSI-X fields cover table size, function mask, enable, table offset/BIR, and PBA offset/BIR.
- Extended PCIe capabilities: vendor-specific headers, VC port/resource controls, device serial number, AER uncorrectable/correctable error status/mask/severity, AER capability/control, header/TLP prefix logs, resizable BAR controls, power budget fields, DPA controls and per-substate allocations, secondary capability link/lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, margining, VF resizable BAR, and 32 GT/s fields.
- SR-IOV and VF support: physical function fields define VF enable/migration/ARI/cache-line-size controls, initial/total/active VF counts, first VF offset, VF stride, VF device ID, page-size selection, VF BARs, and migration-state-array offset. The chunk then starts the VF0 config-space mirror with its own header, PCIe capability, device/link control/status, and the first `DEVICE_CAP2` shifts.

## Control Flow

There is no local runtime control flow. The only ordering is generated register-map order: bridge/root-complex fields, endpoint physical-function fields, then virtual-function fields.

Typical external use is:

1. A C file includes `nbio_4_3_0_offset.h` for register offsets and this `nbio_4_3_0_sh_mask.h` header for field masks/shifts.
2. Consumer code names a register and field through macros such as `REG_SET_FIELD`, direct mask operations, or generated SOC15 register helpers.
3. Token-pasting expands the register and field names to the constants in this file.
4. Runtime code reads, modifies, writes, or polls the corresponding NBIO/PCIe configuration register.

Visible consumers for this exact header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` and the SMU13 power-management files `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`. For fields inside this chunk, `nbio_v4_3.c` directly uses `BIF_CFG_DEV0_EPF0_DEVICE_CNTL2__LTR_EN_MASK` when toggling LTR and writes `regBIF_CFG_DEV0_EPF0_PCIE_LTR_CAP` during LTR setup.

## State And Data Effects

This chunk itself has no mutable software state and no side effects. The macros are immutable compile-time data.

The constants describe hardware state that can be observed or changed by external consumers:

- PCI bus/resource state: bus numbering, I/O and memory aperture base/limit registers, prefetchable upper address registers, and secondary status flags.
- Endpoint identity and resource state: vendor/device IDs, class code, BARs, ROM address/enable, subsystem IDs, interrupt pins/lines, and command/status bits for I/O, memory, bus mastering, parity, SERR, fast back-to-back, interrupt disable, and error reporting.
- PCIe link/device state: maximum payload/read sizes, FLR initiation, transaction pending, link speed/width, link training, data link active, bandwidth-management interrupts, equalization completion/phase/downstream-port status, retimer presence, DRS signaling, and 16 GT/s or 32 GT/s capability/control/status.
- Power and latency state: PCI PM state/PME, slot power limit, LTR capability/control, DPA substate allocations, power-budget selected data, and emergency power reduction capability/initiation.
- Error and diagnostic state: AER uncorrectable/correctable status/mask/severity bits, ECRC controls, header and TLP prefix logs, lane error status, local/RTM parity mismatch status, and data-link feature exchange status.
- Virtualization and isolation state: ACS source validation/translation blocking/redirect/direct-translated-P2P/Egress control bits, PASID enable/execution/privileged mode, ARI controls, multicast controls, SR-IOV VF enable/count/stride/BAR/page-size controls, and VF0-visible capability/control/status fields.

## Dependencies

- Register offsets, config-space addresses, and SOC15 register identifiers are defined outside this chunk in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`.
- Runtime access semantics come from AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, and `REG_SET_FIELD`, not from this header.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes this header and depends on its field constants for NBIO setup, including LTR enable/disable handling.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the same offset and shift/mask headers as part of SMU13 platform support.
- Correct behavior also depends on external PCIe/NBIO hardware documentation for reset values, legal enum encodings, access permissions, write-one-to-clear behavior, sticky status bits, reserved-bit handling, and timing requirements. None of those are encoded in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly while causing driver code to write, clear, or poll the wrong PCIe/NBIO bit.
- Macro spelling is an API surface. Register prefixes such as `BIF_CFG_DEV0_EPF0`, `BIF_CFG_DEV0_EPF0_VF0`, and `BIF_CFG_DEV0_RC`, plus generated suffixes such as `__SHIFT` and `_MASK`, must stay stable for token-pasted consumers.
- Boundary risk: line 34377 starts after earlier `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` shift definitions. A report or validator that reads only this chunk sees the `SECONDARY_LATENCY_TIMER` shift and all masks, but not the `PRIMARY_BUS`, `SECONDARY_BUS`, or `SUB_BUS_NUM` shifts.
- Boundary risk: line 36840 ends in the middle of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`. Later shifts and every mask for that register continue after the requested range.
- Fields whose hardware names end in `MASK` produce macro names ending in `_MASK_MASK`, for example AER mask registers. This looks redundant but is the generated spelling and must not be normalized.
- Many fields are status, interrupt, or event bits. Misusing masks for `*_STATUS`, `*_PENDING`, `*_DET`, `*_ABORT`, `*_ERR`, `*_CLEAR`, or `*_MASK` fields can produce lost PCIe errors, stuck interrupt state, bad hotplug handling, or incorrect error-reporting policy.
- Control and capability registers are adjacent and similarly named. Confusing `*_CAP` with `*_CNTL`, or physical-function `BIF_CFG_DEV0_EPF0_*` fields with VF mirror `BIF_CFG_DEV0_EPF0_VF0_*` fields, can silently target the wrong config-space view.
- Multi-bit values such as BAR sizes, link speed/width, payload size, read request size, power limits, table sizes, VF counts/strides, page sizes, PASID width, ACS egress vector control, margining commands, and equalization presets require caller-side range checks before shifting. These macros only provide bit layout.
- Full-register masks such as `0xFFFFFFFFL` describe 32-bit fields and logs. Changing literal widths or signedness may affect packing on different C integer widths.
- Repetition is intentional. Similar PF/VF and BAR1-BAR6/lane0-lane15 patterns should not be deduplicated by hand because each name maps to a distinct hardware field.

## Unresolved Cross-Chunk References

- The beginning of `nbio_pcie0_pswuscfg0_cfgdecp` and the first shifts for `PSWUSCFG0_SUB_BUS_NUMBER_LATENCY` are before line 34377.
- The remainder of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`, including `EMER_POWER_REDUCTION_INIT_REQ`, `FRS_SUPPORTED`, and all masks, continues after line 36840.
- Later VF0 PCIe capability registers after `DEVICE_CAP2` are outside this chunk, so this range does not provide a complete VF0 capability map.
- Register offsets, base indexes, include guard close, and any later NBIO address blocks are outside this chunk.
- Legal enum values for fields such as device/link speeds, DRS signaling, OBFF, completion-timeout values, power states, DPA transition latency, SR-IOV migration state, lane margining commands, and equalization presets are not visible here.
- Access types, reset values, write-one-to-clear semantics, reserved-bit rules, and programming sequences must be resolved from hardware documentation or consuming driver code outside this generated shift/mask slice.


### chunk_3179f6957278_0016 lines 36841-39261

# Chunk Research: chunk_3179f6957278_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 36841-39261

## Scope

This chunk is part of AMD NBIO 4.3.0's generated register shift/mask header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. It defines no functions, types, storage, executable branches, or direct MMIO accesses.

The range begins inside `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`, covers the tail of the VF0 PCIe capability block, then covers the full visible configuration-space mask surface for virtual functions VF1 and VF2 under `BIF_CFG_DEV0_EPF0`. It continues into VF3 and ends inside `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS`.

Visible address-block markers identify `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`, `..._vf2_bifcfgdecp`, and `..._vf3_bifcfgdecp`. The VF0 block started in an earlier chunk, and VF3 continues in the next chunk.

## APIs And Register Macro Surface

The public API surface is macro-only. Each field follows the generated AMD register convention:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these macros with matching NBIO 4.3.0 register address definitions and AMDGPU register helpers to compose, update, and extract bitfields.

The VF0 portion is the end of the PCIe extended capability surface:

- `VF0_DEVICE_CAP2`, starting at `EMER_POWER_REDUCTION_INIT_REQ` and `FRS_SUPPORTED` shifts, then masks for completion timeout support, ARI, AtomicOp, CAS128, relaxed ordering/P2P, LTR, TPH, line cache size, 10-bit tags, OBFF, TLP prefixes, emergency power reduction, and FRS.
- `VF0_DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`, exposing completion timeout, ARI/AtomicOp/IDO/LTR/OBFF controls, target link speed, compliance/de-emphasis settings, equalization status, crosslink/downstream presence, and DRS message status.
- `VF0_MSI_*` and `VF0_MSIX_*` registers for MSI/MSI-X capability list entries, control, message address/data, per-vector mask and pending bits, table BIR/offset, and PBA BIR/offset.
- `VF0_PCIE_VENDOR_SPECIFIC*`, `VF0_PCIE_ADV_ERR_*`, header/TLP-prefix logs, and `VF0_PCIE_ARI_*` registers for VSEC metadata, AER status/mask/severity/capability, captured TLP headers and prefixes, and ARI capability/control fields.

The VF1 and VF2 portions each expose a near-complete PCI/PCIe configuration-space field set:

- Standard PCI header fields: vendor/device ID, command, status, revision, programming interface, class/subclass, cache line, latency, header, BIST, BARs 1-6, CardBus CIS pointer, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list header, PCIe capability/control metadata, device capability/control/status, link capability/control/status, and second-generation capability/control/status registers.
- MSI and MSI-X capability fields: enable bits, multi-message capability/enable, 64-bit and per-vector masking support, extended data support, message address/data, mask/pending registers, MSI-X table size/function mask/enable, table location, and PBA location.
- Vendor-specific and AER fields: VSEC enhanced capability list/header/scratch registers; AER enhanced capability list; uncorrectable error status/mask/severity; correctable error status/mask; AER capability/control; four dwords of header log; four dwords of TLP prefix log; ARI enhanced capability, capability, and control.

The VF3 portion repeats the same standard PCI header, PCIe capability, MSI/MSI-X, VSEC, and most AER definitions through `PCIE_UNCORR_ERR_SEVERITY`. Only the first two shift definitions for `VF3_PCIE_CORR_ERR_STATUS` are in this chunk.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow lives in AMDGPU NBIO, PCIe, SR-IOV, interrupt, and error-handling code that uses these constants with register offsets.

The field groups imply several external programming flows:

- PCI configuration setup enables or disables IO, memory, bus mastering, SERR, and interrupt disable bits through `COMMAND`, observes capability-list and error status bits through `STATUS`, and programs BAR/ROM/capability-related fields.
- PCIe capability handling negotiates or reports payload size, read request size, relaxed ordering, no-snoop, FLR, link speed/width, ASPM, clock power management, link retrain/disable, equalization, DRS, FRS, OBFF, LTR, 10-bit tags, AtomicOps, ARI, IDO, and completion timeout behavior.
- Interrupt setup programs MSI/MSI-X control and message registers, table/PBA locations, per-vector masking, pending bits, and extended message data where supported.
- AER flows inspect and clear correctable or uncorrectable error status, apply masks and severity policy, use first-error/ECRC/multi-header capability bits, and read header/TLP-prefix logs after errors.
- ARI and VSEC flows traverse enhanced capability `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields, then use ARI next-function/function-group fields or vendor-specific scratch data as directed by external code.

The header does not encode access type, ordering, locking, write-one-to-clear behavior, or reset semantics; those must come from the register specification and callers.

## State

The chunk models hardware state as bit-level constants for SR-IOV-style virtual-function PCI configuration spaces:

- Identity and enumeration state: vendor/device IDs, revision/class fields, capability pointers, PCIe/extended capability IDs, versions, and next pointers.
- Resource mapping state: BAR address fields, ROM address/enable, MSI-X table/PBA BIR and offsets, and MSI message address/data fields.
- PCI command/status state: IO/memory/bus-master enables, SERR and interrupt disable, capability-list presence, parity/system/abort error status, and class/header/BIST metadata.
- PCIe device/link state: payload/read-request sizing, error reporting enables, no-snoop and relaxed-ordering enables, aux power/transactions pending, link speed/width, retrain/common-clock/ASPM controls, link training, equalization phase success, crosslink/downstream presence, and power-management-oriented capabilities such as LTR/OBFF/emergency power reduction.
- Interrupt state: MSI enable, multi-message count, 64-bit and per-vector mask support, extended data support, MSI mask/pending bits, MSI-X table size/function mask/enable, and PBA state.
- Error state: AER uncorrectable and correctable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, blocked TLPs, replay errors, advisory non-fatal errors, and header-log overflow.
- Diagnostic log state: header log dwords, TLP prefix log dwords, VSEC scratch registers, AER first-error pointer, ECRC generation/check capability and enable bits, and multi-header receive controls.

## Dependencies

This header fragment depends only on the C preprocessor syntactically, but it is useful only inside the broader generated AMD ASIC register ecosystem.

Important external dependencies include:

- Matching NBIO 4.3.0 offset/address headers that define the register addresses corresponding to these mask/shift names.
- AMDGPU register helper macros or inline functions that expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- PCI, PCIe, SR-IOV, MSI/MSI-X, AER, ARI, and vendor-specific capability handling code that supplies access width, ordering, and semantic interpretation.
- Hardware register database inputs or specifications for reset values, valid encodings, read/write permissions, write-one-to-clear behavior, and reserved-bit policy.

The repeated VF0-VF3 naming implies that consumers may compute or select per-VF register addresses elsewhere; this chunk only supplies the field layouts.

## Risks

- The chunk begins mid-register at `VF0_DEVICE_CAP2`. Earlier shifts for many `VF0_DEVICE_CAP2` fields are outside this range, so a merged report must combine the prior chunk to avoid an incomplete VF0 capability description.
- The chunk ends mid-register after two shift definitions in `VF3_PCIE_CORR_ERR_STATUS`; the rest of that register's shifts and all masks are in the next chunk.
- These are generated hardware constants. A single wrong shift or mask can compile cleanly while causing a caller to misprogram a VF capability, fail to clear or mask an error, or overwrite an adjacent field.
- Many blocks are mechanically repeated across VF1, VF2, and VF3. Generator or copy/paste drift between instances would be hard to catch through C compilation alone.
- Field names such as `*_MASK__...` and generated suffixes such as `..._MASK_MASK` can confuse string-based tooling; the first `MASK` may be part of the hardware field name, while the final suffix denotes the generated bit mask.
- Access semantics are not represented. Names such as `STATUS`, `PENDING`, `CLR`-like error fields, `MASK`, `SEVERITY`, `ENABLE`, and `EN` suggest different read/write behavior that must be confirmed before composing writes.
- High-bit constants use `L` suffixes such as `0x80000000L`; consumers should follow existing AMD helper conventions and avoid signedness-sensitive arithmetic or narrowing.
- Reserved and capability fields may be read-only or hardware-owned. Full-register writes that do not preserve reserved bits can be unsafe even when the masks appear complete.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `BIF_CFG_DEV0_EPF0_VF0_DEVICE_CAP2`, including earlier field shifts and the block context before line 36841.
- Previous chunk: needed to determine the full VF0 standard PCI/PCIe configuration surface preceding the tail covered here.
- Next chunk: needed to complete `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS`, then continue VF3 AER capability/control, log, prefix-log, ARI, and any following VF address blocks.
- External generated offset headers: needed to bind these field masks to MMIO/config-space addresses and to verify per-VF address-block layout.
- External AMDGPU consumers and hardware specs: needed to establish which fields are read-only status, write-one-to-clear, self-clearing command bits, ordinary read/write controls, or reserved/preserved bits.


### chunk_2503172ef76f_0017 lines 39262-41698

# Chunk Research: chunk_2503172ef76f_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 39262-41698

## Scope And Role

This chunk is part of a generated AMD NBIO 4.3.0 register shift/mask header. It exports C preprocessor constants for PCI/PCIe configuration-space register fields under `BIF_CFG_DEV0_EPF0_*`, mainly for SR-IOV virtual functions. The local API is macro-only: each field is represented by a `__SHIFT` constant and a matching `_MASK` constant used by downstream register helpers to pack or extract bitfields.

The range begins inside the tail of the `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS` group, then completes the remaining VF3 AER/header-log/ARI field macros. It contains complete `nbio_nbif0_bif_cfg_dev0_epf0_vf4_bifcfgdecp`, `vf5`, and `vf6` address blocks, and then starts the `vf7` block from legacy PCI header fields through `BIF_CFG_DEV0_EPF0_VF7_LINK_CAP`. The chunk ends before `VF7_LINK_CNTL`, so the VF7 PCIe capability block is incomplete here.

## Exported API Surface

The exported API consists of 2,146 `#define` entries. Visible macro families include:

- Partial VF3 AER and ARI fields: corrected error status/mask, advanced error capability/control, header log and TLP prefix log DWORDs, ARI enhanced capability list, ARI capability, and ARI control.
- Complete VF4, VF5, and VF6 configuration headers: vendor/device IDs, command/status, revision/class/interface fields, cache line/latency/header/BIST, BAR1-BAR6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Complete VF4-VF6 PCIe capability fields: PCIe capability list/capability, device capability/control/status, link capability/control/status, second-generation device and link capability/control/status groups, MSI and MSI-X capability registers, vendor-specific enhanced capability registers, PCIe AER enhanced capability list, uncorrectable/correctable error status/mask/severity, AER capability/control, header logs, TLP prefix logs, and ARI capability/control.
- Partial VF7 configuration header and PCIe capability fields: the same initial PCI header and early PCIe capability groups through `BIF_CFG_DEV0_EPF0_VF7_LINK_CAP`.

The complete VF4-VF6 blocks repeat the same field layout with only the virtual-function number changed. This regularity is important for generated consumers or audits that compare VF instances.

## Control Flow

There is no executable control flow in this chunk. Ordering is declarative:

- Register comment lines identify a register group.
- A run of `__SHIFT` definitions gives bit positions.
- A run of `_MASK` definitions gives field masks.
- Address block comments mark virtual-function configuration-space blocks.

Runtime control flow is indirect. Code that includes this header supplies these macros to helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, or `WREG32_SOC15` against companion offset macros. The branch decisions and MMIO/config-space accesses live in NBIO, PCIe, SR-IOV, and SMU code, not in this header.

## State And Data Model

This chunk introduces no mutable C state. It describes hardware state layout for PCI/PCIe configuration registers:

- `__SHIFT` values are least-significant bit positions.
- `_MASK` values are bit masks, usually `L`-suffixed hexadecimal constants sized to 8, 16, or 32-bit register fields.
- Full-register log fields such as `PCIE_HDR_LOG*` and `PCIE_TLP_PREFIX_LOG*` expose `0xFFFFFFFFL` masks at shift `0x0`.
- Multi-bit fields encode PCIe capability values such as payload size, read request size, link speed/width, ASPM/power-management state, DRS signaling control, MSI vector count, table sizes, BAR indicators, AER first error pointer, and ARI next function/function group values.

The affected hardware state, when used by consumers, includes VF command/status enable bits, BAR apertures, ROM base fields, interrupt configuration, PCIe error reporting, link capability/status/control metadata, MSI/MSI-X configuration, AER logs, TLP prefix/header capture, and ARI virtual-function routing metadata.

## Dependencies And Consumers

The macros depend on companion generated offset headers for register addresses. For this same ASIC generation, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h` provides matching `regBIF_CFG_DEV0_EPF0_VF*_*` addresses and base indices, for example VF4 at `regBIF_CFG_DEV0_EPF0_VF4_VENDOR_ID` and VF7 link-control offsets after this chunk. Related NBIF-generated offset and shift/mask files also contain corresponding config-space names.

Direct include users found in this tree are:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, which includes both `nbio_4_3_0_offset.h` and this shift/mask header for NBIO register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`, which include this header for SMU/NBIO register field definitions.

The visible chunk does not show direct use sites for these specific VF4-VF7 macros, but their naming and layout make them available to generic register helper macros and any code that reads or writes SR-IOV VF PCIe config fields.

## Risks

- The chunk starts mid-register. The first visible line is a `VF3_PCIE_CORR_ERR_STATUS` field after earlier fields from the same register were defined in the previous chunk, so per-register analysis must merge backward.
- The chunk ends mid-VF7 block. `VF7_LINK_CAP` masks are present, but `VF7_LINK_CNTL` starts after line 41698, so any VF7 PCIe capability summary is incomplete without the next chunk.
- Generated register headers are brittle: a wrong shift, mask, suffix, or spelling still compiles but can cause incorrect hardware field updates.
- Many VF4-VF6 definitions are near-identical. Instance copy/generation mistakes can be hard to detect because the compiler cannot validate that a VF5 mask matches VF5's register offset rather than another VF instance.
- PCIe error-status, mask, and severity fields are semantically different but mechanically similar. Confusing `*_STATUS`, `*_MASK`, and `*_SEVERITY` macros in consumers can alter error reporting instead of observing it.
- AER header and TLP prefix log registers are full-width fields. Consumers need external PCIe/AER semantics for capture and clear behavior; this header encodes only bit positions.
- MSI/MSI-X and BAR fields affect interrupt delivery and memory aperture interpretation. Incorrect masks can create failures that are only visible under SR-IOV, virtualization, or specific PCIe topology conditions.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `BIF_CFG_DEV0_EPF0_VF3_PCIE_CORR_ERR_STATUS` and earlier VF3 AER groups, especially the missing leading status fields before line 39262.
- Previous chunks likely contain complete VF0-VF3 address blocks; the whole-file report should compare their layouts with the complete VF4-VF6 blocks here.
- Next chunk must complete `BIF_CFG_DEV0_EPF0_VF7_LINK_CNTL` and the rest of VF7's PCIe capability, MSI/MSI-X, AER, log, and ARI fields.
- Companion offset headers are required to bind these masks to actual register addresses; this chunk alone cannot identify MMIO/config-space access paths.
- Whole-file analysis should connect these VF blocks with any SR-IOV enablement and VF enumeration code that may dynamically choose VF register instances.


### chunk_dfe81e0a9a91_0018 lines 41699-44121

# Chunk Research: chunk_dfe81e0a9a91_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 41699-44121

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header segment for PCIe BIF configuration registers under `BIF_CFG_DEV0_EPF0`. It covers the tail of virtual function 7 (`VF7`), complete register field definitions for `VF8` and `VF9`, and the beginning of `VF10` through part of `PCIE_UNCORR_ERR_MASK`.

The content is entirely preprocessor constants. Each register block is introduced by a `//BIF_CFG_...` comment and then defines `__SHIFT` and `__MASK` macros for fields in that register. There are no functions, inline helpers, types, or executable statements in this range.

## APIs and Exports

The public surface is a dense set of C preprocessor macros for register bitfield access. Consumers include AMDGPU/NBIO code that needs to compose, extract, or compare PCI/PCIe config-space values for SR-IOV virtual functions. The naming scheme is consistent:

- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

Visible virtual function coverage:

- `VF7`: 424 macros visible in this chunk, starting mid-register at `LINK_CAP` masks and continuing through PCIe ARI control.
- `VF8`: 622 macros, a complete VF config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF9`: 622 macros, a complete VF config block from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF10`: 481 macros visible, beginning at `VENDOR_ID` and ending mid-register inside `PCIE_UNCORR_ERR_MASK`.

Major exported register families visible here:

- Basic PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, `BASE_ADDR_1` through `BASE_ADDR_6`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt and latency fields.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data registers, mask and pending registers, 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- Vendor-specific PCIe extended capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- ARI fields: `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, `PCIE_ARI_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, which mirrors PCI/PCIe configuration-space layout for each virtual function. Repeated VF blocks follow the same register sequence and field naming pattern so generated users can target different VFs by macro name.

The chunk has two important structural boundaries:

- It starts in the middle of the `VF7_LINK_CAP` block, after the `LINK_CAP` field shift definitions and before the remaining `LINK_CAP` masks.
- It ends in the middle of the `VF10_PCIE_UNCORR_ERR_MASK` block, after several `__SHIFT` definitions and the first masks for that register.

## State and Data Model

The macros encode register layout as compile-time state:

- `__SHIFT` values give bit positions, expressed as hex constants such as `0x0`, `0x10`, and `0x1f`.
- `_MASK` values give bit masks with an `L` suffix, mostly 16-bit or 32-bit constants matching the underlying config register width.
- Single-bit flags use one-bit masks, while multi-bit fields use contiguous masks such as `0x000003F0L`, `0x00C00000L`, or `0xFFF00000L`.

The encoded hardware/PCIe state includes:

- Command/control bits for IO, memory, bus mastering, interrupts, parity, SERR, relaxed ordering, no-snoop, FLR, completion timeout, LTR, OBFF, ARI forwarding, atomic operations, and TLP prefix behavior.
- Status bits for PCI and PCIe errors, transaction pending state, emergency power reduction, link training, link bandwidth management, DL active state, equalization phases, downstream presence, and DRS messages.
- Capability fields for payload size, link speed/width, ASPM/power management, link equalization, MSI/MSI-X table metadata, AER capability, and ARI next function information.
- Logging registers for AER header logs and TLP prefix logs, exposed as full 32-bit fields.

## Dependencies

This chunk has no include directives or direct symbol dependencies of its own. Its dependencies are implicit:

- It depends on the surrounding generated header for include guards, register offset definitions, and adjacent shift/mask macro blocks.
- Consumers depend on these exact macro names matching register definitions elsewhere in the AMDGPU tree, typically companion offset headers and MMIO/config-space access helpers.
- Hardware semantics come from AMD NBIO 4.3.0 and PCI/PCIe capability layouts; this header only exposes bit positions and masks.

## Risks

- Because the file is generated and repetitive, manual edits are high risk. A single mistyped shift or mask silently corrupts register programming or status decoding for one VF while neighboring VFs remain correct.
- The chunk boundaries split register blocks. Any merged research or validation must include adjacent chunks before deciding whether `VF7_LINK_CAP` and `VF10_PCIE_UNCORR_ERR_MASK` are complete and internally consistent.
- The repeated VF8/VF9/VF10 patterns invite copy/paste drift. Automated comparison across VFs is useful, but differences may still be intentional if generated from hardware tables.
- Field names sometimes end in words like `MASK`, producing macro names such as `...ERR_MASK__DLP_ERR_MASK_MASK`. This is expected by the generator but can look suspicious to readers or simple linters.
- `L`-suffixed constants rely on C integer promotion behavior. On supported kernel targets this is normal, but downstream tooling that parses masks outside C must preserve the full 32-bit value.

## Unresolved Cross-Chunk References

- Lines before 41699 contain the start of the `VF7_LINK_CAP` register, including its comment and shift definitions for fields whose masks appear at the beginning of this chunk.
- Lines after 44121 contain the rest of `VF10_PCIE_UNCORR_ERR_MASK`, followed by the remaining `VF10` AER, logging, and ARI definitions.
- Earlier chunks likely define complete `VF0` through `VF6` blocks and the first part of `VF7`; later chunks likely continue `VF10` and subsequent virtual functions. Whole-file analysis should compare all VF blocks for generated consistency.


### chunk_d87c49dd24e0_0019 lines 44122-46554

# Chunk Research: chunk_d87c49dd24e0_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 44122-46554

## Scope

This chunk is a data-only slice of the generated AMD NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space bit fields under `BIF_CFG_DEV0_EPF0_VF*` virtual-function blocks.

The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF10_PCIE_UNCORR_ERR_MASK`, continues through the rest of the VF10 Advanced Error Reporting and ARI field definitions, contains complete VF11, VF12, and VF13 field-mask blocks, and ends in the middle of `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP`. It has no functions, structs, enums, inline helpers, executable statements, or include directives.

Within the requested range there are 2,143 `#define` entries: 1,069 `__SHIFT` constants and 1,074 `_MASK` constants, covering 279 register names. The visible per-VF register groups are:

- VF10: the tail of AER uncorrectable-error mask/severity, correctable-error status/mask, AER capability/control, header logs, TLP prefix logs, and ARI capability/control.
- VF11, VF12, VF13: complete repeated PCI config-space field maps from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- VF14: the beginning of a repeated PCI config-space field map from `VENDOR_ID` through the first four visible `DEVICE_CAP` mask fields.

## APIs And Data Defined

The public API surface is a generated macro namespace. Each register field gets a shift macro and a mask macro named in this pattern:

`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
`BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

The macros define bit positions and bitmasks for callers that read, write, or update PCIe configuration registers. They do not define register addresses; the companion offset header provides `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>` offsets for the same logical registers.

Major visible register families include:

- Conventional PCI header fields: vendor/device IDs, command/status bits, revision and class-code bytes, cache-line and latency registers, header/BIST, BARs 1-6, CardBus CIS pointer, subsystem IDs, ROM BAR fields, capability pointer, interrupt line/pin, minimum grant, and maximum latency.
- PCIe base capability fields: capability list header, PCIe capability, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X fields: capability list entries, message-control bits, 32-bit and 64-bit address/data/mask/pending fields, MSI-X table and pending-bit-array fields.
- Vendor-specific enhanced capability fields: enhanced capability list header, vendor-specific header, and two vendor-specific payload dwords.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ARI fields: ARI enhanced capability list, ARI capability, and ARI control/function-group fields.

The VF11, VF12, and VF13 blocks are structurally identical in this range. The VF number embedded in the macro name is part of the API, so consumers can select the correct virtual function by token-pasting or explicit macro reference.

## Control Flow

There is no runtime control flow in this chunk. It participates in compile-time register access construction.

The typical consuming flow is:

1. AMDGPU NBIO or SMU code includes `nbio_4_3_0_sh_mask.h` with the matching NBIO offset header.
2. Code reads or prepares a PCIe config register value using the corresponding `cfgBIF_CFG_*` offset macro from the offset header.
3. A field value is extracted or inserted using the `__SHIFT` and `_MASK` macros from this header.
4. The final value is passed to low-level AMDGPU register/config-space access helpers.

Because this chunk defines only constants, it affects control flow indirectly. A wrong field mask or shift can make later driver decisions observe the wrong PCIe capability, enable the wrong feature bit, fail to mask an error source, or write an unintended control bit.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes by itself. Its constants describe hardware-visible state owned by NBIO/BIF PCIe configuration space.

State represented by the fields includes:

- PCI command/status enables and sticky status bits such as memory access, bus mastering, interrupt disable, SERR, parity reporting, target/master abort reporting, and capability-list presence.
- BAR and ROM BAR address/control fields, including ROM enable and ROM validation status/details.
- PCIe device and link state such as max payload, FLR support/initiation, relaxed ordering, no-snoop, read request size, link speed/width, ASPM, retrain/common-clock controls, data-link status, bandwidth notifications, and equalization/target speed controls.
- MSI/MSI-X capability state, including enable bits, vector counts, 64-bit/per-vector masking support, table/PBA BIR and offset fields, and message address/data/mask/pending fields.
- AER state and policy for uncorrectable and correctable PCIe errors, including DLP, surprise-down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, blocked TLP, atomic egress blocked, TLP prefix blocked, and poisoned-TLP egress blocked bits.
- AER logging state for header log and TLP prefix log dwords.
- ARI capability/control state for MFVC/ACS function groups, next function number, and ARI function group selection.

Many masks are full-width register payload fields, such as BARs, message addresses, header logs, and TLP prefix logs using `0xFFFFFFFFL`. Narrow byte/word fields use `0xFFL`, `0xFFFFL`, or packed bit ranges.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes `nbio/nbio_4_3_0_sh_mask.h` for NBIO 4.3 register field definitions.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include the same header for SMU-side NBIO field access.
- The matching register-offset companion is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; this chunk only defines field positions and masks.
- Register access depends on AMDGPU low-level MMIO/config-space helpers and register macro conventions outside this chunk.
- The definitions correspond to PCI/PCIe architectural concepts, especially conventional PCI headers, PCIe capability structures, MSI/MSI-X, PCIe Advanced Error Reporting, vendor-specific extended capabilities, and ARI.

## Risks And Invariants

- Numeric fidelity is the main invariant. These masks and shifts are generated hardware contracts; a one-bit error can silently corrupt PCIe feature detection or control.
- Shift and mask pairs must stay consistent. For a field shifted by `n`, the matching mask must cover the correct bit or bit range at that position.
- The VF11, VF12, and VF13 blocks intentionally repeat the same register/field shape with only the VF index changed. A manual edit that changes one VF block but not its peers is suspicious unless backed by ASIC documentation.
- Some names contain repeated words such as `MASK__..._MASK` because the underlying register is itself a mask register. These are not duplicate suffix bugs.
- Full-width payload masks such as `0xFFFFFFFFL` are expected for BARs, message addresses, header logs, TLP prefix logs, and vendor-specific payload registers.
- AER status, mask, and severity fields reuse similar bit positions with different semantic suffixes. Confusing these groups can compile cleanly while changing whether software observes, masks, or classifies an error.
- This chunk starts and ends mid-register. Chunk-local validation must tolerate incomplete `VF10_PCIE_UNCORR_ERR_MASK` and `VF14_DEVICE_CAP` groups.

## Unresolved Cross-Chunk References

- Lines before 44122 contain the beginning of `BIF_CFG_DEV0_EPF0_VF10_PCIE_UNCORR_ERR_MASK` and earlier VF10 PCIe configuration fields, including the preceding uncorrectable-error status block.
- Lines after 46554 contain the remaining `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP` masks and the rest of the VF14 PCIe configuration block.
- The offset values for the registers named here are outside this chunk in `nbio_4_3_0_offset.h`.
- The actual read/write call sites and any higher-level policy decisions using these fields are outside this generated header.
- The generator or source register database that produced the repeated VF blocks is not visible in this chunk, so any apparent omissions or ASIC-specific field choices should be verified against the generated source data rather than inferred from local repetition alone.


### chunk_bcaf83c90c4d_0020 lines 46555-48982

# Chunk Research: chunk_bcaf83c90c4d_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 46555-48982

## Scope

This chunk is a generated AMD NBIO 4.3.0 register bitfield header slice. It contains preprocessor constants only: PCI/NBIO configuration-space register fields are exported as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` macros. There are no C functions, structs, enums, storage definitions, includes, or executable statements in this line range.

The visible range contains 2144 `#define` statements: 1069 shift constants and 1174 mask constants. The mismatch is caused by chunk boundaries and because `_MASK` appears both as a macro suffix and as part of some register/field names such as MSI mask and AER error-mask registers.

The chunk covers three logical regions:

- Tail of `BIF_CFG_DEV0_EPF0_VF14`, beginning inside the `DEVICE_CAP` masks and continuing through PCIe device/link capability, MSI/MSI-X, vendor-specific enhanced capability, Advanced Error Reporting, TLP/header log, and ARI fields.
- Full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, defining the same PCI configuration and PCIe capability layout for virtual function 15 on endpoint function 0.
- Start of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining endpoint function 1 base PCI configuration, PM capability, PCIe device/link, MSI/MSI-X, vendor-specific capability, device serial number, AER, BAR resizing/enhanced BAR controls, power budget, Dynamic Power Allocation, secondary PCIe/link equalization, ACS, PASID, Multicast, and the beginning of LTR capability fields.

## APIs And Exports

The public API is the generated macro namespace consumed by AMDGPU NBIO, SMU, and display/resource code together with companion offset headers. This header supplies bit positions and masks only; register addresses are provided by `nbio_4_3_0_offset.h`.

Important exported surfaces visible here:

- PCI configuration header fields for EPF0 VF15 and EPF1: vendor/device IDs, command/status bits, revision/class codes, cache line/latency/header/BIST fields, BARs 1-6, CardBus CIS pointer, adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI command/status controls: I/O, memory, bus master, special cycle, memory-write-invalidate, VGA palette snoop, parity-error response, SERR enable, fast back-to-back enable, interrupt disable, capability-list status, 66 MHz capable, master data parity error, DEVSEL timing, target abort, master abort, signaled system error, detected parity error, and interrupt status.
- PCIe capability blocks for VF14, VF15, and EPF1: capability-list linkage, PCIe capability version/device-port metadata, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI/MSI-X surfaces: MSI capability header, message control, low/high message address, message data, extended message data, 32-bit and 64-bit mask/pending registers, MSI-X message control, table offset/BIR, and PBA offset/BIR fields.
- PCIe enhanced capabilities: vendor-specific, AER, ARI, and for EPF1 additionally device serial number, BAR capability/control groups, power budget, DPA, secondary PCIe, ACS, PASID, MC, and LTR.
- AER fields: uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header log dwords, and TLP prefix log dwords. Covered uncorrectable conditions include DLP, surprise down, poisoned TLP, flow-control protocol, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic-op egress blocked, TLP-prefix blocked, and poisoned TLP egress blocked.
- EPF1-only security/translation and topology controls: ACS source validation, translation blocking, peer-to-peer request/completion redirect, upstream forwarding, egress control, direct translated P2P, I/O request blocking, memory-target access controls, and unclaimed request redirect; PASID enable and permission controls; multicast group/window/address/receive/block controls.

## Control Flow

There is no executable control flow in this chunk. The generated declaration order is the only local ordering: register comments name a logical register, then field shift macros and mask macros follow.

The hardware workflows implied by the field names are outside this header:

1. PCI enumeration and capability walking use ID, class, BAR, capability pointer, and enhanced-capability `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
2. Driver initialization or virtualization setup can enable command bits, bus mastering, memory space, PCIe error reporting, link settings, MSI/MSI-X delivery, ARI, PASID, ACS, DPA, multicast, LTR, and EPF1 BAR controls by composing these masks with register offsets.
3. Error handling code can read AER status/log fields, mask selected errors, classify severity, and clear or report hardware-owned status according to PCIe semantics implemented elsewhere.
4. Link management code can inspect and program speed, width, ASPM/power-management, retrain, common clock, target link speed, equalization, lane error status, lane equalization presets, and link bandwidth notification fields.
5. Power-management paths can use PM capability/status, power budget, DPA substate power allocation, LTR latency values, OBFF/LTR controls, and emergency power-reduction fields.

Any sequencing, polling, write-one-to-clear behavior, lock handling, or read/modify/write policy is implemented in consumer code and hardware documentation, not in this macro-only header.

## State And Data Semantics

The constants describe packed PCI configuration and PCIe extended-capability register fields. They do not define C-owned mutable state; the state is hardware/configuration-space state selected by the matching offset macros.

Common data patterns visible in this chunk:

- Single-bit controls and status flags use masks such as `0x0001L`, `0x8000L`, `0x00000001L`, and `0x80000000L`.
- Multi-bit packed fields cover payload/read-request sizes, link speed/width, power-management support, exit latency, port number, completion-timeout ranges, OBFF mode, MSI multiple-message capability/enable, table/PBA BIR, AER first-error pointer, ECRC generation/check enable/capable bits, BAR size/supported-size fields, power-budget data scale/type/rail, DPA substate indexes, lane presets, ACS egress vector size, PASID width, MC group/window fields, and LTR latency values/scales.
- Full-register data fields use `0xFFFFFFFFL`, including MSI address/data-related fields, AER header/TLP prefix logs, device serial number dwords, MC address/receive/block bitmaps, and similar payload registers.
- Repetition is central to the generated API: EPF0 VF14 and VF15 expose nearly identical virtual-function PCIe layouts; EPF1 exposes a larger physical-function layout; lane equalization registers repeat for lanes 0 through 15 with the same downstream/upstream preset and hint fields; BAR controls repeat for BAR1 through BAR6.
- Several fields represent write-sensitive or policy-sensitive hardware controls, including `INITIATE_FLR`, `RETRAIN_LINK`, `LINK_DIS`, `ENTER_COMPLIANCE`, MSI/MSI-X enable and mask bits, AER mask/severity fields, ARI enable, ACS redirect/blocking controls, PASID enable, MC enable/block maps, DPA control, and target link speed/equalization fields.

## Dependencies And Integration

This header belongs to `drivers/gpu/drm/amd/include/asic_reg/nbio/` and follows the AMDGPU generated register convention:

- `nbio_4_3_0_offset.h` provides the corresponding register offsets.
- `nbio_4_3_0_sh_mask.h` provides shifts and masks for bitfield composition and extraction.
- Consumer code combines offsets, shifts, and masks through AMDGPU register helpers and direct PCI/NBIO access paths.

Repository-visible include users of `nbio_4_3_0_sh_mask.h` include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`

Display resource files include the matching offset header, so the broader NBIO 4.3.0 register set is also part of display/resource integration even when this specific `_sh_mask` header is not directly included there in the searched C files.

## Risks

- Generated masks are high-impact hardware data: a bad shift or mask compiles cleanly but can program the wrong PCIe/NBIO bit at runtime.
- This chunk starts and ends mid-register context. VF14 `DEVICE_CAP` shift definitions and early masks are before line 46555; EPF1 `PCIE_LTR_CAP` continues after line 48982.
- Repeated VF, PF, BAR, lane, MSI, AER, and enhanced-capability blocks create generator-drift risk. Similar-looking fields should not be assumed interchangeable without checking the matching offset and hardware instance.
- Access semantics are not encoded. AER status bits, PCI status bits, MSI/MSI-X masks, FLR initiation, link retraining, compliance entry, ACS/PASID/ARI controls, and multicast block maps may require specific write/clear ordering.
- Security and isolation fields are present in EPF1 ACS/PASID/ARI/MC blocks. Incorrect programming can affect peer-to-peer routing, I/O blocking, translated requests, PASID-tagged transactions, or multicast filtering.
- Link and power-management fields interact with platform policy and link partner behavior. Incorrect target speed, equalization preset, ASPM, LTR, DPA, or power-budget values can cause link instability, performance loss, power regressions, or device errors.
- Many masks use the `L` suffix, including high-bit and full-width values such as `0x80000000L` and `0xFFFFFFFFL`. Consumers should avoid signed arithmetic assumptions and use the register-helper conventions already used by AMDGPU.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `BIF_CFG_DEV0_EPF0_VF14_DEVICE_CAP`, including the register comment, field shifts, and early masks. This chunk begins at the tail masks for that register.
- Earlier chunks likely define EPF0 VF0 through VF14 setup before this tail section. The final report should reconcile whether VF14 and VF15 are generated as a repeated SR-IOV virtual-function sequence.
- The next chunk contains the rest of `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` after `LTR_MAX_NS_LATENCY_SCALE` and any following EPF1 or later endpoint-function capability definitions.
- Register offsets and address-block base placement are not visible in this chunk; resolve them in `nbio_4_3_0_offset.h`.
- Runtime call sites for each individual macro are outside this range. The visible include sites identify NBIO and SMU consumers, but this chunk alone does not prove which VF/PF capability masks are actively used on each ASIC variant.


### chunk_af024d1a1517_0021 lines 48983-51443

# Chunk Research: chunk_af024d1a1517_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Line range: 48983-51443

## Scope

This chunk is part of a generated AMD NBIO 4.3.0 register field header. It contains C preprocessor constants only: each visible register field is represented as paired `__SHIFT` and `_MASK` macros for extracting, inserting, or testing bitfields in PCIe/NBIO configuration registers. There are no functions, types, storage definitions, inline helpers, includes, or runtime branches in this range.

The chunk spans these visible address blocks and macro families:

- Tail of `BIF_CFG_DEV0_EPF1` PCIe extended-function fields: LTR capability continuation, ARI, SR-IOV, SR-IOV VF BARs, and VF resizable BAR definitions.
- Full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, exposing `BIF_CFG_DEV0_EPF2_*` PCI configuration, PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, and ARI masks.
- Full visible body of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, exposing parallel `BIF_CFG_DEV0_EPF3_*` masks for the same PCIe endpoint-function feature set.
- Start of `addressBlock: nbio_nbif0_rcc_dev0_RCCPORTDEC`, with private/root-complex control macros under `RCC_DEV0_1_*`.
- Start of `addressBlock: nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, with endpoint-side private PCIe controls under `RCC_EP_DEV0_1_*`.

## APIs and Macro Surface

The public surface in this chunk is entirely macro names and numeric constants. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.
- Register names are grouped by comment headers such as `//BIF_CFG_DEV0_EPF2_DEVICE_CAP2`; these comments are the only local structure.

EPF1 visible macros cover:

- `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` latency fields, with max snoop and non-snoop latency value/scale masks.
- `BIF_CFG_DEV0_EPF1_PCIE_ARI_*` enhanced capability, ARI capability, and ARI control.
- `BIF_CFG_DEV0_EPF1_PCIE_SRIOV_*` capability/control/status, VF counts, first VF offset, stride, VF device id, supported/system page size, VF BAR base addresses, and migration state array offset.
- `BIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR*` enhanced capability and repeated VF resizable BAR capability/control fields for BAR1 through BAR6.

EPF2 and EPF3 each define a broad PCIe endpoint-function register-map surface:

- Standard PCI configuration header fields: vendor/device id, command/status, revision/class fields, cache line, latency, header/BIST, BAR1-BAR6, CIS pointer, adapter/subsystem ids, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: vendor capability list, PMI capability, PMI status/control, SBRN, FLADJ, and DBESL/DBESLD.
- PCIe base capability fields: PCIe capability list/capability, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2.
- Interrupt fields: MSI capability/control, message address/data, extended message data, mask and pending registers, plus MSI-X capability/control/table/PBA.
- Vendor-specific PCIe enhanced capability fields: VSEC capability list, VSEC header, and scratch registers.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log words, and four TLP prefix log words.
- Resizable BAR and power features: PCIe BAR enhanced capability, BAR1-BAR6 size capability/control, power budget capability/data select/data, DPA capability/status/control and eight substate power-allocation fields.
- Isolation/translation and function-routing features: ACS capability/control, PASID capability/control, and ARI capability/control.

`RCC_DEV0_1_*` macros expose root-complex/private controls:

- VDM support bits for MCTP, AMPTP, other VDM, and routing checks in RC mode.
- Bus-control bits for PMI IO/MEM/BM blocking, upstream/downstream PMI blocking, root error logging, poisoned completion logging, completion-abort/unsupported-request handling by priority/security class, and private max payload/read request size controls.
- Miscellaneous feature control bits for PFFLR CRS return behavior, ATC/PASID UR handling, ignore-UR options for transaction/page/invalidation requests, MSI/MSI-X pending clear behavior, BME checks, PSN/ECRC behavior, and poisoned-chain checks.
- Link controls for link-down entry/exit and software reset/TLS behavior, common link PME blocking, L1 idle DMA check, and L1 LTR timer.
- Requester ID restore, LTR L-switch latency, memory-hub arbitration, and PCIe margining parameter controls.

`RCC_EP_DEV0_1_*` macros expose endpoint-private controls:

- Scratch register and endpoint PCIe control bits for UR reporting, malformed atomic operations, and LTR-message UR handling.
- Interrupt enable/status fields for correctable, nonfatal, fatal, user-detected, miscellaneous, and power-state-change events.
- RX, bus, and config decode controls, including hidden-register decode enables for Gen2 through Gen5.
- TX LTR policy bits, strap bits for 64-bit addressing and TPH support, F0 DPA capability/latency/control and substate allocation fields, PME service timer, reserved register mask, and the beginning of TX control fields.

## Control Flow

There is no executable control flow in this chunk. All downstream behavior is determined by code elsewhere that includes this header and uses these constants to compose MMIO/config-space read-modify-write operations.

The only "flow" visible in the text is generated register ordering:

1. The chunk continues EPF1 PCIe extended capabilities from a prior chunk.
2. It defines the complete visible EPF2 function block, progressing from PCI config header fields through PM, PCIe capabilities, interrupts, AER, resizable BAR, power, DPA, ACS, PASID, and ARI.
3. It repeats the same pattern for EPF3.
4. It switches from PCI config-space-style endpoint function macros to RCC private root-complex and endpoint control registers.
5. It ends inside the `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` register, after shift macros and before the matching masks.

## State and Data Model

This chunk defines no C variables and owns no runtime state. The state it describes is hardware state encoded in register fields:

- Capability state: PCIe/PM/MSI/MSI-X/AER/DPA/ACS/PASID/ARI capability presence, versions, next pointers, supported widths/speeds/sizes, and feature support bits.
- Control state: enable bits for memory/bus mastering, error reporting, FLR, LTR, ARI, atomic operations, ID-based ordering, MSI/MSI-X, DPA substates, ACS routing/blocking, PASID, and RCC private policy.
- Status state: PCI status/error bits, PCIe link status, device status, AER status bits, MSI pending bits, DPA status, and endpoint interrupt status.
- Address/data state: BAR values, ROM base, MSI addresses/data, MSI-X table/PBA locations, TLP header/prefix logs, SR-IOV VF base addresses, and requester-id restoration fields.

Consumers must treat masks as hardware contract values. The macros do not enforce access width, read/write permissions, write-one-to-clear semantics, reserved-bit preservation, or ordering requirements.

## Dependencies and Integration Points

This header depends on the C preprocessor and on external code to supply register addresses, accessors, and value composition helpers. The corresponding address constants are likely in the paired NBIO register offset header for the same ASIC family, while these macros supply only bit positions and masks.

The macro names are part of the AMDGPU/NBIO generated register namespace. They are expected to integrate with AMDGPU code that:

- Includes ASIC register headers selected for NBIO 4.3.0.
- Reads or writes PCIe configuration, SR-IOV, AER, DPA, ACS, PASID, ARI, and RCC private registers.
- Uses standard bitfield idioms such as `(value & MASK) >> SHIFT` or helper macros that combine masks/shifts.

There are no local include guards visible in this chunk, no local conditional compilation, and no direct dependency declarations.

## Risks and Edge Cases

- Boundary truncation: the first visible lines are `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` field macros without the opening register comment in this chunk. The report for the previous chunk must cover the start of that register.
- Boundary truncation: the last visible register, `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`, includes only `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and `TX_F0_TPH_DIS` shift macros. Its masks and additional fields begin after line 51443 and must be merged from the next chunk.
- Generated-name fragility: macro consumers rely on exact register and field names. Any manual rename, typo, or duplicate-generation issue would break compile-time references silently until a use site is compiled.
- Mask/shift pairing risk: many fields have similar names across EPF1, EPF2, and EPF3. Using an EPF2 mask with an EPF3 register, or a PF/VF BAR macro with the wrong register family, would compile but access the wrong field contract.
- Access semantics are not encoded. AER status, PCI status, MSI pending, interrupt status, FLR, link retrain, and error-log fields may have write-one-to-clear, latch, or hardware side-effect behavior that cannot be inferred from this header alone.
- Reserved and full-width fields are exposed as masks such as `0xFFFFFFFFL` or `0xFFFFL`. Callers must preserve reserved bits according to the hardware spec and paired access logic.
- Some masks use signed `long` suffix constants (`L`) with high bits set, for example `0x80000000L` and `0xFFFFFFFFL`. Kernel code generally handles this, but consumers should avoid narrowing or signed comparisons that reinterpret these masks incorrectly.
- The repeated EPF2/EPF3 blocks are nearly parallel. Copy-paste updates in downstream code can accidentally configure only one function or can duplicate EPF2 constants where EPF3 constants are required.

## Unresolved Cross-Chunk References

- The opening EPF1 LTR capability context starts before line 48983. Earlier chunks should identify the register comment/address context and any fields preceding `LTR_MAX_S_LATENCY_VALUE`.
- EPF1 base PCI/PCIe capability definitions before the LTR/ARI/SR-IOV tail are outside this chunk.
- The full ASIC register address definitions corresponding to these shift/mask macros are outside this file range and likely live in a paired `*_d.h` or register offset header.
- The end of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` and subsequent RCC endpoint registers continue after line 51443. At minimum, the next chunk supplies `TX_F1_TPH_DIS`, `TX_F2_TPH_DIS`, and all visible masks for `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and TPH-disable fields.
- Runtime meaning for RCC private fields such as hidden-register decode, link-down TLS resets, margining controls, and error logging must be resolved from adjacent chunks, hardware documentation, or AMDGPU access code using these macros.


### chunk_ddead815a6a1_0022 lines 51444-54410

# Chunk Research: chunk_ddead815a6a1_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 51444-54410

## Scope And Purpose

This chunk is part of the generated AMD NBIO 4.3.0 shift/mask header. It exports C preprocessor constants for NBIO/RCC PCIe register bitfields and for a large generic PCIe MSI-X table. There are no functions, types, variables, branches, loops, or executable statements in this range.

The public API is macro-only:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position of a hardware field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for that same field.
- Comment lines such as `//RCC_DWN_DEV0_1_DN_PCIE_CNTL` and `// addressBlock: ...` group generated macros by register or address block.

The requested range is not aligned to full register groups. It starts inside `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`, after the register comment and the first three shift macros, and ends at the `//PCIEMSIX_VECT232_CONTROL` comment before the corresponding control field macros.

## Register Family Map

- Lines 51444-51450: tail of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`. This visible tail includes shifts for `TX_F1_TPH_DIS` and `TX_F2_TPH_DIS`, plus masks for `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and function TPH-disable bits `TX_F0_TPH_DIS` through `TX_F2_TPH_DIS`.
- Lines 51451-51508: endpoint-side `RCC_EP_DEV0_1` PCIe controls. These define requester ID fields, AER/error-reporting controls, receive error-ignore and timeout controls, TPH disable, and link speed strap fields for Gen2 through Gen5.
- Lines 51511-51561: `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC` downstream decode/control registers. These cover reserved and scratch full-register fields, downstream PCIe control, extended-tag override, FLR extend mode, bus control, config decode to hidden Gen-specific registers, function strap fields, miscellaneous strap fields, and master completion timeout strap enable.
- Lines 51564-51610: `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC` downstream port PCIe registers. These define error control/status-clear fields, receive error/timeout policy fields, link speed straps, link-control notification disables, multifunction strap, and a full 32-bit LTR message-info register from the endpoint.
- Lines 51617-54399: complete MSI-X table field definitions for `PCIEMSIX_VECT0` through `PCIEMSIX_VECT231`. Each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` registers with repeated field layouts.
- Lines 54401-54410: partial `PCIEMSIX_VECT232` definitions. `ADDR_LO`, `ADDR_HI`, and `MSG_DATA` fields are complete; the range ends on the `CONTROL` register comment before `MASK_BIT` shift/mask definitions.

## API Surface

The RCC endpoint and downstream macros expose bit encodings for PCIe policy and status controls:

- `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`: requester transaction attributes such as SNR/RO override and per-function TPH disable bits.
- `RCC_EP_DEV0_1_EP_PCIE_TX_REQUESTER_ID`: function, device, and bus portions of the PCIe requester ID.
- `RCC_EP_DEV0_1_EP_PCIE_ERR_CNTL`: endpoint error-reporting disable, AER header-log timeout, immediate error message sending, poisoned advisory nonfatal strap, and AER header-log timer-expired bits for functions 0-7.
- `RCC_EP_DEV0_1_EP_PCIE_RX_CNTL`: receive-side policy bits for ignoring max-payload, traffic-class, prefix, invalid PASID, non-PASID unsupported-request, and completion-timeout errors, plus receive TPH disable.
- `RCC_EP_DEV0_1_EP_PCIE_LC_SPEED_CNTL` and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL`: link speed enable straps for PCIe Gen2, Gen3, Gen4, and Gen5.
- `RCC_DWN_DEV0_1_DN_PCIE_CNTL`, `CONFIG_CNTL`, `RX_CNTL2`, `BUS_CNTL`, and `CFG_CNTL`: downstream write locking, unsupported-request reporting, LTR unsupported-request handling, extended tag override, FLR extension mode, PMI/CPL timeout behavior, and decode enables for hidden Gen2-Gen5 registers.
- `RCC_DWN_DEV0_1_DN_PCIE_STRAP_F0`, `STRAP_MISC`, and `STRAP_MISC2`: downstream function enable, memory-controller enable, MSI multi-message capability, clock power management, 64-bit master address support, and master completion timeout strap.
- `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL`: downstream port error-reporting disable, AER timeout/timer status, immediate error messages, and clear fields for received correctable, nonfatal, and fatal errors.
- `RCC_DWNP_DEV0_1_PCIE_RX_CNTL` and `LC_CNTL2`: downstream port receive error-ignore/timeout/FLR policy and link bandwidth or data-link state notification disables.
- `RCC_DWNP_DEV0_1_PCIEP_STRAP_MISC` and `LTR_MSG_INFO_FROM_EP`: multifunction enable strap and a full-width LTR message information field.

The MSI-X table macros expose a repeated four-register per-vector layout:

- `PCIEMSIX_VECT<n>_ADDR_LO__MSG_ADDR_LO`: low 32 bits of the MSI-X message address, with shift `0x2` and mask `0xFFFFFFFC`, preserving the architectural low alignment bits.
- `PCIEMSIX_VECT<n>_ADDR_HI__MSG_ADDR_HI`: high 32 bits of the message address, full-width mask `0xFFFFFFFF`.
- `PCIEMSIX_VECT<n>_MSG_DATA__MSG_DATA`: MSI-X message data, full-width mask `0xFFFFFFFF`.
- `PCIEMSIX_VECT<n>_CONTROL__MASK_BIT`: vector mask bit at bit 0 for complete vectors 0-231.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is generated source order:

1. Finish endpoint transmit-control field definitions that began before line 51444.
2. Define endpoint PCIe requester ID, error, receive, and speed-control fields.
3. Define downstream decode/control fields in the `rcc_dwn_dev0` address block.
4. Define downstream port control/status fields in the `rcc_dwnp_dev0` address block.
5. Emit a mechanically repeated MSI-X table layout from vector 0 through the start of vector 232.

Runtime control flow lives in driver code that includes this header and combines these field macros with register offsets and AMDGPU register-access helpers. This header does not specify read/modify/write ordering, polling, interrupt masking sequences, or clear-bit protocols.

## State And Data Model

This range contains compile-time constants only, but those constants describe hardware state fields:

- PCIe endpoint transmit state: relaxed ordering/no-snoop override policy and per-function TPH disable state.
- PCIe requester identity state: bus/device/function encoding for generated requester IDs.
- PCIe error policy and status state: error reporting disables, AER header-log timeouts, AER timer-expired status per function, immediate error-message control, and received-error clear bits.
- Receive-path error policy: whether hardware ignores specific malformed or unsupported TLP conditions, completion timeouts, PASID errors, prefix errors, and RCB/FLR timeout behavior.
- Link capability/notification state: Gen2-Gen5 speed straps and notification-disable fields.
- Downstream decode/configuration state: hidden register decode gates, FLR extension mode, extended tag override, strap-controlled function/MSI/clock/64-bit-address capability, and LTR message handling.
- MSI-X table state: per-vector message address, message data, and mask bit for vectors 0-231, plus partial vector 232 fields.

Most masks are 32-bit `L`-suffixed integer literals. Full-register payload fields use `0xFFFFFFFFL`; these are intentional field definitions, not absent masks.

## Dependencies And Integration Points

- The direct language dependency is the C preprocessor. Consumers include this header to compile field positions and masks into register access code.
- This file is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which maps these field names to register offsets and base indices. In the companion offset header, the visible RCC endpoint/downstream registers are base index 5, `regRCC_EP_DEV0_1_EP_PCIE_TX_CNTL` is `0xc45f`, `regRCC_DWNP_DEV0_1_PCIE_ERR_CNTL` is `0xc475`, and the MSI-X table begins at `regPCIEMSIX_VECT0_ADDR_LO` `0x1c000`.
- The companion offset header shows `regPCIEMSIX_VECT232_CONTROL` at `0x1c3a3`, also base index 5. The missing field macros for that control register are immediately after this chunk.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes both `nbio_4_3_0_offset.h` and `nbio_4_3_0_sh_mask.h`, making it the visible direct AMDGPU NBIO 4.3 consumer.
- Display resource files `dcn32_resource.c` and `dcn321_resource.c` include the NBIO 4.3 offset header, so address definitions may be shared outside `amdgpu/nbio_v4_3.c`; this chunk's shift/mask macros are directly included by the NBIO implementation file found in the visible search.
- Linux PCI/MSI-X core and AMDGPU interrupt setup own higher-level MSI/MSI-X enablement and restore sequencing. This header only exposes the hardware table field layout.

## Risks

- Boundary truncation: the `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` register is incomplete in this chunk because `TX_SNR_OVERRIDE__SHIFT`, `TX_RO_OVERRIDE__SHIFT`, and `TX_F0_TPH_DIS__SHIFT` appear before line 51444.
- Boundary truncation: `PCIEMSIX_VECT232_CONTROL` is incomplete because only the comment is inside this range; `MASK_BIT__SHIFT` and `MASK_BIT_MASK` follow after line 54410.
- Generated-data drift: a wrong mask or shift will compile cleanly but can silently corrupt PCIe/NBIO register programming.
- Offset coupling risk: these macros do not include register addresses. Pairing them with the wrong `reg...` macro, base index, or ASIC-generation offset header can target the wrong register even when the field mask is correct.
- Error-clear side effects are not represented in macro names beyond `_CLR`. Fields such as `ERR_CORR_RCVD_CLR`, `NONFATAL_ERR_RCVD_CLR`, and `FATAL_ERR_RCVD_CLR` likely require write-one-to-clear or similarly constrained access semantics from hardware documentation or driver code.
- Strap fields and hidden-register decode gates can affect PCIe capability exposure and register accessibility. Incorrect writes may alter advertised link speeds, MSI capability, function enablement, or access to Gen-specific hidden registers.
- MSI-X table fields are sensitive interrupt-delivery state. Corrupting address, data, or mask bits can misroute interrupts, mask a vector unexpectedly, or expose virtualization/resume issues.
- The repeated MSI-X block is highly regular. Manual edits are risky because vector suffixes, offsets, and field masks can be visually indistinguishable across hundreds of vectors.

## Unresolved Cross-Chunk References

- The beginning of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` is in the previous chunk, including the register comment and three missing shift definitions.
- `PCIEMSIX_VECT232_CONTROL__MASK_BIT__SHIFT` and `PCIEMSIX_VECT232_CONTROL__MASK_BIT_MASK` are in the next chunk, as are later MSI-X vectors.
- The file-level include guard, generation provenance, license header, earlier NBIO register families, and later register families are outside this requested range.
- Actual call sites, register write ordering, polling loops, interrupt enablement, MSI-X restore behavior, and PCIe error handling are implemented outside this header.
- Hardware access types, reset values, reserved-bit rules, and write-one-to-clear semantics are not encoded in this `*_sh_mask.h` chunk and must be resolved from the register database, hardware documentation, or consuming driver code.


### chunk_cb3b90fc44fe_0023 lines 54411-56956

# Chunk Research: chunk_cb3b90fc44fe_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 54411-56956

## Scope

This chunk is a generated AMD NBIO 4.3.0 register shift/mask header slice. It contains C preprocessor constants and register/address-block comments only. There are no functions, structs, variables, runtime statements, branches, loops, or conditional compilation blocks in this range.

The range starts in the middle of the PCIe MSI-X vector table at the `PCIEMSIX_VECT232_CONTROL` mask bit, then covers MSI-X vectors 233-255, PBA registers 0-7, the `nbio_nbif0_rcc_strap_rcc_strap_internal` strap block, the `nbio_nbif0_bif_rst_bif_rst_regblk` reset/interrupt/D-state block, most of the `nbio_nbif0_bif_misc_bif_misc_regblk` control/status block, and ends at the first shift field of `BIF_ATOMIC_ERR_LOG_DEV0_F3`.

## APIs And Data Defined

The public surface in this chunk is 2,131 `#define` constants spanning 244 visible register names. Each macro name encodes a register, field, and whether the literal is a bit shift or mask:

- `_SHIFT` constants provide the starting bit position for a hardware register field.
- `_MASK` constants provide the corresponding bit mask as an `L`-suffixed hexadecimal literal.
- Full 32-bit fields use masks such as `0xFFFFFFFFL`; packed byte lanes use masks such as `0x000000FFL`, `0x0000FF00L`, `0x00FF0000L`, and `0xFF000000L`; high flags use masks such as `0x80000000L`.

Major groups in this chunk:

- `PCIEMSIX_VECT232_CONTROL` and `PCIEMSIX_VECT233_*` through `PCIEMSIX_VECT255_*`: MSI-X table entry field definitions. Each complete vector has low message address bits (`MSG_ADDR_LO` at shift 2, mask `0xFFFFFFFCL`), high message address, message data, and a one-bit mask control. Vector 232 is only represented by the control mask bit because the range begins mid-vector.
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`: 32-bit pending-bit array lanes for MSI-X vectors.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `RCC_STRAP1_RCC_DEV0_PORT_STRAP14`: downstream/device-0 port strap fields for device IDs, subsystem IDs, ARI/ACS/AER, completion abort reporting, interrupt pin, E2E prefix handling, max payload/link width, DSN/ECRC/extended tags, virtual channel support, received error logging, Gen2/Gen3/Gen4/Gen5 compliance and enablement, latency/ASPM attributes, LTR, MSI, reset behavior, OBFF, lane equalization presets, power management support, atomic capability, power budget data, ACS peer-to-peer policy, 10-bit tags, TPH, target link speed, BAR numbering, ATRS, PASID capability, ATS range, ACPI power state, serial number, DOE support, and miscellaneous no-ops/comment-only register slots for dev1/dev2 port straps.
- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`: BIF-wide straps for Gen3/Gen4/Gen5 disable/kill controls, ROM validation, VGA and BIOS ROM pins, memory aperture sizing, PX capability, MSI payload behavior, error ignore policies, PME compliance, quick simulation, link-down reset, ROM strap validity, margining and DLF controls, SWUS aperture attributes, AP enablement, indirect-access disable bits, DMA-drop-on-linkdown policy, ACS hide behavior, power-gating firmware interlock, LTR/ASPM policy, GFXAZ power-state interlock, power-brake deglitching, VLINK timers, SMN error status/data policy, emergency power reduction, and PHY 16GT/32GT enables.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, `RCC_DEV0_EPF2_STRAP*`, and `RCC_DEV0_EPF3_STRAP*`: endpoint/function strap fields for device and revision IDs, function enable, D1/D2 support, SR-IOV VF IDs/page sizes/total VFs/mapping mode, 64-bit BAR disable, resize BAR, PASID width and permissions, MSI/MSI-X capabilities, ARI/AER/ACS/ATS/DPA/VC/FLR/PME/DOE enables, subsystem/vendor/class codes, power enable, clock PM, RTR timing, ATS invalidate queue depth, doorbell/ROM/IO/memory/register aperture sizes, VGA disable, page request capability, VF register protection, GPUIOV VSEC revision, aux current/power, and aperture enable flags. Comment-only placeholders for many EPF4-EPF7 and dev1/dev2 EPF strap registers are present without macros in this chunk.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, and `BIF_GFX_DRV_VPU_RST`: reset field definitions for DSPT/EP config and private resets, sticky reset variants, SDP port resets, strap reset/reload, core resets, S5 resets, and driver-mode PF/VF resets.
- `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, and `BIF_RST_MISC_CTRL3`: reset behavior controls/status for error status retention, driver reset mode/config masks, reset bit auto-clear, link reset grace modes/timeouts/timer selectors, SR-IOV VF save policy, dummy DMA response behavior, link-reset transaction-idle status, PME turnoff timeout/mode, and strap reload delays.
- `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF3_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, and `DEV0_PF0_D3HOTD0_RST_CTRL` through `DEV0_PF3_D3HOTD0_RST_CTRL`: per-PF reset controls for FLR and D3hot-to-D0 events, including PF/VF config/private/sticky enables, soft-PF variants, FLR-twice and grace controls, dummy response status fields, and PF reset trigger bits.
- `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, and `BIF_PF_DSTATE_INTR_STS/MASK`: reset, FLR, D3hot-to-D0, PME turnoff, port D-state, and per-PF D-state interrupt status/mask fields.
- `BIF_DEV0_PF0_DSTATE_VALUE` through `BIF_DEV0_PF3_DSTATE_VALUE` and `BIF_PORT0_DSTATE_VALUE`: target, acknowledgement, and D3-to-D0 reset-needed fields for PF and port D-state tracking.
- Miscellaneous BIF/NBIF controls: `REGS_ROM_OFFSET_CTRL`, `NBIF_STRAP_BIOS_CNTL`, `MISC_SCRATCH`, `INTR_LINE_POLARITY`, `INTR_LINE_ENABLE`, `OUTSTANDING_VC_ALLOC`, `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, `BIFC_LC_TIMER_CTRL`, `BIFC_HSTARB_CNTL`, `BIFC_GSI_CNTL`, `BIFC_PCIEFUNC_CNTL`, `BIFC_PASID_CHECK_DIS`, `BIFC_SDP_CNTL_0/1/2`, `BIFC_PASID_STS`, `BIFC_ATHUB_ACT_CNTL`, `NBIF_REGIF_ERRSET_CTRL`, `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_STRAP_WRITE_CTRL`, `NBIF_INTX_DSTATE_MISC_CNTL`, `NBIF_PENDING_MISC_CNTL`, `BIF_GMI_WRR_WEIGHT*`, and `NBIF_PWRBRK_REQUEST`.
- Error and performance registers: `BIFC_BME_ERR_LOG_LB`, `BIFC_RCCBIH_BME_ERR_LOG0`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1` through `BIFC_DMA_ATTR_OVERRIDE_DEV0_F6_F7`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `BME_DUMMY_CNTL_0`, `BIFC_PERF_CNTL_0/1`, the low 32-bit MMIO/DMA read/write performance counters, `SMN_MST_*` zero-byte and error-response controls, `BIF_SELFRING_*`, and `BIF_ATOMIC_ERR_LOG_DEV0_F0` through the first field of `BIF_ATOMIC_ERR_LOG_DEV0_F3`.

## Control Flow

There is no executable control flow in this header range. The only organization is textual: address-block comments introduce register regions, register comments introduce a register name, and following `#define` lines enumerate field shifts and masks.

The implied external control flow is in AMDGPU/NBIO code that includes this generated header alongside the matching offset header, reads or writes a 32-bit NBIO register, and uses these constants to pack or extract fields. Sequencing for straps, resets, FLR handling, D-state transitions, MSI-X programming, interrupt masking, polling, and error clearing is not present in this chunk.

## State And Data Effects

This chunk allocates no storage and directly mutates no software or hardware state. The macros describe hardware-visible state that runtime consumers may read or program elsewhere:

- MSI-X table and pending state: vector address/data/control fields and pending-bit array words.
- Strap-derived configuration state: PCIe IDs, capabilities, BAR/aperture sizing, SR-IOV/PASID/ATS/ACS/AER/MSI/MSI-X support, link speed/equalization, power management, error policy, and reset policy.
- Reset and interrupt state: hard/self/driver/FLR/D3hot-to-D0 reset enables, reset status, per-PF reset triggers, reset interrupt masks/status, D-state target/acknowledgement fields, and PME/port-D-state notifications.
- BIF/NBIF control state: ROM offset and BIOS strap overrides, interrupt line configuration, outstanding VC allocation, DMA/GMI/GSI/HST arbitration and ordering policy, BME error logs, DMA attribute overrides, PASID checking/status, SDP disconnect hysteresis, power-gating controls, SMN zero-byte/error-response behavior, self-ring vector routing, INTx/D-state checks, pending-check disables, WRR weights, and power-brake request.
- Error/performance diagnostics: atomic request error logs and clear bits, BME-low log/clear bits, performance event selectors/enables/resets, and low 32-bit read/write counters.

Any side effects happen only when consumers use these constants in register operations. For example, fields named `CLEAR_*`, `*_RST`, `*_MASK`, or `*_REQUEST` likely represent write-sensitive hardware controls, but this header only defines their bit positions and masks.

## Dependencies

This chunk depends on generated naming and value consistency across the NBIO 4.3.0 register headers:

- The companion offset/address header, expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, supplies register addresses or indices. This `_sh_mask` file supplies only shifts and masks.
- AMDGPU register helper macros are expected to combine offset constants with these `_SHIFT` and `_MASK` constants when doing read-modify-write operations.
- Address-block comments such as `nbio_nbif0_rcc_strap_rcc_strap_internal`, `nbio_nbif0_bif_rst_bif_rst_regblk`, and `nbio_nbif0_bif_misc_bif_misc_regblk` imply hardware register regions, but their base addresses and access method are outside this chunk.
- Field semantics are tied to external hardware/interface contracts: PCIe MSI-X, PCIe straps and capabilities, SR-IOV, ATS/PASID/ACS/AER, FLR, D-states, PME, NBIF power gating, SMN transactions, GMI/GSI/SDP arbitration, BME, atomic operations, and performance counters.

No local include directives or helper definitions are visible in this slice.

## Risks And Invariants

- The range starts mid-register. `PCIEMSIX_VECT232_CONTROL__MASK_BIT__SHIFT` and `_MASK` are visible, but the `PCIEMSIX_VECT232_ADDR_LO`, `ADDR_HI`, and `MSG_DATA` definitions are before this chunk.
- The range ends mid-register. Only `BIF_ATOMIC_ERR_LOG_DEV0_F3__UR_ATOMIC_OPCODE_DEV0_F3__SHIFT` is visible; the remaining F3 fields, masks, and following atomic/PASID error log definitions continue after the chunk.
- Shift/mask pairs must remain aligned. A wrong shift can compile cleanly while packing the correct mask at the wrong bit position, and a wrong mask can silently corrupt unrelated hardware fields during read-modify-write.
- Many register families are repeated across vectors, PFs, EPFs, VCs, and function numbers. Copy-generation or consumer typo errors are plausible because names differ mostly by small numeric suffixes such as `VECT233` vs `VECT255`, `PF0` vs `PF3`, `F0_F1` vs `F6_F7`, or `ENTRY0` vs `ENTRY7`.
- Some macro names legitimately contain repeated semantic words, such as `BIF_INST_RESET_INTR_MASK__EP0_LINK_RESET_INTR_MASK_MASK` and `NBIF_PG_MISC_CTRL__NBIF_PG_PCIE_NBIF_LD_MASK_MASK`, where the hardware field name itself ends in `MASK`. Scripts should parse from the final `__SHIFT` or `__MASK` suffix rather than assuming there is only one `MASK` token.
- High-bit masks and full-register masks such as `0x80000000L` and `0xFFFFFFFFL` should be treated by consumers as unsigned 32-bit bit patterns. Signed arithmetic or width assumptions around `long` literals would be risky.
- Strap and reset fields are hardware contract values. Manual edits to literal values, suffixes, or generated naming can change PCIe capability exposure, reset behavior, interrupt delivery, or error handling without producing C compiler errors.
- Comment-only register names for many dev1/dev2 port straps and EPF strap placeholders expose gaps in this generated range. Consumers must not assume every commented register has corresponding field macros in this slice.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the rest of `PCIEMSIX_VECT232_*` and the earlier MSI-X vector definitions.
- Later chunk context is needed for the rest of `BIF_ATOMIC_ERR_LOG_DEV0_F3`, later atomic error logs, DMA/PASID error log/clear registers, and the remaining NBIO 4.3.0 mask definitions.
- The matching offset/index constants are outside this chunk, so exact register addresses, block base offsets, and any indirect access selectors are unresolved here.
- Runtime users of these macros are not visible in this generated header slice. Locking, read-modify-write helpers, reset sequencing, interrupt acknowledgement, polling, hardware workarounds, and ASIC-specific policy must be resolved in consumer source files.


### chunk_7a24c79111ee_0024 lines 56957-59434

# Chunk Research: chunk_7a24c79111ee_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 56957-59434

## Scope

This chunk is a middle slice of AMD NBIO 4.3.0 generated register bitfield definitions. It contains C preprocessor constants for register field shifts and masks, not executable code. The range begins inside the `BIF_ATOMIC_ERR_LOG_DEV0_F3` field list and ends inside the `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` field list, so it is not a syntactically or semantically complete header section by itself.

The visible range contains 2,135 `#define` lines. Most macros follow the generated contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low-bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.
- Comment lines name logical registers or address blocks, for example `//BIFL_RAS_CENTRAL_CNTL` and `// addressBlock: nbio_nbif0_bif_bx_SYSDEC`.

## APIs And Data Defined

The exported API is the macro namespace consumed by AMDGPU NBIO and PCIe register access code. The macros are compile-time constants and are usually paired with address/register-offset definitions from neighboring generated headers.

Major visible register families:

- BIF atomic, DMA, PASID, and BME error logging: `BIF_ATOMIC_ERR_LOG_DEV0_F3`, `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, `BIF_PASID_ERR_CLR`, and later PF-scoped `BIF_BX_PF1_BIF_BME_STATUS` and `BIF_BX_PF1_BIF_ATOMIC_ERR_LOG`.
- NBIF virtual-wire and timeout controls: `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, `NBIF_SDP_VWR_*`, `NBIF_SHUB_TODET_*`, and sync-flood enable/status fields.
- NBIF clock, deep-sleep, master, credit, and performance controls: `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1/2`, `BIFC_*_POOLCRED_ALLOC`, `DISCON_HYSTERESIS_HEAD_CTRL`, `BIFC_EARLY_WAKEUP_CNTL`, and high 16-bit performance counter fields.
- BIFL RAS control/status: central RAS control/status, four leaf control registers, four leaf status registers, IOHUB interrupt control, and virtual-wire interrupt trigger fields.
- RCC downstream/downstream-port/endpoint/device PCIe controls: `RCC_DWN_DEV0_2_*`, `RCC_DWNP_DEV0_2_*`, `RCC_EP_DEV0_2_*`, and `RCC_DEV0_*` registers for error handling, RX/TX behavior, DPA, LTR, VDM, PCIe margining, GPUIOV, host VM, peer ranges, bus/device-function lists, link control, requester ID restore, and arbitration.
- BIF BX system and decode registers: PCIE index/data windows, BIOS/SBIOS/driver/firmware scratch registers, MMIO CAM address/remap entries, bus control, reset, interrupt, clock request pad, feature control, doorbell, frame-buffer enable, pending transaction, memory type, and graphics address LUT controls.
- SR-IOV-like per-VF control/status bitmaps: `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, and matching status registers for VF0 through VF30.
- PF1 doorbell and HDP coherency controls: doorbell self-ring GPA aperture base/low/control, HDP flush/invalidate controls, and GPU HDP flush request/done bitmaps for CP, SDMA, and reserved engines.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow appears only in consuming driver code that includes this header, computes register values with these macros, then reads or writes hardware registers through AMDGPU register access helpers.

The implicit data flow pattern is:

1. Driver code reads a 32-bit register or prepares a 32-bit value.
2. A field value is positioned using the corresponding `__SHIFT`.
3. The result is constrained or extracted with the corresponding `_MASK`.
4. The final value is written to NBIO/BIF/RCC hardware, or a register value is decoded into status/error state.

Several register groups encode clear/status or request/done flows even though no code is present. Examples include PASID clear bits, atomic error clear bits, RAS interrupt clear/disable/status bits, doorbell interrupt clear/status bits, and `BIF_BX_PF1_GPU_HDP_FLUSH_REQ` paired with `BIF_BX_PF1_GPU_HDP_FLUSH_DONE`.

## State

The macros themselves do not allocate storage or mutate software state. They describe hardware state and control surfaces:

- Error state: unsupported atomic operations, DMA/MP4 errors, PASID errors, poisoned/completion/UR/timeout-related PCIe errors, RAS event detection, and interrupt status.
- Power/link state: LCLK clock gating and deep-sleep enables, early wakeup, link down entry/exit, LTR switch latency, DPA power allocation, BACO request disables, S5 memory power control, and pad controls.
- Addressing and virtualization state: config aperture size/base, XDMA bounds, GPUIOV regions, host VM enable, console IOV VF offsets/stride, peer register ranges, peer FB offsets, bus/device/function lists, VF register-write/doorbell/FB enable and status bitmaps.
- Data-path and ordering state: pool credit allocation by virtual channel, BIF bus coherency/flush behavior, HDP atomic outstanding limits, request/cpl endpoint disables, MSI/MSI-X pending behavior, requester ID fields, and memory/doorbell transaction checks.
- Interrupt state: IH dummy read behavior, generated IH interrupt enable, RAS interrupt vector selection, doorbell/RAS/timeout interrupt enable/disable/clear/status controls, and MP1 interrupt control.

## Dependencies

Visible dependencies are preprocessor-level only:

- Consumers must include this generated header where register field names are required.
- Register addresses are not defined in this slice; these shift/mask macros depend on separate offset/address definitions elsewhere in the same generated ASIC register set.
- Field-update helpers in AMDGPU commonly require both the mask and shift constants to build or decode register values. This chunk provides the bit layout but not the helper macros or MMIO accessors.
- The definitions assume 32-bit register fields, with masks represented as `L`-suffixed integer constants. Multi-register values are represented by separate high/low registers rather than wider C types.

## Risks And Invariants

- The chunk starts after the `//BIF_ATOMIC_ERR_LOG_DEV0_F3` marker and omits the final mask for `CLEAR_UR_ATOMIC_NR_DEV0_F3`, which is likely in a neighboring line/chunk. Consumers need the complete register field set from the full header.
- The chunk ends after `BIF_BX_PF1_GPU_HDP_FLUSH_DONE__RSVD_ENG1_MASK`; the remaining reserved-engine masks continue in the next lines, so this output must not be treated as a complete register description.
- Macro spelling is part of the ABI between generated headers and driver code. Renaming a register or field macro can break builds even if the numeric value is unchanged.
- Mask/shift pairs must remain aligned. A wrong shift with a correct mask, or vice versa, silently targets the wrong hardware bits.
- Several fields are write-one-clear or enable/disable/status-style controls. Misuse by consumers can clear error evidence, suppress RAS/PCIe interrupts, disable VF access, or leave HDP flush handshakes incomplete.
- Per-VF bitmaps expose VF0 through VF30 with bit positions 0 through 30. There is no VF31 enable bit in the visible `VF_REGWR_EN` and related groups; bit 31 is used for another semantic in `VF_DOORBELL_EN` (`VF_DOORBELL_RD_LOG_DIS`). Consumers must not extrapolate a uniform 32-VF bitmap without checking the register definition.
- Address aperture, peer range, requester ID, LUT, and doorbell GPA fields are security-sensitive because they influence host/GPU address translation and virtualization boundaries.
- The generated file has no local validation. Numeric correctness depends on the upstream register database/generator and on matching this `nbio_4_3_0` header with the correct ASIC generation.

## Unresolved Cross-Chunk References

- The beginning of `BIF_ATOMIC_ERR_LOG_DEV0_F3` and the previous `DEV0_F2` atomic error block are outside the requested range.
- The end of `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` is outside the requested range; masks after `RSVD_ENG1` are not visible here.
- Register offset definitions, base addresses, and any `mm*`/`ix*` register names that pair with these masks are outside this chunk.
- Consuming AMDGPU code that reads or writes these fields is outside this header slice, so exact runtime call paths cannot be proven from this chunk alone.
- The generator or source register database for `nbio_4_3_0_sh_mask.h` is not visible here; manual derivation of reserved fields, access permissions, reset values, and write-one-clear behavior remains unresolved.


### chunk_ff7e6cb18017_0025 lines 59435-61898

# Chunk Research: chunk_ff7e6cb18017_0025

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 59435-61898

## Scope

This chunk is a middle slice of a generated AMD NBIO 4.3.0 register shift/mask header. It contains preprocessor constants only: no functions, structs, includes, storage, or executable branches. The visible API is the set of `#define` names that encode register field bit positions (`__SHIFT`) and masks (`_MASK`) for BIF PF1, RCC strap, GDC/SION, S2A doorbell, GDC RAS/reset/misc, SHUB, and the beginning of a PCIe PSWUS configuration-space block.

The chunk contains 2,128 `#define` lines: 1,063 shift constants and 1,065 mask constants. The slight mismatch is because the requested range starts inside the mask half of `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` and ends inside the mask half of `PSWUSCFG0_1_DEVICE_CAP2`.

## APIs And Register Surface

The macros are compile-time hardware ABI constants. AMDGPU code normally combines these `_MASK` and `__SHIFT` values with register address macros from a companion offset header, then uses register read/modify/write helpers or bitfield extraction helpers to program hardware fields.

Visible register families:

- `BIF_BX_PF1_*`: tail masks for `GPU_HDP_FLUSH_DONE`, transaction-pending bits, GFX address LUT bypass, transmit/receive mailbox data words, mailbox control/interrupt enables, and VM/HV mailbox valid/ack/data fields.
- `RCC_STRAP2_RCC_BIF_STRAP*`: BIF-level strap fields for PCIe generation disable/kill, ROM validation, VGA/BIOS ROM pins, PME and error handling, SWUS aperture options, hardware/software revision low bits, link reset behavior, DLF/PHY/margining, AP enable, ASPM, SR-IOV, VF, ATS, FLR, relaxed ordering, ECRC, and clock/power-management feature straps.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`: port-level PCIe strap fields, including link speed, lane width, hotplug/surprise-down, ASPM/L1/LTR/L1 PM substate support, completion timeout, ACS, PTM, DPC, AER, ARI, atomic operation, OBFF, and retimer/link-tuning related capabilities.
- `RCC_STRAP2_RCC_DEV0_EPF0_STRAP*` and `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: endpoint-function strap fields for BAR sizing/type, command/status defaults, class/revision IDs, subsystem IDs, MSI/MSI-X, capabilities, PF/VF exposure, and related function-level features. The empty-comment EPF1 strap numbers 20-25 are visible as block markers with no field macros in this range.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*`: repeated client/channel SION arbitration or credit registers for read responses, write responses, requests, pool credits, burst targets, time slots, and control bits. DMA covers clients CL0-CL3; HST covers CL0-CL2.
- `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL` plus `S2A_DOORBELL_COMMON_CTRL_REG`: doorbell range/base/offset/limit and control fields for 16 entries.
- `GDC1_*`: GDC interface, clock-gating, reserved, doorbell status, ATDMA/S2A misc control, early wakeup, power-gating misc, master, and slave power-gating control fields.
- `GDCSOC_*`: RAS error response, central status, leaf control/status blocks, and leaf2 misc control fields for interrupt generation, poison/error detection, error logging, and status reporting.
- `SHUB_*`: PF FLR, VPU driver reset, link reset, hard/soft reset controls, and SDP port reset controls.
- `HST_CLK0_SW*_CL0_CNTL`: host clock switch control fields.
- `PSWUSCFG0_1_*`: beginning of a PCIe configuration-space register map: vendor/device ID, command/status, revision and class fields, cache/header/BIST, BARs, bus numbers, I/O/memory/prefetchable windows, capability pointers, ROM base, interrupt line/pin, vendor capability, adapter ID, PM capability/status, PCIe capability, device capability/control/status, link capability/control/status, and the start of device capability 2.

## Control Flow

There is no executable control flow in this chunk. The file is declarative: register comments introduce groups, and subsequent macros define each field's shift and mask.

The generated ordering gives a logical progression:

1. Finish the PF1 HDP flush-done mask block and PF1 mailbox/control registers.
2. Enter the `nbio_nbif0_rcc_strap_BIFDEC1` address block and enumerate BIF, port, and endpoint-function straps.
3. Move through SION address blocks for GDC DMA and GDC host scheduling/credit registers.
4. Define S2A doorbell entries and GDC core power, clock, reset, and RAS fields.
5. Enter the PCIe `nbio_pcie0_pswuscfg0_cfgdecp` block and map standard PCI/PCIe configuration fields until the chunk stops mid-`DEVICE_CAP2`.

Consumers provide the actual control flow by choosing which register to read or write, which mask/shift pair to apply, and which hardware sequencing rules to follow.

## State

The chunk defines no mutable software state. It models hardware state and configuration fields, including:

- Status bits such as transaction pending, mailbox valid/ack, doorbell status, RAS central/leaf status, PCIe device status, link training, negotiated link width, and current link speed.
- Configuration bits such as PCI command enables, error reporting enables, relaxed ordering, no-snoop, bridge retry, ASPM/PM controls, interrupt enables, reset controls, clock gating, power gating, and doorbell controls.
- Multi-bit values such as BAR attributes, bus numbers, memory/I/O base and limit fields, link speed/width capabilities, captured slot power, MSI/MSI-X or capability metadata, SION credit/time-slot/burst fields, and PCIe capability version/type fields.
- Strap-derived policy fields that represent hardware-reset or ROM-strap defaults rather than ordinary driver-owned runtime variables.

Several masks are 16-bit PCI configuration fields such as `0x0001L`, `0x00E0L`, or `0x8000L`; others use full 32-bit fields such as mailbox data words, strap registers, BARs, RAS controls, and GDC/SION registers.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register-header naming convention. This chunk depends on adjacent chunks of the same file for complete register blocks and on companion generated headers for register offsets.

Expected external consumers include AMDGPU NBIO/GMC/PCIe/GDC/RAS/reset code that knows:

- The matching address macros, likely from `nbio_4_3_0_offset.h` or nearby generated headers.
- Register access helpers for SMN/MMIO/PCI configuration-space reads and writes.
- Bitfield helper macros that combine a field value with `__SHIFT` and `_MASK`.
- Hardware programming rules for straps, reset registers, doorbells, mailbox handshakes, SION credits, RAS status clearing, and PCIe capability/control fields.

No local include or call dependency is visible inside this chunk because it is a middle segment of one generated header.

## Risks

- The range starts inside `BIF_BX_PF1_GPU_HDP_FLUSH_DONE` and ends inside `PSWUSCFG0_1_DEVICE_CAP2`; treating this chunk alone as complete would drop part of both register definitions.
- These constants are hardware ABI values. A wrong mask or shift can corrupt PCIe configuration, mailbox handshakes, reset sequencing, doorbell routing, RAS reporting, or GDC arbitration behavior.
- Many strap and capability fields describe reset-time or hardware-discovered policy. Runtime code should not assume all fields are safe to write simply because masks exist.
- Reserved fields and strap bits must be preserved unless hardware documentation explicitly allows writing them.
- The repeated SION and doorbell blocks are mechanically generated and easy to desynchronize by manual editing.
- PCIe configuration fields have standard width and side-effect rules. For example, status bits may be write-one-to-clear in actual hardware even though this header only exposes masks.

## Unresolved Cross-Chunk References

- Lines 59435-59452 contain only the tail masks for `BIF_BX_PF1_GPU_HDP_FLUSH_DONE`; the comment header, all shift definitions, and earlier masks for CP and SDMA fields are in the previous chunk.
- The `nbio_nbif0_mca_nbif_mca_map`, `nbio_nbif0_gdc_sec_GDCSEC_DEC`, `nbio_nbif0_gdc_misc_GDCMISC_DEC`, `nbio_nbif0_gdc_sec_misc_GDCSEC_MISC_DEC`, and `nbio_nbif0_mca_shub_mca_map` address-block comments are visible but have no field macros in this requested range.
- `PSWUSCFG0_1_DEVICE_CAP2` is incomplete at line 61898. Remaining masks, including atomic completion, CAS128, LTR, TPH, OBFF, TLP prefix, emergency power reduction, and FRS fields, continue in the next chunk.
- Register addresses, reset defaults, access widths, side-effect semantics, and valid programming sequences are not represented in this shift/mask chunk and must be resolved from companion offset headers, driver call sites, or hardware documentation.


### chunk_a4595c4dfd65_0026 lines 61899-64332

# Chunk Research: chunk_a4595c4dfd65_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 61899-64332

## Scope and Purpose

This chunk is part of the generated AMD NBIO 4.3.0 register field shift/mask header. It contains C preprocessor constants for PCI/PCIe configuration-space fields in two adjacent register namespaces:

- `PSWUSCFG0_1_*`, continuing from the previous chunk at `DEVICE_CAP2` masks and then covering device/link, MSI, SSID, vendor-specific, VC, AER, secondary PCIe, ACS, multicast, LTR, ARI, DLF, 16 GT/s PHY, margining, and 32 GT/s PHY capability fields through lane 15.
- `BIF_CFG_DEV0_RC1_*`, beginning a new address block named `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` at line 63206 and covering root-complex PCI configuration header, power management, PCIe capability, slot/link/device controls, MSI, SSID, vendor-specific, VC, AER, secondary PCIe, lane equalization, and ACS fields before stopping inside `PCIE_DLF_ENH_CAP_LIST`.

The chunk defines 2,151 field macros: 1,069 `__SHIFT` constants and 1,082 `_MASK` constants. No functions, structs, enums, or executable statements are present.

## API Surface

The public API exposed by this chunk is entirely macro-based. Each register field is represented by a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset of the field within the register value.
- `<REGISTER>__<FIELD>_MASK`, the bit mask to isolate or update that field.

Consumers normally combine these with the companion offset constants in `nbio_4_3_0_offset.h`, such as `cfgPSWUSCFG0_1_DEVICE_CNTL2`, `cfgPSWUSCFG0_1_PCIE_UNCORR_ERR_STATUS`, `cfgBIF_CFG_DEV0_RC1_VENDOR_ID`, and `cfgBIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`. The header does not define access helpers itself; it supplies the field metadata that register read/modify/write helpers in the AMDGPU/NBIO driver stack can use.

Major visible API groups include:

- PCIe device/link capability and control fields: `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, plus `LINK_CAP_16GT`, `LINK_STATUS_16GT`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT`.
- Interrupt and identity fields: MSI capability/message address/data fields, subsystem ID fields, vendor/device IDs, class/revision fields, interrupt line/pin fields, and device serial number fields.
- PCIe extended capability list headers: vendor-specific, VC, AER, secondary PCIe, ACS, multicast, LTR, ARI, DLF, PHY 16 GT/s, PHY 32 GT/s, and margining capability list registers.
- PCIe error reporting fields: uncorrectable error status/mask/severity, correctable error status/mask, AER control flags, header logs, TLP prefix logs, and lane error status.
- Per-lane tuning/status fields: 8 GT/s equalization controls for lanes 0-15, 16 GT/s equalization controls for lanes 0-15, 32 GT/s equalization controls for lanes 0-15, and PCIe margining lane control/status for lanes 0-15.
- Root-complex bridge configuration fields in `BIF_CFG_DEV0_RC1_*`: command/status, BARs, bus-number and latency windows, I/O and memory aperture windows, ROM base, power management, PCIe device/link/slot controls, MSI, VC, AER, ACS, and related capability headers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, which mirrors hardware register layout and PCI/PCIe capability layout:

1. The chunk starts mid-register, completing masks for `PSWUSCFG0_1_DEVICE_CAP2`.
2. It proceeds through the remainder of the `PSWUSCFG0_1` PCIe capability and extended-capability map.
3. It closes the `PSWUSCFG0_1` 32 GT/s per-lane equalization definitions at lane 15.
4. It declares a new address block comment for `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`.
5. It begins the `BIF_CFG_DEV0_RC1` root-complex configuration-space map and advances through ACS control.
6. It stops after the `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` shift definitions, before that register's masks and downstream DLF fields.

Any code using these constants supplies the runtime flow externally: read a register at a `cfg...` offset, mask and shift fields for decode, or construct a modified value before writing it back.

## State Represented

The state in this chunk is hardware-visible PCI/PCIe configuration and extended capability state, not driver-owned memory state. Important state categories include:

- Capability advertisement state: supported link speeds, completion timeout ranges, LTR/ARI/ACS/VC/DLF/multicast/margining/16 GT/s/32 GT/s capability bits, requester/completer support, slot capabilities, and supported lane/link features.
- Control state: completion timeout disable/value, ARI forwarding, atomic operation enable/blocking, ID-based ordering, LTR enable, OBFF, link target speed, compliance entry, autonomous speed/width disable, slot power/indicator controls, ACS enable bits, multicast enable bits, ARI forwarding, and link DLF exchange enable.
- Status state: link equalization completion/phases, link training, data link active, slot status, device error status bits, AER error status, DLF remote support validity, margining result fields, and parity mismatch status for 16 GT/s paths.
- Address/window state: root-complex base address registers, I/O and memory base/limit fields, prefetchable window upper/lower fields, ROM base, and bus-number/subordinate-bus windows.
- Diagnostic log state: PCIe AER header logs and TLP prefix logs, lane error status, and per-lane margining status fields.

Many registers have read-only capability/status semantics while adjacent `*_CNTL` or `*_MASK` registers are writable controls. This header does not encode access permissions, so consumers must rely on the hardware specification and offset/header naming.

## Dependencies and Integration Points

Direct dependencies visible from this chunk:

- C preprocessor support for `#define`; there are no include directives in the chunk itself.
- The companion generated offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies register offsets such as the `cfgPSWUSCFG0_1_*` range beginning near offset-header line 14990 and `cfgBIF_CFG_DEV0_RC1_*` beginning near offset-header line 15180.
- AMDGPU/NBIO register access code outside this header, which must provide the actual indexed config-space read/write mechanism and field manipulation idioms.
- PCI/PCIe architectural definitions: the field names correspond to standard PCI config header fields, PCIe capability structures, AER, ACS, VC, LTR, ARI, DLF, PHY 16 GT/s/32 GT/s, and margining extended capabilities, with AMD-specific namespace prefixes.

Integration is by macro name convention. Register access code must use a matching ASIC generation offset macro and matching sh/mask macro prefix. Mixing `nbio_4_3_0_sh_mask.h` masks with another generation's offsets can silently target the wrong register layout.

## Risks and Edge Cases

- The chunk begins inside `PSWUSCFG0_1_DEVICE_CAP2`; the matching `__SHIFT` definitions and the first masks for that register are in the previous chunk. A merged report must not treat line 61899 as the start of that register definition.
- The chunk ends inside `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`; the corresponding masks and following DLF capability/status fields are in the next chunk.
- Several names encode wide, multi-bit fields whose mask width matters, such as OBFF, supported link speed, VC arbitration, port arbitration, ACS egress vector size, bus-number windows, memory windows, lane presets, margining payloads, and 32 GT/s equalization status. Incorrect shift/mask pairing can corrupt neighboring fields.
- Some masks use 16-bit-looking values while others use full 32-bit values. Consumers must use a value type wide enough for the register being accessed and avoid sign-sensitive arithmetic.
- Capability/status/control groups share similar names across `PSWUSCFG0_1_*` and `BIF_CFG_DEV0_RC1_*`. A typo that crosses prefixes can compile if a same-shaped macro exists but target the wrong hardware block.
- Per-lane definitions are highly repetitive for lanes 0-15. Generator or manual edits can introduce lane-number mismatches that are hard to notice by inspection.
- The header does not express read-only, write-one-to-clear, reserved, or side-effect semantics. A caller that writes a full register using these masks without preserving reserved/status bits could cause hardware misconfiguration.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `PSWUSCFG0_1_DEVICE_CAP2`, including its `__SHIFT` definitions and initial masks, precedes line 61899.
- Previous broader context: the start of the `PSWUSCFG0_1` register block and earlier PCI config header/core capability fields are outside this range.
- Next chunk: `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` masks and the rest of the `BIF_CFG_DEV0_RC1` DLF/PHY/link-training definitions continue after line 64332.
- Whole-file merge should reconcile these macros with `nbio_4_3_0_offset.h` to verify that every register name in this range has a matching offset entry where expected.


### chunk_c8ea7de44237_0027 lines 64333-66794

# Chunk Research: chunk_c8ea7de44237_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 64333-66794

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, conditionals, or executable statements. The visible API is a large set of `#define` constants that describe PCIe/NBIO register field bit positions and masks.

The range starts inside the `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST` register, with the three mask definitions whose matching shift definitions are in the prior chunk. It then covers the tail of the `BIF_CFG_DEV0_RC1` PCIe root-complex capability area, transitions at line 64967 into `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, and ends inside `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` after two shift definitions.

## APIs And Data Defined

- The public API surface is generated macro constants named like `BIF_CFG_DEV0_RC1_*__FIELD__SHIFT`, `BIF_CFG_DEV0_RC1_*__FIELD_MASK`, `BIF_CFG_DEV0_EPF0_1_*__FIELD__SHIFT`, and `BIF_CFG_DEV0_EPF0_1_*__FIELD_MASK`.
- This chunk contains 2,117 visible `#define` directives: 1,058 `__SHIFT` constants and 1,059 `_MASK` constants. The extra mask comes from the start boundary cutting into a register after its shifts.
- Register comment anchors identify 342 register groups plus one `addressBlock` comment. They are not C symbols, but they structure the generated field definitions and show which shifts and masks belong together.
- All visible definitions are compile-time constants. They do not allocate storage and do not carry reset values, access permissions, write-one-to-clear semantics, or programming order.
- The matching offset API is in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, where the same register names appear as `cfgBIF_CFG_DEV0_*` config-space offsets. For example, `cfgBIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`, `cfgBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL`, and `cfgBIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` correspond to field macros in this slice.

Major visible register families include:

- `BIF_CFG_DEV0_RC1` PCIe Data Link Feature, 16 GT/s PHY, margining, 32 GT/s PHY, alternate protocol, and routing-table capability fields.
- `BIF_CFG_DEV0_RC1` per-lane controls for 16 GT/s equalization, per-lane margining command/status, and 32 GT/s equalization across lanes 0-15.
- `BIF_CFG_DEV0_RC1` link status fields for equalization completion, phase success, link-equalization requests, parity mismatch status, modified training-sequence data, AP data/select masks, and RTR data.
- `BIF_CFG_DEV0_EPF0_1` conventional PCI configuration fields: vendor/device ID, command/status, revision/class, cache line, latency, header type, BIST, BARs, CardBus CIS pointer, subsystem/adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- `BIF_CFG_DEV0_EPF0_1` PCI PM capability fields: PM capability list, power-management capabilities, PME support/status, power state, and data scale/select.
- `BIF_CFG_DEV0_EPF0_1` PCIe base capability fields: PCIe capability header, device/link capabilities, device/link control, device/link status, device/link capability/control/status version 2, target link speed, equalization status, ASPM/L1 fields, and miscellaneous capability bits.
- `BIF_CFG_DEV0_EPF0_1` MSI and MSI-X fields: MSI enable/multiple-message control, 32-bit and 64-bit address/data/mask/pending fields, MSI-X enable/function mask/table/PBA fields.
- `BIF_CFG_DEV0_EPF0_1` extended PCIe capability fields: vendor-specific, virtual channel, device serial number, advanced error reporting, resizable BAR, power budgeting, dynamic power allocation, secondary PCIe, ACS, PASID, multicast, LTR, ARI, SR-IOV, Data Link Feature, 16 GT/s PHY, margining, and the start of VF resizable BAR definitions.
- Error-reporting fields include uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- Virtualization-related fields include ACS request/completion redirect controls, PASID enable/execution/privileged-mode controls, ARI next-function/function-group fields, SR-IOV enable/VF enable/VF migration/ARI-capable hierarchy controls, VF count/stride/device/page-size fields, VF BAR base address fields, and the beginning of VF resizable BAR capability/control fields.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor replaces macro names with integer constants during compilation.

The typical consuming flow is:

1. A NBIO 4.3.0 consumer includes both `nbio_4_3_0_offset.h` and this `nbio_4_3_0_sh_mask.h` header.
2. Register helper macros combine an offset macro such as `cfgBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL` with field macros such as `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL__VF_EN__SHIFT` and `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL__VF_EN_MASK`.
3. The driver reads, writes, or read-modify-writes the PCI configuration or NBIO register through AMDGPU/SOC15 register access helpers.
4. Hardware state changes or status extraction occur in the consuming code, not in this header.

This chunk can still influence runtime behavior indirectly. If a mask or shift is wrong, otherwise valid code can test the wrong status bit, write the wrong PCIe capability field, fail to preserve reserved bits, or expose incorrect PCIe/SR-IOV/interrupt/error-reporting behavior.

## State And Data Effects

- The chunk has no mutable software state and performs no IO by itself.
- The constants describe hardware-visible state layouts for PCIe root-complex and endpoint-function configuration registers under NBIO 4.3.0.
- `RC1` state represented here includes Data Link Feature support/status, 16 GT/s and 32 GT/s link equalization, parity mismatch reporting, margining readiness and per-lane margin commands/status, alternate protocol control/data, and routing-table data.
- `EPF0_1` state represented here includes standard PCI configuration identity/control/status fields, BAR decode fields, PM/PCIe/MSI/MSI-X capability state, advanced error reporting state, virtual-channel resource state, resizable BAR state, power-budget/DPA state, lane equalization controls, access-control services, PASID, multicast, LTR, ARI, SR-IOV, DLF, 16 GT/s PHY, and margining state.
- Many fields are status-like and should only be read or interpreted by consumers. Others are control-like and may be written by PCI core, AMDGPU, firmware-mediated flows, or hardware initialization code.
- Several register families have repeated per-lane or per-BAR layouts. The repeated naming pattern is part of the API contract: lane 0-15 and BAR 1-6 fields are distinct symbols even when their masks and shifts are identical.
- Reserved fields are still represented by masks in some registers, especially simple full-register reserved definitions. Consumers should preserve reserved bits unless authoritative hardware programming documentation says otherwise.

## Dependencies

- Direct include sites found in this repository are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`
- Each direct include site also includes `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, which supplies the register/config offsets that pair with this shift/mask header.
- Runtime access depends on AMDGPU register helper infrastructure such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_SET_FIELD`, and `REG_GET_FIELD`. Those helpers are outside this chunk and decide the actual register access method.
- The chunk belongs to a generated ASIC register family. Neighboring generated NBIO headers such as `nbio_7_2_0_sh_mask.h`, `nbio_7_7_0_sh_mask.h`, and `nbio_6_1_sh_mask.h` contain related field names and can be comparison points, but this file is the NBIO 4.3.0 contract for the direct consumers above.
- Plain-text searches in `amdgpu/` and `pm/swsmu/smu13/` did not show direct use of the exact `RC1` and `EPF0_1` PCIe capability symbols from this slice. They may be included for generated header completeness, for token-pasted helper use, or for compatibility with code paths not visible through simple literal references.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any change to a `__SHIFT` or `_MASK` value can silently corrupt register programming while preserving compilation.
- Macro names are API. Consumers and generated helper patterns can depend on exact register prefixes, field names, instance names, lane numbers, BAR numbers, and suffix forms.
- Shift/mask pairs must remain consistent. A field with mask `0x00003F00L` and shift `0x8`, for example, is expected to describe a contiguous field starting at bit 8. Boundary checks must account for this requested chunk starting and ending mid-register.
- PCIe capability header fields such as `CAP_ID`, `CAP_VER`, and `NEXT_PTR` recur across many enhanced capability blocks. Copying a mask from a similar-looking block is only safe if the exact generated field names and bit positions match.
- Status, mask, severity, and clear-like fields are not interchangeable. AER uncorrectable/correctable error status, mask, and severity registers intentionally share many bit names but represent different hardware semantics.
- Link training and margining fields are sensitive hardware controls/status. Incorrect lane index, preset, receiver number, margin type, usage model, or payload handling can make diagnostics misleading or perturb link behavior.
- SR-IOV, ARI, PASID, ACS, VF BAR, and VF resizable BAR fields affect PCIe virtualization and isolation behavior. Incorrect masks in these areas can affect VF enumeration, VF BAR sizing, address decode, peer-to-peer routing, or address-space identifiers.
- BAR and ROM base address masks intentionally cover address and control subfields. Consumers must avoid treating an address mask as a full software pointer without applying PCI configuration-space rules.
- This header does not encode reset values or access permissions. Safe writes require the offset header plus the hardware register database or well-reviewed consuming code.

## Unresolved Cross-Chunk References

- Lines 64333-64335 are the mask half of `BIF_CFG_DEV0_RC1_PCIE_DLF_ENH_CAP_LIST`; the register comment and matching `CAP_ID`, `CAP_VER`, and `NEXT_PTR` shift macros are immediately before this chunk.
- The `BIF_CFG_DEV0_RC1` address block began earlier than this chunk. Earlier RC1 PCIe capability definitions, including the ACS control masks directly preceding DLF, are outside this range.
- The chunk ends after `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL__VF_BAR_TOTAL_NUM__SHIFT`. The remaining `VF_BAR_SIZE` and `VF_BAR_SIZE_SUPPORTED_UPPER` shifts plus all masks for `PCIE_VF_RESIZE_BAR1_CNTL` continue after line 66794.
- Additional `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR2` through later VF resizable BAR definitions also continue after this chunk.
- The offset values and base-index details are not in this chunk; they must be resolved through `nbio_4_3_0_offset.h`.
- Field meanings that require PCIe specification interpretation, AMD hardware programming order, reset values, side effects, or read/write permissions are not visible here and need external hardware documentation or consuming driver code.


### chunk_8483d997a219_0028 lines 66795-69224

# Chunk Research: chunk_8483d997a219_0028

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`  
Line range: 66795-69224

## Scope Notes

This chunk is a generated NBIO 4.3.0 register shift/mask slice. It contains PCIe configuration bitfield macros for device 0, endpoint function 0, beginning in the middle of the physical-function `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` block and ending at the end of `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA1`.

The visible range has 2,136 `#define` lines: 1,067 `__SHIFT` constants and 1,069 `_MASK` constants. It has no executable C, functions, structs, enums, include directives, or conditional preprocessor logic.

## APIs And Register Field Constants

The exported API surface is the macro namespace for NBIO PCIe config register fields. Consumers include this header with the matching NBIO offset header, then use names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` to compose, update, or decode hardware register values.

The first visible group completes part of the physical-function VF resizable BAR and PCIe 6.0/32GT-capability area:

- Tail of `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL`, where the `VF_BAR_SIZE` and `VF_BAR_SIZE_SUPPORTED_UPPER` shifts plus all four masks are visible; the block comment and earlier shifts are before this chunk.
- `PCIE_VF_RESIZE_BAR2_CAP/CNTL` through `PCIE_VF_RESIZE_BAR6_CAP/CNTL`, describing supported VF BAR size bits, BAR index, total BAR count, selected BAR size, and upper supported-size fields.
- `PCIE_PHY_32GT_ENH_CAP_LIST`, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, and `LINK_STATUS_32GT`, describing 32 GT/s enhanced capability list metadata, equalization bypass/no-equalization support and disable bits, modified TS modes, equalization status, modified TS receipt, enhanced link behavior control, transmitter precoding status/request, and no-equalization-needed receipt.
- Received and transmitted modified TS data registers, with usage mode, information fields, vendor ID, and alternate protocol negotiation status fields.
- Per-lane `LANE_0_EQUALIZATION_CNTL_32GT` through `LANE_15_EQUALIZATION_CNTL_32GT`, each exposing downstream/upstream 32GT TX preset fields.
- Alternate protocol (`PCIE_AP_ENH_CAP_LIST`, `AP_CAP`, `AP_CNTL`, `AP_DATA1`, `AP_DATA2`, `AP_SEL_EN_MASK`) and readiness time reporting (`PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, `RTR_DATA2`) capability fields.

The remainder is mostly repeated SR-IOV virtual-function PCI config-space field definitions:

- Complete `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` block for VF0, from vendor/device ID through RTR data.
- Complete `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` block for VF1, with the same register families as VF0.
- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp` block for VF2, from vendor/device ID through `RTR_DATA1`; `RTR_DATA2` and the following VF3 block are after this chunk.

For VF0/VF1/VF2 the visible register families include standard PCI config header fields, PCIe capability/list fields, device and link capability/control/status fields, MSI and MSI-X capability fields, vendor-specific enhanced capability fields, AER uncorrectable/correctable error status/mask/severity/capability/log fields, ARI enhanced capability/control fields, and readiness time reporting fields.

## Control Flow

There is no runtime control flow in this chunk. The file is a preprocessor constant table. Any behavior comes from external AMDGPU, SMU, display, or PCIe register-access code that chooses a register address and uses these generated field constants.

The effective usage pattern is:

1. External code selects the register offset from `nbio_4_3_0_offset.h` or a generated register accessor.
2. It reads or prepares a 16-bit/32-bit PCI config register value.
3. It uses this chunk's `__SHIFT` constants to align field values and `_MASK` constants to isolate, clear, or validate fields.
4. It writes the value through the relevant NBIO/PCI config access path, or decodes a read value for status/error handling.

## State And Data Model

The represented state is hardware PCIe configuration state, not mutable C state owned by this header.

State categories visible in this range include:

- VF resource sizing state: supported VF BAR sizes, selected VF BAR index, total BAR count, and selected VF BAR size for physical-function VF resizable BAR capability registers.
- PCIe 32GT link state: enhanced capability chain metadata, equalization capability/control/status, modified TS support and received/transmitted payload fields, per-lane TX preset selection, and transmitter precoding state.
- Alternate protocol and readiness timing state: alternate protocol capability/control/data/mask fields plus reset, data-link-up, FLR, D3hot-to-D0, and validity timing fields.
- VF identity and header state: vendor ID, device ID, revision, class code, cache line, latency, header type, BIST, BARs, ROM BAR, capability pointer, interrupt line/pin, and grant/latency fields for VF0/VF1/VF2.
- VF PCIe control/status state: command/status bits, device/link capabilities, device/link controls, device/link status, PCIe capability metadata, and second-generation device/link capability/control/status fields.
- VF interrupt state: MSI and MSI-X capability-list metadata, control bits, message address/data, masks, pending bits, MSI-X table, and PBA fields.
- VF error-reporting state: AER capability-list metadata, uncorrectable error status/mask/severity fields, correctable error status/mask fields, first-error pointer, ECRC controls, multi-header logging controls, header logs, and TLP prefix logs.
- VF extended capability state: vendor-specific enhanced capability fields, ARI capability/control fields, and readiness time reporting fields.

Most VF config fields use 16-bit-style masks (`0xFFFFL`, `0x8000L`, etc.) where the underlying PCI config register is 16 bits wide or a 16-bit subfield. AER, logs, BARs, and some enhanced capability registers use 32-bit masks such as `0xFFFFFFFFL`, `0xFFF00000L`, and `0x80000000L`.

## Dependencies

This chunk depends structurally on the rest of `nbio_4_3_0_sh_mask.h` for the file license, include guard, and adjacent generated macro blocks. It also depends semantically on `nbio_4_3_0_offset.h` for register offsets; this chunk only defines bit positions and masks.

Visible local consumers of the NBIO 4.3.0 offset/mask pair include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`

A targeted search for representative exact macro names from this chunk under AMDGPU, PM, and display implementation directories found no direct textual users outside generated ASIC register headers. The definitions may be consumed indirectly through generated register helper macros, retained for complete hardware coverage, or unused in this source snapshot. Equivalent PCIe config field patterns appear in other NBIO generation headers such as `nbio_6_1_sh_mask.h` and `nbio_2_3_sh_mask.h`.

## Risks And Edge Cases

- The requested range starts mid-block. For `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL`, `VF_BAR_INDEX__SHIFT` and `VF_BAR_TOTAL_NUM__SHIFT` plus the block comment are before line 66795, while later shifts and all masks are in this chunk.
- The requested range ends at `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA1__VALID_MASK`. The VF2 `RTR_DATA2` block and the next VF3 address block begin immediately after this range.
- The VF0, VF1, and VF2 blocks are highly repetitive. Copy/paste or generated-name mistakes can silently target the wrong virtual function even when the field layout is identical.
- PCIe capability fields encode both control and status. Treating status bits, error-log fields, or reserved capability-chain fields as writable configuration bits can cause incorrect behavior.
- Error-reporting fields are sensitive: AER status/mask/severity bits share similar names but have different semantics. For example, a `_STATUS`, `_MASK`, and `_SEVERITY` macro with the same error name must not be substituted for one another.
- Some macro names contain doubled semantic suffixes such as `*_ERR_MASK_MASK`; this is intentional for registers whose field name itself ends in `_MASK`. Consumers should not simplify these names by hand.
- The `L` suffix on masks leaves signedness dependent on C integer promotion in some contexts. Register helper code should use unsigned-width-safe operations, especially for masks with bit 31 set such as `0x80000000L`.
- BAR and log fields expose full-width masks. Full-width writes without preserving unrelated config-space semantics can be destructive if used outside narrow helper paths.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR1_CNTL` is before line 66795, including its block comment and two initial shift definitions.
- `BIF_CFG_DEV0_EPF0_1_PCIE_VF_RESIZE_BAR_ENH_CAP_LIST` and `PCIE_VF_RESIZE_BAR1_CAP` are immediately before this chunk and provide the capability-list context for the BAR1 control tail.
- Physical-function PCIe config fields preceding the VF resizable BAR and 32GT/AP/RTR capability area are outside this range.
- VF2 continues after line 69224 with `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`.
- VF3 and later virtual-function blocks begin after the VF2 continuation and are outside this chunk.
- Register offsets, accessors, reset values, hardware side effects, and PCIe specification semantics are outside this shift/mask slice.


### chunk_2ca7ff990858_0029 lines 69225-71656

# Chunk Research: chunk_2ca7ff990858_0029

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 69225-71656

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCIe/BIF configuration-space bitfields under `BIF_CFG_DEV0_EPF0_*`, primarily virtual functions on device 0, endpoint function 0.

The range starts at the tail of `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`, fully covers the address blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf3_bifcfgdecp`, `vf4_bifcfgdecp`, and `vf5_bifcfgdecp`, then starts the `vf6_bifcfgdecp` block through most of `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL`. It ends before the final `DRS_SIGNALING_CONTROL_MASK` line for that register and before the rest of VF6.

The chunk is data-only C preprocessor content. It defines no functions, structs, enums, inline helpers, or executable statements.

## APIs And Data Defined

- The public API surface is 2,143 visible `#define` constants across 277 register-name groups.
- Constants follow the generated naming pattern `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`.
- There are 1,072 visible shift constants and 1,071 visible mask constants. The mismatch is caused by the requested range ending after `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__LINK_AUTONOMOUS_BW_INT_EN_MASK` but before `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`.
- The leading VF2 fragment defines `RTR_DATA2` fields: `FLR_TIME` at shift `0x0` with mask `0x00000FFFL`, and `D3HOTD0_TIME` at shift `0xc` with mask `0x00FFF000L`.
- The complete VF3, VF4, and VF5 blocks repeat the same PCI/PCIe configuration layout: vendor/device ID, command/status, revision/class/header/BIST, BARs, subsystem ID, ROM base, interrupt fields, PCIe capability registers, MSI/MSI-X registers, vendor-specific capability, AER registers, header/TLP prefix logs, ARI capability/control, and readiness-time reporting (`RTR_DATA1`/`RTR_DATA2`).
- The VF6 block begins with the same layout but is only visible through classic PCI config fields and first PCIe capability registers: vendor/device ID through `LINK_CNTL`. Later VF6 registers are outside this chunk.

Notable register families in the chunk:

- Basic PCI config identity and access control: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `HEADER`, `BIST`, six `BASE_ADDR_*` BAR registers, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability data: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data registers, 32-bit and 64-bit mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- PCIe extended capabilities: vendor-specific capability header/data, AER capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four PCIe header log registers, four TLP prefix log registers, ARI capability/control, and readiness-time reporting.
- Error fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal uncorrectable/correctable errors, MC blocked TLP, atomic op egress blocked, TLP prefix blocked, poisoned TLP egress blocked, receiver error, bad TLP/DLLP, replay rollover, advisory non-fatal, corrected internal, header log overflow, and atomic op blocked.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by NBIO, SMU, and register-access code.

The typical consuming flow is:

1. A C source includes `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h`.
2. Code uses a register offset macro from the matching offset header to select a hardware register.
3. Code uses the corresponding `__SHIFT` and `_MASK` macros from this header to compose, extract, or update a bitfield value.
4. The composed value is passed to MMIO/SMN register access helpers or used in tables that describe NBIO register programming.

This chunk affects control flow only indirectly. If a mask or shift is wrong, later code may enable, disable, poll, or clear the wrong hardware bit, changing PCIe link training, FLR behavior, MSI/MSI-X setup, AER reporting, or VF configuration behavior.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register state for NBIO PCIe virtual-function configuration windows.
- Consuming writes can affect VF PCI command enables, bus mastering, interrupt disable state, BAR/ROM config fields, link control, completion timeout control, MSI/MSI-X controls, AER masks/severity, ARI controls, and readiness-time reporting fields.
- Consuming reads can decode status state such as PCI status errors, pending transactions, link speed/width/training state, advanced error status, MSI pending bits, and readiness timing validity.
- Many field layouts are repeated identically across VF3, VF4, and VF5, and partly repeated for VF6. That repetition is part of the hardware ABI: the VF number embedded in the macro name is semantically significant even when field positions and masks are identical.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes this header with the matching `nbio_4_3_0_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` also include this header and its matching offset header.
- Display resource files include the matching offset header for NBIO 4.3.0, but this chunk only establishes bitfield masks/shifts; absolute register addresses come from `nbio_4_3_0_offset.h` and SoC access helpers outside this range.
- Nearby generated contracts include NBIO default-value headers such as `nbio_6_1_default.h` and similar ASIC revision headers, but those are separate hardware contracts and should not be assumed equivalent to NBIO 4.3.0.
- Register access depends on AMDGPU/NBIO helper layers that know how to read, write, and update SMN/MMIO registers. Those helper APIs are outside this chunk.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting consumers and table initializers can fail to compile if `BIF_CFG_DEV0_EPF0_VF<N>_1_...` names, field names, or suffix conventions change.
- Exact numeric masks and shifts are hardware ABI data. A one-bit error can silently program a different PCIe control bit or decode an unrelated status bit.
- The VF3, VF4, and VF5 blocks are intentionally repetitive. Mechanical duplicate detection must distinguish expected per-VF repetition from accidental copy/paste errors.
- The chunk is not a complete standalone header slice. It starts after the include guard and ends inside the VF6 block.
- Widths vary between 8-bit, 16-bit, and 32-bit fields, but all constants are C integer macros with an `L` suffix on masks. Consumers must use types wide enough for masks such as `0xFFFFFFFFL` and `0x80000000L`.
- Error status, error mask, and error severity registers have parallel-looking names but different semantics. For example, writing an AER status bit may clear or report hardware status, while writing a mask or severity bit changes reporting policy.
- `DEVICE_CNTL` and `LINK_CNTL` fields can influence hardware behavior such as FLR initiation, payload/read-request sizes, retrain/link disable controls, ASPM/power management, and bandwidth interrupts. Treating them as passive status fields would be unsafe.
- The requested range ends before the `DRS_SIGNALING_CONTROL_MASK` for `VF6_1_LINK_CNTL`, so a local shift/mask pairing check will report an unmatched shift unless it accounts for continuation in the next chunk.

## Unresolved Cross-Chunk References

- Lines before 69225 contain the start of the VF2 block and the preceding register fields for `BIF_CFG_DEV0_EPF0_VF2_1_RTR_DATA2`.
- Lines after 71656 contain the missing `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`, the rest of VF6, later VF blocks, and the closing region of the generated header.
- The matching offsets for these register names are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`, outside this chunk.
- Reset/default values for comparable register names, if needed, are in generated default headers outside this chunk and may vary by ASIC revision.
- Runtime behavior for register reads/writes is in AMDGPU NBIO, SMU, and lower-level register helper code outside this chunk; this slice alone cannot prove which of the visible fields are actively used on a given ASIC path.


### chunk_0775429ce19c_0030 lines 71657-74080

# Chunk Research: chunk_0775429ce19c_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 71657-74080

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 register shift/mask header for AMD GPU PCIe/BIF configuration space. It defines preprocessor constants for bit shifts and bit masks, not executable C logic.

The visible content covers the tail of `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL`, the rest of the visible `VF6_1` PCIe capability/error/ARI/RTR fields, complete repeated blocks for `VF7_1` and `VF8_1`, and the beginning of `VF9_1` through the first mask of `VF9_1_PCIE_UNCORR_ERR_STATUS`. The chunk starts and ends inside register blocks, so it is not a standalone complete register-map region.

## APIs And Data Defined

- The public API is a large set of `#define` constants named as `BIF_CFG_DEV0_EPF0_VF<n>_1_<REGISTER>__<FIELD>__SHIFT` and `...__MASK`.
- `__SHIFT` macros define the bit position for a field inside the corresponding PCI/PCIe configuration register. `__MASK` macros define the bitmask after shifting.
- The line range contains 2,143 `#define` directives. The visible prefixes are `VF6_1`, `VF7_1`, `VF8_1`, and `VF9_1`; `VF7_1` and `VF8_1` are complete repeated address blocks in this chunk, while `VF6_1` and `VF9_1` are partial.
- `VF7_1` and `VF8_1` expose the standard PCI config header fields: vendor/device IDs, command/status, revision/class code, cache line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, and latency grant fields.
- PCIe capability fields include capability list linkage, PCIe capability flags, device capabilities/control/status, link capabilities/control/status, and PCIe capability 2 link/device extensions.
- MSI/MSI-X fields include capability-list IDs, MSI enable/multiple-message/64-bit/per-vector/ext-data controls, message address/data, mask/pending vectors, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- Vendor-specific capability fields expose enhanced-capability header fields, VSEC ID/revision/length, and scratch registers.
- Advanced Error Reporting fields cover uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- ARI and RTR fields expose enhanced-capability linkage, ARI capability/control, routing enhanced capability, and RTR data registers.

## Control Flow

There is no runtime control flow in this chunk. It affects execution indirectly when other AMDGPU/NBIO code includes this header and uses token-pasted register names to read, write, or update bitfields in GPU PCIe configuration space.

The consuming pattern is typically:

1. A driver source file includes this `*_sh_mask.h` header and the matching NBIO offset/header definitions.
2. Register helper macros paste a register and field name into `...__SHIFT` and `...__MASK`.
3. Callers use the mask/shift pair to extract field values from MMIO/config reads or to compose masked writes.
4. The resulting operations configure or inspect PCIe virtual-function state such as command enables, link state, MSI/MSI-X programming, AER status, ARI forwarding, and routing information.

Because the chunk is pure macro data, incorrect constants change downstream control flow only by causing consumers to test or modify the wrong hardware bits.

## State And Data Effects

- The chunk itself has no mutable software state and performs no reads or writes.
- The constants describe hardware state layout for several SR-IOV-style virtual-function configuration spaces under `DEV0_EPF0`.
- Visible writable/control state includes PCI command bits (`IO_ACCESS_EN`, `MEM_ACCESS_EN`, `BUS_MASTER_EN`), PCIe device control bits (`CORR_ERR_EN`, `NON_FATAL_ERR_EN`, `FATAL_ERR_EN`, `URR_EN`, payload/read request sizing, no-snoop, relaxed ordering, FLR), link control bits, device control 2 bits, MSI/MSI-X enables, mask vectors, ARI forwarding, and AER mask/severity controls.
- Visible status/capability state includes device/link status, link training and negotiated width/speed, MSI/MSI-X capability flags, AER error statuses, correctable error statuses, capability IDs/versions/next pointers, and reserved fields.
- Repeated `VF7_1` and `VF8_1` blocks must remain numerically identical in field layout unless the hardware specification says otherwise. Their macro prefix, not the numeric bit positions, distinguishes the virtual-function instance.
- Several fields span multiple bits, such as BAR address fields, class code bytes, payload size, link width/speed, MSI multi-message fields, MSI-X table size, VSEC length/next pointer, and AER first-error/header-log fields.

## Dependencies

- This file depends on the generated ASIC register database for NBIO 4.3.0. The comments such as `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp` identify generated address blocks.
- Consumers need the matching register offset definitions for `nbio_4_3_0`; this `sh_mask` header only defines fields within registers, not register addresses.
- AMDGPU NBIO, PCIe, SR-IOV, interrupt, FLR, MSI/MSI-X, and AER handling code may depend on these symbols through register accessor macros.
- The constants mirror PCI/PCIe architectural fields, so their semantics also depend on the PCI Express specification for capability, MSI/MSI-X, AER, ARI, and RTR register behavior.
- Neighbor chunks define the previous and next pieces of the same repeated virtual-function map, including the start of `VF6_1_LINK_CNTL` before this range and the rest of `VF9_1_PCIE_UNCORR_ERR_STATUS` after this range.

## Risks And Invariants

- Exact macro names are part of the compile-time API. Token-pasting consumers will fail to compile if a prefix, register name, field name, or `__SHIFT`/`__MASK` suffix changes.
- Exact numeric masks and shifts are hardware ABI data. A one-bit error can silently enable the wrong PCIe feature, miss an error condition, program the wrong MSI/MSI-X vector field, or corrupt AER mask/severity behavior.
- Shift/mask pairs must match. For single-bit fields, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask must cover the documented field width at the shift. The chunk boundaries mean pair validation must include adjacent chunks.
- Repeated VF blocks are intentionally regular. Bulk edits or generator changes can create copy/paste-looking mistakes that compile but route a field to the wrong virtual-function prefix.
- Reserved fields, such as `DEVICE_STATUS2__RESERVED`, still define masks and shifts. Consumers must avoid treating their presence as permission to write arbitrary reserved bits.
- Error-status fields often have write-one-to-clear or hardware-owned behavior in PCIe config space. This header does not encode access policy, so read/modify/write helpers must apply hardware-specific rules elsewhere.
- `L`-suffixed constants are used for 16-bit and 32-bit masks. Consumers should use unsigned-width-safe operations when combining masks with shifted values.

## Unresolved Cross-Chunk References

- The first visible line is only `BIF_CFG_DEV0_EPF0_VF6_1_LINK_CNTL__DRS_SIGNALING_CONTROL_MASK`; the corresponding `LINK_CNTL` comment and earlier shift/mask definitions are in the previous chunk.
- The chunk begins after the start of the `VF6_1` address block, so the full `VF6_1` PCI config header fields are outside this range.
- The chunk ends at `BIF_CFG_DEV0_EPF0_VF9_1_PCIE_UNCORR_ERR_STATUS__DLP_ERR_STATUS_MASK`; the remaining masks for that status register and the following `VF9_1` AER mask/severity/correctable/log/ARI/RTR fields are in the next chunk.
- Register offsets, base indices, include guards, and any higher-level accessor macros are outside this slice and must be resolved from neighboring generated headers and AMDGPU source files.
- The generator input that proves whether all VF instances should be identical is not visible here; this report infers repetition from the generated macro pattern in the requested lines.


### chunk_3f89dee318e4_0031 lines 74081-76498

# Chunk Research: chunk_3f89dee318e4_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 74081-76498

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for bit positions and bit masks in PCI/PCIe configuration-space registers under `BIF_CFG_DEV0_EPF0_*` virtual-function address blocks.

The range is data-only. It has no structs, enums, functions, inline helpers, or executable statements. It starts inside the `BIF_CFG_DEV0_EPF0_VF9_1_PCIE_UNCORR_ERR_STATUS` mask definitions, covers the tail of VF9 advanced-error-reporting fields, complete repeated field maps for VF10, VF11, and VF12, then begins VF13 and ends inside the `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` mask definitions.

Visible address-block markers in this chunk are:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named like `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` and `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.
- `__SHIFT` constants define the low bit position of a register field. `*_MASK` constants define the field mask in the register's native width.
- This chunk contains 2,140 visible `#define` directives. By prefix, there are 184 VF9 macros, 638 VF10 macros, 638 VF11 macros, 638 VF12 macros, and 42 VF13 macros.
- VF10, VF11, and VF12 expose the same repeated PCI configuration register field layout. The repetition is intentional and represents separate virtual-function register blocks, not duplicate API declarations.

Major visible register families include:

- PCI config header fields: vendor/device ID, command, status, revision/programming interface/subclass/base class, cache line, latency, header/BIST, BARs 1-6, CardBus CIS pointer, adapter/subsystem IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability-list headers, device capability/control/status, link capability/control/status, second-generation device and link capability/control/status registers.
- MSI/MSI-X fields: MSI capability header and message control, message address/data/mask/pending registers including 64-bit variants, MSI-X capability/header, table BIR/offset, and PBA BIR/offset.
- Vendor-specific PCIe extended capability fields: extended capability list header, VSEC header, and two full-width scratch registers.
- Advanced Error Reporting fields: AER extended capability header, uncorrectable error status/mask/severity bits, correctable error status/mask bits, AER capability/control, header logs 0-3, and TLP prefix logs 0-3.
- ARI and RTR fields: ARI extended capability list, ARI capability/control fields, RTR extended capability list, and reset/DL-up/FLR/D3hot-to-D0 timing data.

## Control Flow

There is no runtime control flow in this chunk. The constants are consumed through macro expansion by driver code that reads, writes, masks, or updates NBIO registers.

The typical consuming flow is:

1. A source file includes `nbio_4_3_0_offset.h` for register addresses and `nbio_4_3_0_sh_mask.h` for field positions.
2. Register helper macros paste or reference a register-field name to obtain the `__SHIFT` and `*_MASK` constants.
3. Consumers extract fields with `(value & MASK) >> SHIFT` or compose writes by shifting a field value and applying the mask.
4. The paired offset header supplies the register location; this header supplies only the bitfield layout.

Incorrect values here can change control flow indirectly by making later driver branches observe the wrong PCIe state, configure the wrong capability bits, fail to mask an interrupt/error source, or write a field into the wrong bit position.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- The constants describe hardware-visible state in NBIO virtual-function PCI/PCIe configuration blocks.
- Consumer reads can interpret PCI command/status bits, PCIe device/link capability and status, MSI/MSI-X state, AER error status, ARI controls, and readiness timing fields using these masks.
- Consumer writes can alter hardware state when using the masks for command bits, PCIe device/link controls, MSI/MSI-X enable/mask fields, AER masks/severity/control fields, ARI controls, or RTR timing-valid fields.
- The repeated VF10/VF11/VF12 field layout means state is instance-specific even when field names and bit positions are identical. A correct field mask still affects the wrong virtual function if paired with the wrong offset macro from the companion offset header.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- The companion address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`; it defines where these register fields live.
- Related generated defaults live in NBIO default headers such as `nbio_6_1_default.h`, which show the same style of per-VF PCI config register defaults for neighboring NBIO generations.
- Runtime access depends on AMDGPU register helpers and NBIO/SMU code paths that combine offsets, masks, and shifts for MMIO or indirect PCIe configuration-space operations.
- PCIe semantic dependencies are external to this header: the field names mirror PCI/PCIe capability, MSI/MSI-X, Advanced Error Reporting, ARI, and readiness-time-reporting definitions.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift can compile cleanly while extracting or modifying the wrong hardware bits.
- Shift/mask pairs must remain consistent. For single-bit fields, `MASK` should equal `1 << SHIFT`; for multi-bit fields, the mask width and low bit must match the documented field.
- Token-pasting and generated-register users depend on exact macro spelling, including the VF instance number, `_1_` segment, register name, field name, and `__SHIFT`/`_MASK` suffix conventions.
- Repeated VF blocks are intentionally near-identical. Manual edits risk introducing a one-instance-only mismatch that is hard to detect by normal compilation.
- The chunk begins mid-register group. The missing preceding VF9 `PCIE_UNCORR_ERR_STATUS` shift definitions and first mask line are not local errors.
- The chunk ends mid-register group. The rest of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` and later VF13 register fields are outside this range.
- Some masks are full-width (`0xFFFFFFFFL`) or 16-bit/8-bit values depending on the PCI config register width. Width changes are part of the ABI with hardware and should not be normalized mechanically.
- Because this is generated hardware-description content, regeneration from the authoritative register database is safer than hand-editing individual constants.

## Unresolved Cross-Chunk References

- Lines before 74081 contain the start of VF9 `PCIE_UNCORR_ERR_STATUS`, including earlier shifts and at least the first mask definition for that register.
- Lines after 76498 contain the remainder of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, subsequent VF13 PCI config registers, and later generated blocks in the same include guard.
- The companion `nbio_4_3_0_offset.h` is required to map these field definitions to concrete register addresses.
- The default/reset values for these registers are outside this chunk and may live in separate generated NBIO default headers.
- Runtime behavior is outside this header in NBIO, SMU, PCIe error-handling, interrupt, and register-helper code. This chunk only supplies field constants to those paths.
- The hardware register generator or source database that explains exact per-field availability, reserved bits, and VF block ordering is not visible in this source range.


### chunk_0733f6f1f1d3_0032 lines 76499-78926

# Chunk Research: chunk_0733f6f1f1d3_0032

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 76499-78926

## Scope

This chunk is a preprocessor macro slice of the generated AMD NBIO 4.3.0 register field header. It contains no C functions, types, inline helpers, conditionals, or executable statements. The exposed API is the set of `#define` symbols naming bit shifts and masks for PCI/PCIe configuration-space register fields.

The range starts in the middle of the `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` register mask list, covers the rest of the `BIF_CFG_DEV0_EPF0_VF13_1` virtual-function block, fully covers `BIF_CFG_DEV0_EPF0_VF14_1` and `BIF_CFG_DEV0_EPF0_VF15_1`, and then begins the `BIF_CFG_DEV0_EPF1_1` physical-function block through part of its `LINK_CNTL` masks.

## APIs And Symbols

The API surface is approximately 2,142 macro definitions. Each field generally has paired symbols:

- `...__FIELD__SHIFT`: bit offset for encoding or decoding a register field.
- `...__FIELD_MASK`: bit mask for isolating the field.

The visible register groups are:

- Tail of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, then VF13 config header and capability fields: revision, class code, cache/latency/header/BIST, BARs, CIS pointer, adapter IDs, ROM base, capability pointer, interrupt routing, min/max latency, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific extended capability, AER, ARI, and RTR timing data.
- Full `BIF_CFG_DEV0_EPF0_VF14_1` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf14_bifcfgdecp`, with the same virtual-function PCIe capability shape as VF13.
- Full `BIF_CFG_DEV0_EPF0_VF15_1` block under address block `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, again mirroring VF13/VF14.
- Beginning of `BIF_CFG_DEV0_EPF1_1` under address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, covering base PCI config fields, vendor capability list, writable adapter ID, PMI capability/status-control fields, PCIe capability/device fields, link capability, and the first part of link control.

Notable field families:

- PCI command/status: I/O, memory, bus-master, SERR, interrupt disable, readiness, capability list, abort/parity/error flags.
- Identification/classification: vendor/device ID, revision ID, programming interface, subclass, base class, header type.
- Resource registers: six BAR masks, ROM base with validation fields, CardBus CIS pointer, subsystem/vendor IDs.
- PCIe device/link capability: max payload/read request, FLR, relaxed ordering, no-snoop, completion timeout, atomic operations, LTR, OBFF, link speed/width, ASPM/PM support, link bandwidth notifications.
- Interrupt capabilities: MSI and MSI-X capability list/control, MSI message address/data/mask/pending registers, MSI-X table and PBA offsets/BIR fields.
- Error reporting: AER uncorrectable status/mask/severity, correctable status/mask, advanced error capability/control, TLP header logs, and TLP prefix logs.
- Virtualization-related capability fragments: ARI enhanced capability/list/cap/control fields.
- Reset timing data: RTR reset, data-link-up, FLR, D3hot-to-D0 timing, plus valid bit.

## Control Flow

There is no runtime control flow in this chunk. Inclusion-time behavior is purely textual C preprocessing: downstream code can reference these macros when composing register read/modify/write operations or decoding register values.

The only ordering dependency visible in the text is structural: comment headers group fields by register, and address-block comments delimit generated register namespaces. The compiler does not enforce those groups.

## State Model

No storage is declared or mutated here. The macros describe hardware register state external to this file:

- `_SHIFT` values indicate where a field begins inside a 16-bit or 32-bit PCI config register.
- `_MASK` values indicate the field width and legal bit positions.
- Some mask names are semantically status bits, enables, controls, capabilities, or log data, but this header does not define read/write policy, reset values, side effects, or access width.

The repeated VF13/VF14/VF15 layouts imply three adjacent SR-IOV-style virtual function PCIe config spaces with consistent field encodings. The later EPF1 block is a separate endpoint-function namespace and has a different early capability layout, including vendor and PMI capability registers before its PCIe capability block.

## Dependencies

This chunk depends on the surrounding generated header conventions:

- Symbol naming follows `BIF_CFG_DEV0_EPF..._REGISTER__FIELD_(SHIFT|MASK)`.
- It must be included by C sources that know the corresponding register addresses from companion offset/header files; this file only provides field shifts and masks.
- Consumers likely combine these symbols with AMD register access helpers and Linux DRM AMDGPU NBIO/PCIe setup code elsewhere in the tree.
- Correct interpretation depends on PCI/PCIe config-space semantics, especially MSI/MSI-X, PCIe capability structures, AER, ARI, and power-management capability layouts.

There are no local includes, macro functions, or definitions in this slice that calculate values from other macros.

## Risks

- The range begins mid-register at line 76499: `BIF_CFG_DEV0_EPF0_VF13_1_STATUS` shift definitions and earlier masks are outside this chunk. Any per-register summary for VF13 status needs the preceding chunk.
- The range ends mid-register at line 78926: `BIF_CFG_DEV0_EPF1_1_LINK_CNTL` continues after this chunk, so this report cannot claim the full EPF1 link-control field set.
- Because these are generated constants, manual edits are high risk. A single wrong mask or shift would silently corrupt hardware register programming or decoding in consumers.
- Several registers expose control bits with hardware side effects when written by consumers, such as `INITIATE_FLR`, link disable/retrain, MSI/MSI-X enables, error masks, ECRC controls, and PME controls. The header itself does not encode safety sequencing.
- The repeated VF13/VF14/VF15 blocks are nearly identical; copy-generation drift would be hard to catch visually without comparing against the authoritative register database or adjacent generated headers.
- Numeric suffixes like `1` and prefixes like `EPF0_VF15` are part of the hardware namespace. Consumers must not infer equivalence across EPF0 virtual functions and EPF1 physical function without checking matching address definitions.

## Unresolved Cross-Chunk References

- Preceding chunk: needed for the start of `BIF_CFG_DEV0_EPF0_VF13_1_STATUS`, likely including the register comment and the earlier `_SHIFT` definitions/masks for readiness, interrupt status, capability-list, PCI 66 MHz capability, and possibly command/device identification fields for VF13.
- Following chunk: needed for the remainder of `BIF_CFG_DEV0_EPF1_1_LINK_CNTL`, and likely subsequent EPF1 link status, PCIe extended capability, interrupt, vendor-specific, and error-reporting registers.
- Companion address/offset header: required to map these field masks to actual register offsets. This chunk only states bit positions.
- Runtime consumers: register access code elsewhere determines whether fields are read-only, write-one-to-clear, write-one-to-set, or require protected sequencing. None of that policy is visible in this macro-only slice.


### chunk_6525819174a7_0033 lines 78927-81381

# Chunk Research: chunk_6525819174a7_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 78927-81381

## Scope

This chunk is a middle slice of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for bitfield positions and masks in PCIe/NBIO BIF configuration registers under `BIF_CFG_DEV0_EPF*_1_*` names.

The range is data-only header content. It has no functions, structs, enums, typedefs, inline helpers, or executable statements. The visible content is 2,129 `#define` lines grouped by 322 register/block comments. It starts in the middle of `BIF_CFG_DEV0_EPF1_1_LINK_CNTL` masks, covers the later part of the `EPF1_1` register map, all visible `EPF2_1` register groups in this slice, and starts `EPF3_1`, ending in the middle of `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2`.

## APIs And Data Defined

- The public API surface is a generated macro namespace: `BIF_CFG_DEV0_EPF<n>_1_<REGISTER>__<FIELD>__SHIFT` and `BIF_CFG_DEV0_EPF<n>_1_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the bit position used when extracting or inserting a field.
- `_MASK` macros define the bit mask used by AMD register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, and related read/modify/write paths.
- Values use literal hexadecimal constants with an `L` suffix for masks and plain hex constants for shifts.
- The macros are not self-contained register addresses. They must be paired with the matching `nbio_4_3_0_offset.h` `reg...`/`mm...` symbols and SOC15/NBIO accessors to locate hardware registers.

Major visible register families:

- `EPF1_1` continuation: tail masks for `LINK_CNTL`; `LINK_STATUS`; PCIe `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`; MSI and MSI-X capability fields; vendor-specific and device-serial enhanced capabilities; Advanced Error Reporting status/mask/severity/capability/header-log/TLP-prefix fields; enhanced BAR capability/control groups; power-budgeting and Dynamic Power Allocation fields; secondary PCIe/lane equalization controls for lanes 0-15; ACS, PASID, multicast, LTR, ARI, SR-IOV, VF resize BAR, and RTR fields.
- `EPF2_1` full visible block: starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`; includes standard PCI configuration identity/class/header/BAR/ROM/capability-pointer fields; PM capability/status; PCIe capability, device control/status, link capability/control/status, version-2 PCIe capability/control/status groups; MSI/MSI-X; vendor-specific enhanced capability; AER; enhanced BAR; power budgeting; DPA; ACS; PASID; ARI; and RTR fields.
- `EPF3_1` beginning: starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`; covers standard PCI identity/class/header/BAR/ROM/capability-pointer fields, PM capability/status, early PCIe capability, device capability/control/status, link capability/control/status, and the first `DEVICE_CAP2` shift macros.

Examples of field categories represented in this chunk include:

- PCI command/status bits such as memory access enable, bus mastering, parity/SERR behavior, interrupt disable, capability-list presence, and abort/error status.
- PCIe link state and control bits such as current speed, negotiated width, retrain/link disable, common clock, autonomous bandwidth status, ASPM/PM controls, link bandwidth notifications, and DRS signaling.
- Capability flags for completion timeouts, ARI, AtomicOps, ID-based ordering, LTR, OBFF, 10-bit tags, end-to-end TLP prefixes, emergency power reduction, and FRS.
- Error-reporting fields for uncorrectable and correctable PCIe AER conditions, severity policy, first-error pointer, ECRC generation/checking, multiple-header recording, and TLP prefix logs.
- Virtualization and isolation controls such as ACS, PASID, ARI, SR-IOV VF counts/strides/BARs, multicast controls, and VF resize BAR controls.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow indirectly through compiled C code that reads, writes, or updates NBIO PCIe configuration registers.

The typical consuming flow is:

1. A C file includes `nbio_4_3_0_offset.h` and `nbio_4_3_0_sh_mask.h`.
2. The caller reads a register with a SOC15/NBIO accessor or prepares a register value for write.
3. Helper macros use the generated field name to paste together `...__SHIFT` and `..._MASK`.
4. The resulting value controls hardware state such as PCI command enables, link control, interrupt/MSI state, error reporting, BAR sizing, power management, or virtualization features.

Bad shift or mask data can therefore redirect a later bit operation inside the correct register, which is a different failure mode from a bad offset. A wrong offset targets the wrong register; a wrong shift/mask targets the wrong field within an otherwise valid register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants become compile-time data for field extraction and insertion.
- Hardware state affected by consumers includes PCI configuration identity and BAR metadata, command/status bits, power-management status/control, PCIe link status/control, MSI/MSI-X message configuration, AER error status/masking/severity, power-budget/DPA state, ACS/PASID/ARI/SR-IOV virtualization state, and RTR data fields.
- Read-only capability fields and writable control/status fields share the same macro format. The header does not encode access permissions, side effects, write-one-to-clear behavior, or reset values.
- The macro namespace is stateful only in the preprocessor sense: exact names are part of the ABI between generated headers and token-pasting register helper macros.

## Dependencies

- Direct include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- The matching offset/address definitions are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`.
- Consumer code depends on AMDGPU register helpers and macros such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15_PREREG`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- The constants are tied to the NBIO 4.3.0 ASIC register contract. Similar generated headers, such as `nbio_7_7_0_sh_mask.h`, contain homologous PCIe configuration fields but are not interchangeable.
- Correct use also depends on Linux PCI/PCIe semantics for the represented capability structures, especially AER, MSI/MSI-X, ACS, PASID, ARI, SR-IOV, LTR, and power-management fields.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. One wrong bit position or mask can silently corrupt register programming while still compiling cleanly.
- Macro names are generated API. Renaming `BIF_CFG_DEV0_EPF2_1_PCIE_SRIOV_*`-style symbols, changing instance numbers, or changing field suffixes can break token-pasting consumers.
- Several fields are multi-bit masks and must remain aligned with their shift values, for example payload size, link width, completion timeout ranges, OBFF modes, DRS signaling, AER first-error pointers, BAR sizes, VF counts, and page sizes.
- Some status fields may be write-one-to-clear or hardware-updated in the real register, but this chunk does not encode that. Consumers must use register documentation or driver conventions before writing masks back.
- The repeated `EPF1_1`, `EPF2_1`, and `EPF3_1` shapes are similar enough that copy/regeneration errors can compile but affect a different function's configuration space.
- Chunk-local completeness checks must account for boundary splits. This range starts after the `EPF1_1_LINK_CNTL` shift macros and early masks, and ends before the rest of `EPF3_1_DEVICE_CAP2`.
- Because the file is generated, manual edits are risky unless synchronized with the source register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 78927 contain the start of `BIF_CFG_DEV0_EPF1_1_LINK_CNTL`, including the register comment, all shifts, and early masks through `CLOCK_POWER_MANAGEMENT_EN_MASK`.
- Lines after 81381 contain the remaining `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2` shifts and masks, followed by later `EPF3_1` PCIe capability/control groups.
- The source chunk does not include the top-level include guard, license, generator metadata if any, or the closing `#endif`.
- Field usage cannot be fully traced from this header alone; consumers often refer to fields through token-pasting helper macros, so direct text searches may undercount usage.
- Access permissions, reset values, and side-effect behavior are not present in this mask header and must be resolved from hardware documentation, generated metadata, or consuming driver code.


### chunk_a92aed168f03_0034 lines 81382-82050

# Chunk Research: chunk_a92aed168f03_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`
Line range: 81382-82050

## Scope

This chunk is the tail of the generated NBIO 4.3.0 shift/mask header. It contains C preprocessor constants for PCIe configuration-space register fields, almost entirely under the `BIF_CFG_DEV0_EPF3_1_*` prefix, followed by one `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL` mask and the file's closing `#endif`.

The chunk starts mid-register: lines 81382-81414 continue `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2`, but the earliest `DEVICE_CAP2` field shifts are outside this chunk.

## APIs and Exposed Constants

There are no functions, structs, inline helpers, or callable APIs here. The public surface is a set of `#define` constants naming bit shifts and bit masks for hardware register fields.

The macros follow the generated AMD register-header convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- Capability-list registers use `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Full-register data/log fields commonly use shift `0x0` and masks such as `0xFFFFFFFFL`, `0xFFFFL`, or `0xFFL`.

Major register groups in this chunk:

- PCIe device capabilities/control/status: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`.
- PCIe link second capability/control/status: `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI and MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific enhanced capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, `PCIE_VENDOR_SPECIFIC1`, `PCIE_VENDOR_SPECIFIC2`.
- Advanced Error Reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header logs, and TLP prefix logs.
- Resizable BAR capability/control fields for BAR1 through BAR6 under `PCIE_BAR*`.
- Power Budgeting fields under `PCIE_PWR_BUDGET_*`.
- Dynamic Power Allocation fields under `PCIE_DPA_*`, including substate power allocation entries 0 through 7.
- Access Control Services fields under `PCIE_ACS_*`.
- PASID, ARI, and Readiness Time Reporting fields under `PCIE_PASID_*`, `PCIE_ARI_*`, and `PCIE_RTR_*`.
- Standalone `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL__LC_RX_L0S_STANDBY_EN_MASK` at line 82048.

## Control Flow

This chunk has no runtime control flow. Its only compile-time control-flow element is the closing `#endif` at line 82050, which terminates an include guard or conditional opened earlier in the file.

Consumers are expected to combine these constants with register reads/writes, for example by masking a register value and shifting it by the corresponding `__SHIFT`, or by constructing values to write into hardware configuration registers. No such read/write logic is present in this chunk.

## State Modeled

The macros model state encoded in PCIe/NBIO hardware registers for endpoint function `DEV0_EPF3_1`:

- Negotiated and supported PCIe features: completion timeout, ARI forwarding, AtomicOp, LTR, TPH, OBFF, ten-bit tags, end-to-end TLP prefixes, emergency power reduction, FRS, DRS, crosslink, and link equalization.
- Interrupt programming state: MSI enable/multiple-message configuration, 64-bit MSI support, MSI mask/pending bits, MSI-X table size, MSI-X function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- AER state: uncorrectable/correctable status bits, masks, severities, ECRC controls, multiple-header-recording controls, first-error pointer, TLP header logs, and TLP prefix logs.
- BAR capability and control state: supported BAR sizes, selected BAR index, total BAR count, programmed BAR size, and upper supported-size bits for BAR1-BAR6.
- Power-management capability state: power budget data selection, base power, scale, PM state/substate, type, power rail, DPA substates, DPA transition latency, and DPA substate power allocation.
- Isolation/translation capability state: ACS capability/control, PASID capability/control, ARI capability/control, and RTR timing data.

## Dependencies

This file fragment depends on no local declarations in the C language sense; all definitions are literals. Semantic dependencies are external:

- Correctness depends on the NBIO 4.3.0 hardware register specification and on matching offset/address macros, likely in sibling generated register headers.
- Driver code that includes this header depends on exact macro spelling and generated field layout.
- The `CAP_ID`/`CAP_VER`/`NEXT_PTR` constants participate in PCIe enhanced capability traversal, but the traversal logic is outside this chunk.
- The `DEVICE_CAP2` block is incomplete within the chunk; its first fields are in the previous chunk.
- The trailing `PCIE_LC_RXRECOVER_RXSTANDBY_CNTL__LC_RX_L0S_STANDBY_EN_MASK` only defines a mask here. A matching shift macro or related register address definition is outside this visible range if it exists.

## Risks and Edge Cases

- This is generated hardware interface data. A single wrong bit position or mask can produce silent hardware misconfiguration, especially for AER masks/severities, ACS isolation controls, PASID/ARI enablement, MSI/MSI-X programming, and power-management fields.
- Some identifiers naturally contain repeated suffixes such as `...ERR_MASK__..._MASK_MASK`; these look odd but are generated from a register named `*_MASK` and a field named `*_MASK`. Consumers should not "simplify" these names manually.
- Multi-bit fields require both masking and shifting. Using a mask as a shifted value, or writing an unshifted value directly into fields such as `OBFF_EN`, `SUPPORTED_LINK_SPEED`, BAR size fields, ACS target-access controls, or power-budget fields, would corrupt neighboring bits.
- Several status fields in AER and link status registers may have clear-on-write or hardware-latched semantics in real hardware. This header does not encode access type, reset values, or side effects.
- The chunk ends with the file-level `#endif`; adding definitions after line 82050 would place them outside the guarded header unless the guard structure is changed elsewhere.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF3_1_DEVICE_CAP2` begins before line 81382, so earlier shifts for fields such as completion timeout, ARI, AtomicOp, and CAS128 are not visible here even though their masks are present.
- The include guard or conditional opened before this range is not visible; only its closing `#endif` appears at line 82050.
- Register address/offset definitions for these field masks are not present in this `_sh_mask.h` chunk and must be resolved from companion ASIC register headers.
- Any accessor macros or helper functions that apply these masks and shifts are outside this chunk.

