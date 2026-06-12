# Research: sources/linux/drivers/scsi/qla2xxx/qla_sup.c

## Purpose

`qla_sup.c` is the QLogic/Marvell `qla2xxx` support layer for non-I/O adapter services. It concentrates hardware-adjacent routines that read and modify persistent adapter storage, discover flash layout metadata, parse option-ROM and firmware versions, manage VPD/FCP-priority records, and drive adapter beacon LEDs.

The file supports several hardware families with different register models:

- Legacy 2xxx adapters use word-sized NVRAM and flash registers under `device_reg_2xxx`.
- 24xx/25xx/8xxx/27xx/28xx-class adapters use dword flash access through `device_reg_24xx` plus flash-layout-table metadata.
- 28xx secure-adapter paths add secure-flash update block extraction, flash region validation, semaphore locking, and ROM-reset fallback.

Most functions are thin hardware transactions built from register reads/writes, firmware mailbox helpers, DMA bounce buffers, and adapter-family predicates. The file is therefore a bridge between higher-level driver operations and the exact flash/NVRAM programming protocol required by each adapter generation.

## Important APIs and Data Structures

Primary public entry points in this file include:

- `qla2xxx_get_flash_info()` discovers flash layout, flash descriptor data, IDC timing, and 28xx secure-MCU status.
- `qla2xxx_flash_npiv_conf()` reads NPIV preconfiguration records from flash and creates FC vports.
- `qla2x00_read_nvram_data()`, `qla2x00_write_nvram_data()` operate on legacy serial NVRAM words.
- `qla24xx_read_nvram_data()`, `qla24xx_write_nvram_data()` operate on NVRAM-as-flash windows for 24xx-class adapters.
- `qla25xx_read_nvram_data()`, `qla25xx_write_nvram_data()` read and rewrite the combined VPD/NVRAM flash region.
- `qla2x00_read_optrom_data()`, `qla2x00_write_optrom_data()` access legacy option ROM storage while suspending the adapter.
- `qla24xx_read_optrom_data()`, `qla24xx_write_optrom_data()` access 24xx-class option ROM storage.
- `qla25xx_read_optrom_data()` uses DMA burst reads where possible and falls back to slow reads.
- `qla2x00_get_flash_version()`, `qla82xx_get_flash_version()`, `qla24xx_get_flash_version()` parse boot-code, FCODE, EFI, and firmware versions from flash.
- `qla2xxx_get_vpd_field()` extracts a named VPD field from the cached `ha->vpd` buffer.
- `qla24xx_read_fcp_prio_cfg()` loads and validates flash-resident FCP priority configuration.
- `qla2x00_beacon_*()`, `qla24xx_beacon_*()`, and `qla83xx_beacon_blink()` implement adapter beacon LED behavior.

Important internal helpers and data structures:

- `struct qla_hw_data` is the central hardware context. This file reads and writes many fields: flash/NVRAM offsets, FLT/FDT region offsets, firmware version arrays, VPD pointers, FCP-priority config, flags, lock state, LED state, and firmware options.
- `scsi_qla_host_t` supplies the virtual host context, SCSI host, DPC flags, and `hw` pointer.
- `ha->isp_ops` provides generation-specific callbacks such as `read_optrom`, `write_optrom`, `beacon_blink`, and interrupt control.
- `struct device_reg_2xxx` and `struct device_reg_24xx` are memory-mapped or PIO register layouts used for NVRAM, flash, GPIO, control/status, and HCCR transactions.
- `struct qla_flt_location`, `struct qla_flt_header`, and `struct qla_flt_region` describe the flash layout table and its region records.
- `struct qla_fdt_layout` describes flash chip programming commands, erase command, sector size, write-protection fields, and optional secure-sector commands.
- `struct qla_npiv_header` and `struct qla_npiv_entry` describe preconfigured NPIV virtual ports.
- `struct secure_flash_update_block` is used by 28xx secure flash updates.
- `struct active_regions` selects primary versus secondary image regions for 27xx/28xx firmware version reads.

