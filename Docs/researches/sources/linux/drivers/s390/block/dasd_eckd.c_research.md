# Research: sources/linux/drivers/s390/block/dasd_eckd.c

## Purpose

`dasd_eckd.c` implements the IBM Z/S390 DASD discipline for ECKD/CKD disk devices. It registers the `dasd-eckd` CCW driver, binds supported controller/device type pairs, probes ECKD devices, reads their configuration and characteristics, builds channel programs for block I/O, formatting, raw-track access, space release, reservation ioctls, PPRC/copy-pair operations, PAV alias scheduling, path verification, high-performance FICON, and attention-message handling.

The file is the main integration layer between the generic DASD core and ECKD-specific channel command details. It translates Linux block requests and DASD management operations into CCW or TCW/ITCW command chains using ECKD command layouts defined in `dasd_eckd.h`.

## Important APIs and Data Structures

- Module/driver registration: `dasd_eckd_ids`, `dasd_eckd_driver`, `dasd_eckd_discipline`, `dasd_eckd_init()`, and `dasd_eckd_cleanup()` expose the ECKD discipline to the CCW bus and DASD core.
- Device lifecycle hooks: `dasd_eckd_probe()`, `dasd_eckd_set_online()`, `dasd_eckd_check_characteristics()`, `dasd_eckd_uncheck_device()`, `dasd_eckd_do_analysis()`, `dasd_eckd_basic_to_ready()`, `dasd_eckd_online_to_ready()`, and `dasd_eckd_basic_to_known()` implement discovery, path grouping requirements, format detection, alias registration, and teardown.
- Channel-program helpers: `define_extent()`, `locate_record()`, `locate_record_ext()`, `prefix()`, `prefix_LRE()`, `prepare_itcw()`, and `set_ch_t()` fill hardware command parameter blocks and packed cylinder/head addressing.
- Request builders: `dasd_eckd_build_alias_cp()`, `dasd_eckd_build_cp()`, `dasd_eckd_build_cp_cmd_single()`, `dasd_eckd_build_cp_cmd_track()`, `dasd_eckd_build_cp_tpm_track()`, `dasd_eckd_build_cp_raw()`, `dasd_eckd_free_alias_cp()`, and `dasd_eckd_free_cp()` convert block requests into command-mode or transport-mode I/O.
- Formatting and ESE support: `dasd_eckd_build_format()`, `dasd_eckd_format_device()`, `dasd_eckd_check_device_format()`, `dasd_eckd_ese_format()`, and `dasd_eckd_ese_read()` handle track layout creation/checking and space-efficient volume behavior on unformatted tracks.
- Path and alias support: `dasd_eckd_read_conf()`, `dasd_eckd_path_available_action()`, `dasd_eckd_pe_handler()`, `dasd_eckd_reset_path()`, `dasd_eckd_reset_ccw_to_base_io()`, and UID helpers coordinate multipath, PAV/HyperPAV aliases, cable validation, and path masks.
- Subsystem queries and management: `dasd_eckd_read_features()`, `dasd_eckd_read_vol_info()`, `dasd_eckd_read_ext_pool_info()`, `dasd_eckd_release_space()`, `dasd_eckd_query_pprc_status()`, `dasd_eckd_copy_pair_swap()`, `dasd_eckd_host_access_count()`, and `dasd_hosts_print()` retrieve feature, capacity, host access, and replication information.
- User-facing ioctl handlers: `dasd_eckd_ioctl()` dispatches ECKD-specific commands for cache attributes, performance statistics, reserve/release/steal-lock, SNID, and Symmetrix passthrough I/O.
- Diagnostics and error handling: `dasd_eckd_erp_action()`, `dasd_eckd_erp_postaction()`, `dasd_eckd_dump_sense()`, `dasd_eckd_dump_sense_ccw()`, `dasd_eckd_dump_sense_tcw()`, and `dasd_eckd_check_for_device_change()` provide recovery selection and detailed sense dumps.

Key private state lives in `struct dasd_eckd_private` from the header: read-device-characteristics data, configuration data pointers, format-analysis count records, cache attributes, feature codes, ESE/ext-pool data, UID, alias/PAV group links, current FCX maximum, and outstanding request count.

## Control Flow

Initialization converts the discipline name to EBCDIC, allocates emergency/global request buffers and a raw-track padding page, then registers `dasd_eckd_driver`. Probing enables force/pathgroup/multipath CCW options before falling through to the generic DASD probe. Bringing a device online delegates to `dasd_generic_set_online()` with the ECKD discipline.

`dasd_eckd_check_characteristics()` is the central discovery path. It requires pathgroup support, allocates/clears private state, reads per-path configuration data, derives the UID, sets timeouts and retry defaults, reads device characteristics, sets up copy relation data, allocates a block device only for primary/base devices, registers the device with alias LCU handling, validates server PAV support, rereads configuration data, reads Fibre Channel security, creates path kobjects, reads feature codes, volume information, and extent-pool information, verifies raw-track support if requested, computes the real cylinder count, detects FCX/zHPF capability, and marks read-only devices.

Block analysis is two-phase. `dasd_eckd_do_analysis()` first queues `dasd_eckd_analysis_ccw()` asynchronously and returns `-EAGAIN`; the callback saves whether the initial count reads succeeded, failed, or indicated an unformatted disk. The second pass interprets count records to distinguish CDL and LDL layouts, validates block size, computes sectors-to-block shift, records per track, and total block count. Raw-track mode bypasses normal layout detection and presents fixed 4 KiB blocks over 64 KiB tracks.

