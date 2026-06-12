# Research: sources/linux/drivers/scsi/qla4xxx/ql4_nx.h

## Purpose
This header defines the register, address-map, state, interrupt, flash, and minidump template contract used by the qla4xxx 8xxx/NX support code. It is mainly a hardware description layer for QLA82xx-style adapters: it names CRB spaces, CAM RAM registers, PCI semaphore registers, ROMUSB registers, MIU test-agent registers, PCI interrupt registers, shared IDC states, and minidump entry formats.

The header does not implement behavior. Its job is to give implementation files stable symbolic names and packed C structures for programming firmware startup, flash access, reset coordination, memory windows, interrupts, and diagnostic minidump capture.

## Important APIs/data structures
The most important register constants are `CRB_CMDPEG_STATE`, `CRB_RCVPEG_STATE`, `CRB_DMA_SHIFT`, and `CRB_TEMP_STATE`, which are used for firmware initialization handshakes, DMA configuration, and temperature state. Handshake values include `PHAN_INITIALIZE_FAILED`, `PHAN_INITIALIZE_COMPLETE`, `PHAN_INITIALIZE_ACK`, and `PHAN_PEG_RCV_INITIALIZED`. Temperature helper macros split and compose encoded temperature words.

The CRB map is defined by hub and agent address constants such as `QLA82XX_HW_H*_CH_HUB_ADR`, `QLA82XX_HW_*_CRB_AGT_ADR`, `QLA82XX_HW_PX_MAP_CRB_*`, and `QLA82XX_HW_CRB_HUB_AGT_ADR_*`. These feed `QLA82XX_PCI_CRB_WINDOW()` and the derived `QLA82XX_CRB_*` base macros for major hardware blocks such as CAM, NIU, PCIE, PEG, QDR, DDR, ROMUSB, RPMX, SQM, SRE, TIMER, XDMA, I2C, OCM0, and SMB.

The memory map is captured by address-range constants such as `QLA8XXX_ADDR_DDR_NET`, `QLA8XXX_ADDR_OCM0`, `QLA8XXX_ADDR_OCM1`, `QLA8XXX_ADDR_QDR_NET`, and `QLA82XX_P*_ADDR_*_MAX`, along with PCI aperture constants such as `QLA82XX_PCI_CRBSPACE`, `QLA82XX_PCI_DIRECT_CRB`, `QLA82XX_PCI_CAMQM`, `QLA82XX_PCI_DDR_NET`, and `QLA82XX_PCI_QDR_NET`. `QLA8XXX_ADDR_IN_RANGE()` is the shared predicate for range checks.

Key data structures are `struct crb_128M_2M_sub_block_map`, `struct crb_128M_2M_block_map`, and `struct crb_addr_pair` for CRB translation and ROM replay data. Minidump data structures include `struct qla8xxx_minidump_entry_hdr`, `struct qla8xxx_minidump_entry_crb`, `struct qla8xxx_minidump_entry_cache`, `struct qla8xxx_minidump_entry_rdocm`, `struct qla8xxx_minidump_entry_rdmem`, `struct qla8xxx_minidump_entry_rdrom`, `struct qla8xxx_minidump_entry_mux`, and `struct qla8xxx_minidump_entry_queue`.

The IDC and state-machine constants are `QLA8XXX_DEV_COLD`, `QLA8XXX_DEV_INITIALIZING`, `QLA8XXX_DEV_READY`, `QLA8XXX_DEV_NEED_RESET`, `QLA8XXX_DEV_NEED_QUIESCENT`, `QLA8XXX_DEV_FAILED`, `QLA8XXX_DEV_QUIESCENT`, `MAX_STATES`, `QLA82XX_IDC_VERSION`, `ROM_DEV_INIT_TIMEOUT`, and `ROM_DRV_RESET_ACK_TIMEOUT`. `enum qla_regs` gives indices for abstracted direct-register accessors.

## Control flow
The header's definitions support several implementation flows. Firmware startup code reads and writes `CRB_CMDPEG_STATE`, `CRB_RCVPEG_STATE`, ROMUSB reset/status registers, PEG halt registers, and `QLA82XX_ROMUSB_GLB_PEGTUNE_DONE` to clear stale state, replay ROM initialization data, start firmware, and wait for command and receive PEG readiness.

CRB access flow uses `QLA82XX_PCI_CRBSPACE`, `QLA82XX_CRB_MAX`, `QLA82XX_PCI_CRB_WINDOWSIZE`, block map structures, and the `QLA82XX_CRB_*` base macros to translate large internal register offsets into the 2 MiB PCI mapping used by the driver. CRB hub/agent mapping constants are paired with the C file's transformation table to decode ROM-provided internal CRB addresses before writing them through PCI.

Memory read/write flow uses the DDR, OCM, and QDR address-range constants plus MIU test-agent register offsets. The implementation programs `MIU_TEST_AGT_ADDR_LO`, `MIU_TEST_AGT_ADDR_HI`, `MIU_TEST_AGT_WRDATA*`, and `MIU_TEST_AGT_CTRL`, then polls `MIU_TA_CTL_BUSY` before reading `MIU_TEST_AGT_RDDATA*`.