Key local constants/macros in this file include `FLASH_BLK_SIZE_4K`, `FLASH_BLK_SIZE_32K`, `FLASH_BLK_SIZE_64K`, `NPIV_CONFIG_SIZE`, `RMW_BUFFER_SIZE`, `QLA82XX_IDC_PARAM_ADDR`, and `PIO_REG()`.

## Control Flow

Legacy serial NVRAM access begins with `qla2x00_lock_nvram_access()`, which waits for `NVR_BUSY` to clear and acquires the host semaphore on supported adapters. Reads use `qla2x00_get_nvram_word()`, which builds an `NV_READ_OP` command and sends it through `qla2x00_nvram_request()` bit by bit with `qla2x00_nv_write()`. Writes call `qla2x00_clear_nvram_protection()`, program each word via `qla2x00_write_nvram_word()`, restore protection with `qla2x00_set_nvram_protection()`, and finally unlock access. The write path holds `ha->hardware_lock`.

24xx-style flash reads use `qla24xx_read_flash_dword()`: write a flash address, poll `FARX_DATA_FLAG`, read `flash_data`, convert to little-endian in the bulk caller, and return timeout status on failure. Writes go through `qla24xx_write_flash_dword()`, which writes `flash_data`, sets `FARX_DATA_FLAG`, and polls until the hardware clears it.

Flash discovery is driven by `qla2xxx_get_flash_info()`. It validates the 28xx MCU signature when applicable, calls `qla2xxx_find_flt_start()` to locate the FLT either from adapter defaults or by scanning PCI expansion ROM images, then calls `qla2xxx_get_flt_info()` to populate `ha->flt_region_*` offsets. It then calls `qla2xxx_get_fdt_info()` to populate flash command and block-size data from FDT or manufacturer defaults, and `qla2xxx_get_idc_param()` for P3P/FCoE reset timing.

`qla2xxx_get_flt_info()` reads the FLT through `ha->isp_ops->read_optrom()`, validates version and checksum, walks each region entry, and assigns hardware-context region offsets based on region code, port number, and adapter family. Missing or invalid FLT data falls back to hardcoded defaults.

`qla2xxx_get_fdt_info()` reads and validates a `QLID` flash descriptor table. On success it copies write-protect bits, erase commands, block size, and optional protect/unprotect commands into `ha`. On missing/invalid data it queries flash manufacturer/device IDs and falls back to known sector sizes and erase commands.

Option-ROM write flow for 24xx-class adapters blocks SCSI requests, sets `MBX_UPDATE_FLASH_ACTIVE`, and delegates to `qla24xx_write_flash_data()` or `qla28xx_write_flash_data()`. The generic 24xx write path optionally allocates a DMA burst buffer, unprotects flash, erases sectors as sector boundaries are crossed, uses mailbox RAM-load burst writes when possible, falls back to dword writes on older adapters, then protects flash and frees DMA memory.

The 28xx write path first requires the supplied offset to match an FLT region start. For secure regions it parses firmware payload sections to locate and verify an SFUB trailer. It locks the flash semaphore, unprotects flash, erases all affected sectors, optionally resets to ROM if secure firmware support is absent, sends `qla28xx_secure_flash_update()` for secure regions, performs burst writes, restores write protection, and restarts the adapter if it reset to ROM.

Beacon control is split by generation. Legacy `qla2x00_beacon_on/off/blink()` adjusts firmware options and GPIO LED bits under `hardware_lock`. 24xx paths similarly coordinate firmware GPIO ownership, direct GPIO updates, and timer-driven blink state. 83xx/81xx/27xx/28xx blink paths use RAM words, 83xx register helpers, or 81xx LED config mailbox helpers rather than direct GPIO updates.

Firmware/ROM version readers scan PCI expansion ROM headers and `PCIR` records from flash. Code type selects BIOS, FCODE, or EFI revision fields. Firmware revision is then parsed from the firmware region, with 27xx/28xx selecting primary or secondary image offsets via `qla27xx_get_active_image()`.

