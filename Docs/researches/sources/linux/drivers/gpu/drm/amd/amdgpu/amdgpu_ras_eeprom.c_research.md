# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras_eeprom.c

## Purpose

`amdgpu_ras_eeprom.c` implements persistent storage for AMDGPU RAS bad-page records. It manages the RAS EEPROM table format, selects supported ASICs and EEPROM base addresses, reads/writes table headers and records through I2C EEPROM helpers, verifies checksums, handles bad-page threshold/RMA metadata, exposes debugfs table views, and delegates to PMFW/SMU-managed EEPROM functions on newer paths.

The module is the persistence layer behind `amdgpu_ras.c` bad-page retirement. It does not decide when a page is bad; it serializes, restores, resets, checks, and reports persistent records.

## Important APIs And Data Structures

Public APIs include `amdgpu_ras_eeprom_init`, `amdgpu_ras_eeprom_reset_table`, `amdgpu_ras_eeprom_check_err_threshold`, `amdgpu_ras_eeprom_read`, `amdgpu_ras_eeprom_read_idx`, `amdgpu_ras_eeprom_append`, `amdgpu_ras_eeprom_max_record_count`, `amdgpu_ras_debugfs_set_ret_size`, `amdgpu_ras_eeprom_check`, `amdgpu_ras_eeprom_check_and_recover`, `amdgpu_ras_smu_eeprom_supported`, the SMU EEPROM wrapper functions, `amdgpu_ras_eeprom_update_record_num`, and `amdgpu_ras_check_bad_page_status`.

The EEPROM wire format is defined by local constants. Header size is 20 bytes, record size is 24 bytes, table signatures are `RAS_TABLE_HDR_VAL` (`AMDR`) and `RAS_TABLE_HDR_BAD` (`BADG`), and table versions are V1, V2.1, and V3. V2.1 and later reserve 256 bytes for RAS info before records. The nominal table size is 256 KiB.

The main state is `struct amdgpu_ras_eeprom_control`, embedded in `struct amdgpu_ras`. It contains the decoded header and RAS info, base I2C address, offsets, current and old record counts, bad-page count, MCA/PA record counts, first-record index for the circular table, maximum capacity, table mutex, bad-channel bitmap, and validity flag.

Records use `struct eeprom_table_record`. The in-memory structure stores address/offset, retired page, timestamp, error type, bank/CU, memory channel, and MCUMC ID. The on-EEPROM record is smaller: error type, bank/CU, 8-byte timestamp, 6-byte address/offset, channel, MCUMC ID, and 6-byte retired page.

Important private helpers include support/address detection (`__is_ras_eeprom_supported`, `__get_eeprom_i2c_addr`), encoding/decoding helpers for header/RAS-info/record payloads, checksum helpers, `amdgpu_ras_set_eeprom_table_version`, low-level indexed read/write helpers, circular append logic, header update logic, checksum verification, and RAS-info reading.

## Control Flow

Initialization starts in `amdgpu_ras_eeprom_init`. If SMU-managed EEPROM is supported, it calls `amdgpu_ras_smu_eeprom_init`, which queries table version and bad-page count through SMU callbacks, sets a timestamp, and records a fixed maximum count. Otherwise, it verifies ASIC support, ensures an I2C adapter is available, chooses the EEPROM base address from VBIOS or IP/VBIOS part-number rules, initializes offsets and the table mutex, reads the header, creates a new table if the signature is absent, resets old table versions for some HBM3E devices, validates table version and record count, and computes `ras_fri`.

Reset uses `amdgpu_ras_eeprom_reset_table`. For direct I2C EEPROM, it writes a fresh header and optional V2.1+ RAS-info block, resets counts and circular indices, updates DPM bad-page/channel notifications, clears saved-count state, and refreshes debugfs size. For SMU-managed EEPROM, it calls `amdgpu_ras_smu_erase_ras_table`.

Append uses `amdgpu_ras_eeprom_append`. Unsupported EEPROM returns success without work. SMU-managed EEPROM only updates in-driver bad-page/RMA accounting because PMFW owns persistence. Direct I2C paths validate count, stamp the memory partition mode into `retired_page`, lock `ras_tbl_mutex`, encode records, append into the circular table with wraparound handling, update the header and checksum, update debugfs table size, unlock, then removes the temporary partition bits from the caller's records.

Read uses `amdgpu_ras_eeprom_read`. SMU-managed EEPROM calls `amdgpu_ras_eeprom_read_idx`, which retrieves MCA address, IPID, and timestamp per index through SMU callbacks and parses channel/CU/MCUMC data through UMC callbacks. Direct I2C reads validate count, compute whether the circular table wraps from `ras_fri`, read one or two ranges, decode each record, and update the bad-channel bitmap.

Checking uses `amdgpu_ras_eeprom_check`. SMU-managed checks compare `ras_num_bad_pages` against the configured threshold and set RMA state when required. Direct I2C checks reread RAS-info for V2.1+, verifies table checksum, warns near 90% of threshold, handles `BADG` headers, and may correct the header back to `AMDR` if the threshold was raised enough to make the GPU usable again.

