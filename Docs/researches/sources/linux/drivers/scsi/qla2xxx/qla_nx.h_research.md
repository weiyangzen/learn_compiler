# Research: sources/linux/drivers/scsi/qla2xxx/qla_nx.h

## Purpose

`qla_nx.h` is the hardware definition header for the QLogic 82xx/8xxx adapter family used by the qla2xxx Fibre Channel/FCoE driver. It gives the rest of the driver stable symbolic names for Phantom/PEG initialization states, CRB address windows, PCI/PCIe interrupt registers, flash layout constants, firmware image metadata, SCSI/FCP data structures, and minidump template formats.

The file is not an executable implementation unit. Its main role is to centralize adapter-specific register offsets and binary layout contracts so code such as the reset, firmware, interrupt, flash, and minidump paths can use named fields instead of hard-coded addresses.

## Important APIs/Data Structures

- Phantom and device state constants: `PHAN_INITIALIZE_FAILED`, `PHAN_INITIALIZE_COMPLETE`, `PHAN_INITIALIZE_ACK`, and the shared `QLA8XXX_DEV_*` enum describe firmware/adapter lifecycle states consumed by 82xx and 8044 paths.
- CRB address macros: `QLA82XX_CRB_BASE`, `QLA82XX_REG()`, hub agent IDs, `QLA82XX_HW_CRB_HUB_AGT_ADR_*`, and `QLA82XX_PCI_CRB_WINDOW()` define the translation from logical hardware blocks to PCI-visible CRB windows.
- Memory-space constants: `QLA82XX_ADDR_DDR_NET`, `QLA82XX_ADDR_OCM0`, `QLA82XX_ADDR_OCM1`, `QLA82XX_ADDR_QDR_NET`, and matching PCI base ranges describe DDR, OCM, QDR, CAM, and direct CRB spaces.
- Interrupt structures and macros: `struct device_reg_82xx`, `struct qla82xx_legacy_intr_set`, `QLA82XX_LEGACY_INTR_CONFIG`, `ISR_*`, and `PCIX_*` define mailbox, host interrupt, MSI, and legacy interrupt register layouts.
- I/O data structures: `struct fcp_cmnd`, `struct dsd_dma`, and `struct ct6_dsd` describe the FCP command buffer and dynamic scatter-gather descriptor bookkeeping used by 82xx-style IOCBs.
- Flash and ROM image metadata: `BRDCFG_START`, `BOOTLD_START`, `IMAGE_START`, `QLA82XX_URI_*`, `struct qla82xx_uri_table_desc`, and `struct qla82xx_uri_data_desc` define flash offsets and unified ROM image directory formats.
- Minidump contracts: `QLA82XX_RDNOP`, `QLA82XX_RDCRB`, `QLA82XX_RDMEM`, `QLA8044_POLLRD`, `QLA8044_POLLRDMWR`, `struct qla82xx_md_template_hdr`, and `struct qla82xx_md_entry_*` define firmware dump template entry types and per-entry payload layouts.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time expansion: implementation files include this header, use macros to derive CRB and PCI addresses, cast firmware-provided template bytes into packed structs, and switch on the enumerated device or minidump entry types.

The device-state enum provides the state-machine vocabulary: callers move from cold or initializing states to ready, reset, quiescent, failed, or unknown states. Minidump entry type constants similarly drive switch-based capture interpreters elsewhere in the driver.

## Dependencies

- Includes `<scsi/scsi.h>` for SCSI/FCP types such as `struct scsi_lun`.
- Assumes Linux kernel integer, endian, list, DMA, and bit macros are available through surrounding qla2xxx includes (`uint32_t`, `__le32`, `dma_addr_t`, `struct list_head`, `BIT_*`).
- Depends on shared qla2xxx naming and constants outside the file for consumers to bind these layouts to `struct qla_hw_data`, `struct scsi_qla_host`, queue objects, and firmware dump buffers.

## Integration Points

- `qla_nx2.c` uses shared pieces from this header indirectly through `qla_def.h`, especially `QLA8XXX_DEV_*`, `PHAN_INITIALIZE_COMPLETE`, `MAX_CTL_CHECK`, temperature helpers, minidump opcodes, and legacy interrupt offsets.
- Reset and firmware-start code relies on `CRB_CMDPEG_CHECK_*` style constants and the PEG state values to decide whether firmware completed initialization.
- Interrupt handling maps `struct device_reg_82xx` over the adapter I/O BAR and uses `HSRX_RISC_INT`, `host_int`, `host_status`, and mailbox arrays.
- Minidump code treats firmware-provided data as instances of the packed `qla82xx_md_*` and related entry structures, so this header is part of the on-flash/on-device ABI.

## Risks

- Register macros are tightly coupled to silicon and firmware contracts; an incorrect address or window mapping can corrupt hardware state or make recovery impossible.
- Several structures are packed binary layouts. Any field-size, endian, or alignment change would break parsing of firmware templates and hardware queues.
- Some macros alias or duplicate names, such as repeated PEG MD definitions, so mechanical refactors need care to avoid changing existing preprocessor behavior.
- The header mixes 82xx and 8044 names because the newer implementation reuses parts of the older register and minidump vocabulary. Removing apparently unused constants can break compile-time consumers in included files.
- There is no local validation in the header; errors appear only through build failures, failed firmware init, interrupt loss, or minidump capture failure.

## Test/Build Signals

- Compile coverage of the qla2xxx driver is the main signal. Type and macro regressions should surface as kernel build failures in files that include `qla_def.h` or this header.
- Runtime signals include correct firmware state transitions to `QLA8XXX_DEV_READY`, functioning legacy/MSI interrupt delivery, successful mailbox completions, and valid minidump capture.
- Flash and ROM image constants are exercised when reading flash layout tables, bootloader/firmware images, VPD, and diagnostic minidump templates.
- Because this file is hardware-definition heavy, meaningful validation generally requires qla2xxx build coverage plus adapter or emulator testing rather than isolated unit tests.