VPD and FCP-priority helpers operate on already discovered/cached regions. `qla2xxx_get_vpd_field()` validates the VPD tag sequence and scans for a key. `qla24xx_read_fcp_prio_cfg()` allocates a persistent config buffer, reads and validates the header, reads bounded entries, revalidates the complete config, and enables FCP priority on success.

## Dependencies

This file includes `qla_def.h` and Linux kernel headers for delay, slab allocation, vmalloc, and user access. It depends heavily on symbols provided by the broader `qla2xxx` driver and kernel SCSI/FC stack, including:

- Register accessors and barriers: `rd_reg_word`, `wrt_reg_word`, `rd_reg_dword`, `wrt_reg_dword`, `RD_REG_WORD_PIO`, `WRT_REG_WORD_PIO`, `qla2x00_debounce_register`, `barrier`, `cpu_relax`, `cond_resched`.
- Adapter-family predicates: `IS_QLA24XX_TYPE`, `IS_QLA25XX`, `IS_QLA81XX`, `IS_QLA83XX`, `IS_QLA27XX`, `IS_QLA28XX`, `IS_P3P_TYPE`, `IS_CNA_CAPABLE`, `IS_QLA8031`, `IS_QLA8044`, and many legacy checks.
- Firmware/mailbox helpers: `qla2x00_set_fw_options`, `qla2x00_get_fw_options`, `qla2x00_load_ram`, `qla2x00_dump_ram`, `qla2x00_write_ram_word`, `qla2x00_wait_for_chip_reset`, `qla2x00_wait_for_hba_online`, `qla28xx_secure_flash_update`, and FAC helpers.
- DPC/reset helpers and flags: `qla2xxx_wake_dpc`, `ISP_ABORT_NEEDED`, `ISP_ABORT_TO_ROM`, `MBX_UPDATE_FLASH_ACTIVE`.
- Flash and layout constants such as `FA_FLASH_LAYOUT_ADDR_*`, `FA_FLASH_DESCR_ADDR_*`, `FLT_REG_*`, `OPTROM_BURST_*`, `FARX_DATA_FLAG`, `CSRX_FLASH_ENABLE`, and NVRAM command bits.
- Kernel memory/DMA APIs: `kmalloc`, `kfree`, `vmalloc`, `vfree`, `dma_alloc_coherent`, `dma_free_coherent`.
- SCSI/FC APIs: `scsi_block_requests`, `scsi_unblock_requests`, `fc_vport_create`, `struct fc_vport_identifiers`, and FC role/type constants.
- Logging/debugging helpers: `ql_log`, `ql_dbg`, `ql_dump_buffer`.

## Integration Points

The file is integrated through the `qla2xxx` adapter operation table. Many externally visible routines here are assigned as `ha->isp_ops` methods or are called by initialization, sysfs/firmware update, VPD, beacon, and configuration paths elsewhere in the driver.

Persistent-storage integration is centered on `ha->flt_region_*` and flash command fields. Once `qla2xxx_get_flash_info()` has populated these offsets, other driver code can use common `read_optrom`, `write_optrom`, NVRAM, VPD, firmware, NPIV, and FCP-priority paths without hardcoding per-adapter flash addresses.

Adapter availability integration is explicit during flash updates. Legacy option-ROM access pauses the RISC, disables interrupts, blocks SCSI requests, marks mailbox flash update activity, later schedules an ISP abort/reset, waits for reset, and unblocks requests. 24xx option-ROM access blocks requests and uses the mailbox update flag; 28xx secure updates can additionally reset the chip to ROM and wait for the adapter to come online again.

NPIV integration crosses into the FC transport layer. `qla2xxx_flash_npiv_conf()` converts flash entries into `fc_vport_identifiers`, stores entry copies in `ha->npiv_info`, and calls `fc_vport_create()` for bounded preconfigured vports.

Beacon integration crosses firmware options, GPIO ownership, timer-driven state, and family-specific register/mailbox paths. The `ha->beacon_blink_led` and `ha->beacon_color_state` fields coordinate timer callbacks with on/off operations.