Reset and multi-function coordination flow uses CAM RAM registers `QLA82XX_CRB_DRV_ACTIVE`, `QLA82XX_CRB_DEV_STATE`, `QLA82XX_CRB_DRV_STATE`, `QLA82XX_CRB_DRV_SCRATCH`, `QLA82XX_CRB_DEV_PART_INFO`, and `QLA82XX_CRB_DRV_IDC_VERSION`. PCI semaphores `PCIE_SEM2_*`, `PCIE_SEM5_*`, and `PCIE_SEM7_*` define separate lock paths for flash/ROM access, IDC shared-state access, and CRB-window access.

Minidump control flow is data-driven by entry types such as `QLA8XXX_RDCRB`, `QLA8XXX_RDMUX`, `QLA8XXX_QUEUE`, `QLA8XXX_RDOCM`, `QLA8XXX_L1*`, `QLA8XXX_L2*`, `QLA83XX_POLLRD`, `QLA83XX_RDMUX2`, `QLA83XX_POLLRDMWR`, `QLA8044_RDDFE`, `QLA8044_RDMDIO`, `QLA8044_POLLWR`, `QLA8XXX_RDROM`, `QLA8XXX_RDMEM`, `QLA8XXX_CNTRL`, and `QLA8XXX_RDEND`. Control-entry opcode flags define write, read/write, AND, OR, poll, saved-state read, saved-state write, and saved-state modify operations.

## Dependencies
This header depends on standard kernel integer types and bit macros being available through the including driver headers. Many macros assume `BIT_31` and hardware flash layout constants are defined elsewhere. The minidump and register structures are consumed by code that has access to `struct scsi_qla_host`, qla4xxx direct/indirect register operations, mailbox commands, and firmware dump template headers.

The constants are tightly coupled to QLA82xx/NX hardware. They encode PCI CRB aperture sizes, hub/agent IDs, CAM RAM offsets, MIU register offsets, PCIE semaphore offsets, ROMUSB offsets, legacy interrupt target/status/mask register offsets, and firmware minidump entry numbers. Changes in firmware or ASIC register layout would require coordinated changes here and in the implementation code.

The interrupt macros depend on `struct qla4_8xxx_legacy_intr_set` being defined in another qla4xxx header. `QLA82XX_LEGACY_INTR_CONFIG` initializes one legacy interrupt descriptor per PCI function with function-specific vector, target-status, target-mask, and MSI-trigger register addresses.

## Integration points
`ql4_nx.c` is the main consumer. It uses these definitions to translate CRB addresses, program ROMUSB flash reads, perform MIU agent memory transactions, coordinate IDC locks, manage device-state transitions, mask/unmask interrupts, parse minidump templates, and replay ROM CRB initialization pairs.

The firmware/flash layout code integrates through constants such as `QLA82XX_BDINFO_MAGIC`, `FW_SIZE_OFFSET`, ROMUSB register offsets, and MIU write-data upper registers. The reset and boot code integrates through PEG halt/status registers, CAM RAM shared-state registers, and firmware handshake values.

The SCSI driver initialization path indirectly integrates with this header through `enum qla_regs`, which gives abstract indices for direct register accessors. Later adapter families reuse parts of the 8xxx naming scheme, so the minidump entry constants include QLA83xx and QLA8044 entry types even though the header name is `ql4_nx.h`.

## Risks
The file is mostly constants, so the main risk is silent mismatch with hardware or firmware. A wrong CRB map value, hub/agent ID, register offset, device-state code, or minidump entry layout would compile cleanly but drive reads and writes to the wrong hardware block. Duplicate or aliasing definitions also require care; for example, some CRB map names intentionally alias other map entries, and the implementation must understand those aliases.

Endianness and layout expectations are implicit. Minidump structures are parsed from firmware templates and then converted in selected implementation paths with `le32_to_cpu()` or `cpu_to_le32()`. If firmware layout packing differs from these C structure definitions, dump parsing can skip entries, overrun expected capture sizes, or collect misleading diagnostic data.

The IDC state constants form a shared ABI among drivers/functions. Incompatible interpretation of `QLA8XXX_CRB_DRV_ACTIVE`, `QLA8XXX_CRB_DRV_STATE`, or `QLA8XXX_CRB_DRV_IDC_VERSION` can break reset coordination. Similarly, semaphore register constants are shared synchronization primitives; incorrect use can deadlock flash, IDC, or CRB-window access.

Interrupt macros are function-indexed and hardware-specific. Selecting the wrong target status or mask register for a function can leave interrupts unacknowledged, masked, or delivered to the wrong path. Minidump opcode flags are bit fields, so combining them incorrectly in firmware templates can produce unexpected writes, polls, or saved-state mutations.

## Test/build signals
Build signals include successful preprocessing of all CRB, ROMUSB, MIU, interrupt, and minidump macros with the qla4xxx driver headers, no duplicate-definition warnings that indicate accidental macro drift, and no structure-field mismatches in the C file's minidump casts. Because most definitions are compile-time constants, build success mainly verifies symbol availability rather than behavioral correctness.

Runtime signals include correct firmware handshake states, successful CRB-window translations, successful ROM fast reads, valid FLT/FDT discovery, correct IDC state transitions, expected interrupt mask behavior for each function, and minidump parsing with collected plus skipped bytes matching the expected dump size. Hardware diagnostics should pay close attention to CRB-window read-back mismatches, MIU test-agent timeouts, reset acknowledgement timeouts, and minidump entry skips because those are common symptoms of stale or incorrect constants.