Recovery uses `amdgpu_ras_eeprom_check_and_recover`. When direct EEPROM is valid but checksum verification fails, it resets the table, asks the RAS core to save current bad pages back into EEPROM, verifies the new checksum, and marks the EEPROM invalid if recovery fails.

Debugfs support provides EEPROM size and formatted table views. The table reader prints header fields and each record by lazily reading one record at a time according to file position. SMU-managed EEPROM returns no table dump because PMFW owns the data.

## Dependencies

This file depends on Linux I2C, debugfs, user-copy helpers, endian conversion, allocation helpers, reset-domain semaphores, and kernel time. Direct persistence uses `amdgpu_eeprom_read` and `amdgpu_eeprom_write` on `adev->pm.ras_eeprom_i2c_bus`.

Internal AMDGPU dependencies include `amdgpu.h`, `amdgpu_ras.h`, `amdgpu_ras_eeprom.h`, ATOM/VBIOS firmware helpers, DPM/SMU RMA and bad-page notifications, reset support, UMC parsing/conversion callbacks, CPER generation, UniRAS manager threshold checks, and RAS core bad-page save/recovery APIs.

SMU-managed EEPROM depends on `struct ras_smu_drv` and `struct ras_eeprom_smu_funcs` stored in the RAS context. Direct I2C EEPROM depends on ASIC/IP-version and board-part heuristics for supported devices and address selection.

## Integration Points

`amdgpu_ras.c` embeds and initializes `eeprom_control`, calls `amdgpu_ras_eeprom_init` during bad-page setup, calls `amdgpu_ras_eeprom_read` during boot restore, calls `amdgpu_ras_eeprom_append` when new retired pages must be saved, calls `amdgpu_ras_eeprom_check` after loading records, and calls reset/check helpers from debugfs and recovery paths.

The EEPROM module reports threshold/RMA state back through `amdgpu_ras_get_context(adev)->is_rma`, `control->tbl_hdr.header`, V2.1 RAS-info fields, CPER generation, and DPM RMA reason notifications. It also updates DPM-visible bad-page and bad-channel counts.

Debugfs integration exports `amdgpu_ras_debugfs_eeprom_size_ops` and `amdgpu_ras_debugfs_eeprom_table_ops`, which are installed by the RAS core. File size is maintained with `amdgpu_ras_debugfs_set_ret_size`.

SMU integration is abstracted through wrapper functions such as `amdgpu_ras_smu_get_badpage_count`, `amdgpu_ras_smu_get_badpage_mca_addr`, and `amdgpu_ras_smu_erase_ras_table`, allowing callers to avoid reaching into PMFW callback tables.

## Risks

The table format is compact and version-sensitive. `sizeof(struct eeprom_table_record)` is not the wire size, so using raw structure copies for EEPROM data would corrupt the format. The 6-byte address and retired-page fields require careful masking and endian handling.

Circular-buffer accounting is subtle. `ras_fri`, `ras_num_recs`, `ras_max_record_count`, and wraparound writes must stay consistent or reads may lose old records, expose stale records, or compute a bad checksum.

Checksum updates include the header without the checksum field, optional RAS info, and all active records. Any change to record count, version, RAS info, or header tag must recalculate or adjust the checksum correctly.

Direct I2C access is guarded by the reset-domain semaphore because I2C may be unstable during GPU reset. Bypassing those guards can create reset-time I/O failures or hangs. Partial reads and writes must remain hard errors.

Support and address selection rely on IP versions, APU exclusions, VBIOS-provided addresses, and board-part-string fallbacks. Incorrect heuristics can read or overwrite the wrong EEPROM region.

SMU-managed and direct EEPROM paths intentionally behave differently. SMU paths may not expose formatted debugfs table data and use MCA/IPID records rather than direct PA records. Mixing assumptions between paths can break bad-page restore or threshold checks.

## Test And Build Signals

Build signals include successful compilation against current `struct amdgpu_ras`, `struct amdgpu_ras_eeprom_control`, `struct ras_smu_drv`, UMC callback signatures, DPM/CPER helper prototypes, and EEPROM file-operation declarations.

Direct EEPROM runtime tests should cover table creation, reset, header version selection, V1/V2.1/V3 parsing, append without wrap, append with wrap, read with wrap, checksum verification, debugfs table reads at nonzero offsets, partial I2C error handling, and header correction from `BADG` to `AMDR` after threshold changes.

SMU-managed tests should cover feature-flag detection, SMU table version/count queries, timestamp set/get, MCA/IPID bad-page reads, record-count update retries, SMU erase, and no-op debugfs table dumping.

RAS integration tests should cover boot restore through `amdgpu_ras_load_bad_pages`, new bad-page save through `amdgpu_ras_save_bad_pages`, DPM bad-page/channel notifications, 90% threshold warnings, threshold-exceeded RMA state, CPER/RMA record generation, and checksum recovery after intentional table corruption.