## Risks

The file performs raw flash and NVRAM writes. Any incorrect address conversion, region selection, sector erase size, or write-protection transition can corrupt adapter firmware, boot code, VPD, or NVRAM. The risks are amplified by the number of adapter-family special cases and by mixed byte, word, dword, little-endian, and big-endian interpretations.

Timeout and error propagation is uneven. Some loops return explicit timeout errors, while other operations log warnings and continue or return success after partial reads/writes. For example, some NVRAM write helpers keep `ret` as success even when individual dword programming fails, and read helpers often return the buffer after breaking out of a failed loop.

Several routines use shared scratch storage such as `req->ring` for FLT/FDT parsing. Correctness depends on call context ensuring that this queue memory is not concurrently used for normal I/O and that required adapter quiescing has already happened where needed.

Bounds validation is delicate. VPD parsing trusts tag lengths after a coarse validity check, NPIV parsing uses an entry count from flash with a fixed 16 KiB allocation, and 25xx NVRAM writes perform a read-modify-write into a fixed 64 KiB buffer using `naddr << 2` plus caller-supplied length. These paths depend on upstream callers and on flash-data validation helpers to prevent malformed flash contents from driving out-of-range access.

The 28xx secure-update path has several stateful cleanup requirements: DMA buffers, SFUB DMA memory, semaphore lock state, flash write-protection state, FAC support state, and adapter reset-to-ROM state. Error exits must preserve semaphore and protection invariants. One notable local risk is that the `sfub` coherent allocation is not visibly freed in this function, while `optrom` is freed at exit.

There is a likely typo in a legacy flash special case: one branch checks `flash_id == 0xda && man_id == 0xc1`, whereas surrounding code treats `man_id == 0xda` as Winbond and `flash_id == 0xc1` as the special part. If reachable, the branch condition would never match the intended manufacturer/device pair.

The beacon paths modify firmware options and direct GPIO/register state. Failures during option updates can leave LED ownership or blinking state partially changed, and some generation-specific paths intentionally return success without direct cleanup when firmware is not started or when P3P hardware is involved.

## Test and Build Signals

This is Linux kernel driver code under `drivers/scsi/qla2xxx`, so the primary build signal is compiling the `qla2xxx` module with the relevant SCSI and FC transport dependencies enabled. Because the file is hardware-specific, many meaningful behavioral signals require QLogic/Marvell adapters from multiple generations or hardware simulation/mocking at the register-helper layer.

Static build checks should focus on:

- All adapter-family branches compiling with their referenced constants, structs, and helpers.
- Endian annotations around `__le16`, `__le32`, `__be32`, and forced casts.
- DMA allocation/free pairing in flash update paths.
- Integer bounds for flash offsets, lengths, dword/byte conversions, and fixed-size buffers.
- Locking around direct register/GPIO/NVRAM access.

Runtime validation signals include:

- `qla2xxx_get_flash_info()` logs showing valid FLT/FDT discovery or documented fallback defaults.
- Successful option-ROM reads and writes with SCSI requests blocked/unblocked and `MBX_UPDATE_FLASH_ACTIVE` cleared afterward.
- Flash update logs showing unprotect, sector erase, burst write or slow-write fallback, and protect completion.
- 28xx secure updates showing SFUB verification, secure mailbox success, semaphore handling, and adapter return to online state after ROM reset when needed.
- Firmware version logs for BIOS, EFI, FCODE, active firmware, and golden firmware on supported adapters.
- VPD field extraction returning expected strings from cached VPD data.
- FCP priority configuration validating header and full entry table before `ha->flags.fcp_prio_enabled` is set.
- Beacon on/off/blink changing LEDs without leaving firmware GPIO control disabled after beacon off.

Useful negative tests would inject malformed FLT/FDT checksums, unsupported FLT versions, bad PCI ROM signatures, flash read/write timeouts, DMA allocation failures, invalid 28xx secure-region offsets, invalid SFUB checksums, and oversized or malformed VPD/NPIV/FCP-priority records.