Normal I/O chooses among several channel-program styles. `dasd_eckd_build_alias_cp()` selects an alias start device when available and enforces a small per-device channel queue limit. `dasd_eckd_build_cp()` calculates first/last records and tracks, rejects partial block transfers, then prefers transport-mode track I/O when FCX limits and feature bits allow it, falls back to command-mode track data with prefix support, and finally uses record-oriented command-mode I/O. CDL special records and the optional page cache force the single-record path. Raw-track user mode builds full-track read/write commands with padding support for reads and strict track alignment for writes.

Formatting builds either write-format channel programs or format-check read-count programs, splits large ranges into bounded queues, retries around allocation pressure, and suppresses expected no-record/file-protected failures when appropriate. ESE read/write errors use sense data to locate the affected track; reads zero-fill an unformatted track segment, while writes can schedule a one-track format request and protect against two threads formatting the same track.

Path events and attention handling run asynchronously. Path verification reads RCD data on each candidate path, verifies FCX limits, compares/rebuilds UIDs when paths appear to lead to different devices, stores path configuration, updates path masks, and creates path kobjects. Attention messages are read via PSF/RSSD message-buffer requests and dispatched to CUIR quiesce/resume or out-of-space handlers, which update masks, notify users, respond to the subsystem, and refresh extent-pool state.

## Dependencies

This file includes Linux kernel facilities for modules, block requests, BIOS geometry, seq files, user access, memory allocation, and I/O address translation, plus S390-specific CCW, CIO, SCHID, CHPID, EBCDIC, IDAL, ITCW/TCW, and CPU capability interfaces. It depends heavily on `dasd_int.h` for core DASD structures, queue management, request allocation/freeing, path masks, logging macros, flags, ioctls, copy relation types, and generic discipline helpers. It includes `dasd_eckd.h` for all ECKD command opcodes, packed hardware parameter blocks, feature/query structures, alias structures, and private state.

It calls recovery and alias helpers that are declared outside this file, including `dasd_3990_erp_action`, `dasd_3990_erp_handle_sim`, and the alias-management functions declared in `dasd_eckd.h`. It also integrates with exported EER and DASD core behavior indirectly through device flags and discipline callbacks.

## Integration Points

- CCW bus: the `ccw_driver` exposes supported ECKD hardware IDs and uses generic probe/remove/offline/notify/path-event/shutdown/unit-check handlers with ECKD-specific online and probe setup.
- DASD core: `dasd_eckd_discipline` supplies callbacks for device checking, analysis, I/O construction, freeing, ERP, formatting, geometry, ioctls, reload, path validation, host access, HPF, ESE, extent-pool, PPRC, and copy-pair operations.
- Block layer: request builders consume `struct request`, `rq_for_each_segment()`, request direction/opcode, sector positions, segment sizes, and `blk_mq_rq_to_pdu()` storage for request-private data.
- Sysfs/proc-style reporting: path kobjects are created/removed by generic DASD helpers, and host access details are emitted through `seq_file`.
- User space ioctls: `dasd_eckd_ioctl()` handles ECKD-only DASD controls and copies structured data to/from user space with capability checks.
- Storage subsystem services: PSF/RSSD/DSO/SNID/CUIR/PPRC commands query or alter storage-server state beyond ordinary read/write I/O.

## Risks

- The file manipulates packed hardware command layouts, bitfields, DMA addresses, EBCDIC strings, path masks, and sense bytes directly. Small field-size or endian mistakes can become data corruption, wrong-path I/O, or failed recovery.
- Several paths have low-memory fallbacks to global emergency request buffers protected by mutexes. These are critical for reserve/release and volume-info operations but create serialization and require careful cleanup.
- Alias/PAV and copy-pair logic changes the chosen start device and can move the block device between primary/secondary DASDs. Incorrect UID or base-alias validation risks issuing I/O to a wrong physical volume.
- Transport-mode and track-data builders have strict IDAW/TIDAW alignment and track-boundary requirements. Errors can surface only on specific request layouts, 31-bit/64-bit addressing cases, or storage-server feature combinations.
- ESE handling intentionally suppresses some expected errors and synthesizes zero data for unformatted tracks. A bad sense-track decode or range check can hide real media errors or corrupt formatting state.
- Path and attention work run asynchronously and update shared device/path/LCU state. They rely on DASD locks, refcounts, and work cancellation in lifecycle transitions to avoid use-after-free and stale path masks.
- Raw-track writes reject unaligned requests, while reads pad with a global page. Any change here must preserve the 64 KiB track mapping assumptions documented at the top of the file.

## Test and Build Signals

- Build signals: this file is gated by kernel S390 DASD/ECKD configuration and must compile with S390 channel I/O, IDAL, ITCW/TCW, and DASD core headers. `MODULE_DEVICE_TABLE(ccw, dasd_eckd_ids)` and `module_init/module_exit` should produce a loadable ECKD driver module or built-in driver.
- Static signals: compile coverage should catch missing callback signatures in `struct dasd_discipline`, packed-structure field changes, and unavailable S390 helpers. Sparse-style user pointer and DMA address checks would be useful because this file does many `copy_to_user`, `copy_from_user`, `virt_to_dma32`, and IDAL/TIDAW conversions.
- Runtime signals: successful attach prints the "New DASD ... cylinders, heads, sectors" message; analysis prints block size, total size, track size, and CDL/LDL layout. Failures during RCD, RDC, feature, volume, or extent-pool queries log warnings with return codes.
- I/O signals: normal read/write, discard/space-release, raw-track access, ESE unformatted reads/writes, and HPF fallback should be tested on real or emulated S390 DASD devices with different feature masks.
- Management signals: ioctls for reserve/release/steal-lock/SNID/performance/cache attributes, PPRC copy-pair swap, host access reporting, CUIR quiesce/resume, and out-of-space attention messages are the high-risk integration tests.
