# Research: sources/linux/drivers/firmware/cirrus/cs_dsp.c

## Purpose
This file is the core Cirrus Logic DSP firmware support library. It loads WMFW firmware images and WMDR coefficient files into ADSP1, ADSP2, and Halo DSP memories; discovers firmware algorithms; creates coefficient controls; manages cached and live control reads/writes; handles DSP power/run state; exposes raw memory helpers; logs bus/watchdog faults; and provides write-sequence and packed-DSP-word utilities.

## Important APIs/Data Structures
- Initialization: `cs_dsp_adsp1_init()`, `cs_dsp_adsp2_init()`, `cs_dsp_halo_init()`, and `cs_dsp_remove()`.
- Firmware lifecycle: `cs_dsp_adsp1_power_up()`, `cs_dsp_adsp1_power_down()`, `cs_dsp_power_up()`, `cs_dsp_run()`, `cs_dsp_stop()`, `cs_dsp_power_down()`, and `cs_dsp_hibernate()`.
- Control access: `cs_dsp_get_ctl()`, `cs_dsp_coeff_write_ctrl()`, `cs_dsp_coeff_read_ctrl()`, lock-taking variants, and `cs_dsp_coeff_write_acked_control()`.
- Memory access: `cs_dsp_read_raw_data_block()`, `cs_dsp_read_data_word()`, `cs_dsp_write_data_word()`, and `cs_dsp_remove_padding()`.
- Diagnostics: `cs_dsp_adsp2_bus_error()`, `cs_dsp_halo_bus_error()`, and `cs_dsp_halo_wdt_expire()`.
- Utilities: `cs_dsp_chunk_write()`, `cs_dsp_chunk_flush()`, `cs_dsp_chunk_read()`, `cs_dsp_wseq_init()`, `cs_dsp_wseq_write()`, and `cs_dsp_wseq_multi_write()`.
- `struct cs_dsp_ops` abstracts core-family differences: version validation, size parsing, algorithm setup, address translation, status display, watchdog stop, memory/core enable/disable, memory locking, and start/stop.
- `struct cs_dsp_alg_region_list_item` stores discovered algorithm memory regions.

## Control Flow
Common initialization creates a DSP name, initializes algorithm/control lists, initializes `pwr_lock`, installs default client ops, and sets debugfs state. ADSP2 initialization chooses one of three operation tables based on revision; Halo selects normal or always-on ops depending on `no_core_startstop`.

Firmware loading starts in `cs_dsp_load()`. It validates the WMFW magic, file format version, and core id, parses core-specific size records, validates the header/footer length, then iterates region blocks. Info/name blocks are logged, algorithm-data blocks are parsed into controls, absolute and memory blocks are translated to regmap addresses and written through temporary vmalloc buffers. Algorithm setup then reads firmware ID headers and algorithm descriptors from DSP memory, creates global and per-algorithm regions, and fixes controls to discovered bases.

Coefficient loading in `cs_dsp_load_coeff()` validates WMDR magic and revision, iterates coefficient blocks, resolves absolute or algorithm-relative regions, warns about version mismatches, and writes payloads to regmap. Power-up sequences enable memory/core as needed, load WMFW and WMDR images, initialize readable control caches, sync previously set nonvolatile controls, and set `booted`. `cs_dsp_run()` re-enables core, calls client pre/post hooks, syncs controls, locks memory if required, starts the core, and marks `running`. `cs_dsp_stop()` signals shutdown host-event controls, stops watchdogs, logs firmware status, invokes client stop hooks, stops/disables the core, and clears `running`.

Control access is serialized by `pwr_lock`. Nonvolatile controls cache writes and can be synced later; volatile controls require the DSP to be running and not hibernating. Acked controls write an event id and poll until firmware clears the word or a timeout expires. Hibernation switches controls into cache-only behavior and resynchronizes on exit.

## Dependencies
The file depends on regmap, firmware blobs, vmalloc, debugfs, kernel lists, mutexes, endian helpers, Cirrus public firmware structures from `linux/firmware/cirrus/cs_dsp.h` and `wmfw.h`, and client-provided `struct cs_dsp`/`struct cs_dsp_client_ops` fields. KUnit builds additionally export `cs_dsp_can_emit_message()`.

## Integration Points
The file exports many symbols in namespace `FW_CS_DSP` for higher-level Cirrus codec/audio drivers. Client drivers provide the `struct cs_dsp` memory map, base addresses, regmap, device, revision/type, lock regions, and optional callbacks for control add/remove, run/stop hooks, and watchdog expiry. Debugfs integration exposes boot/run state, firmware ids, file names, and control metadata when `CONFIG_DEBUG_FS` is enabled.

## Risks
WMFW/WMDR parsing is security-sensitive because lengths, offsets, and string fields come from firmware files; the code has overflow checks but future format changes must preserve them. Control state depends on correct `pwr_lock` use by callers. Cached nonvolatile control behavior can hide hardware write failures until sync time. Packed Halo address translation is subtle and easy to regress. `cs_dsp_stop()` signals event controls before taking `pwr_lock`, while control helpers assert lock ownership, so changes around shutdown signaling need careful lock analysis. Debugfs stores file-name strings and must be cleared during cleanup/power-down to avoid stale pointers.

## Test/Build Signals
Build is controlled by `CONFIG_FW_CS_DSP`, with exports in the `FW_CS_DSP` namespace. KUnit support in the sibling `test` directory directly exercises WMFW/WMDR parsing, control parsing/cache/read/write, callbacks, and error paths using mock firmware builders and regmaps. Runtime validation should cover each core family, firmware version acceptance/rejection, malformed file truncation, algorithm discovery, coefficient writes with 16-bit and 32-bit offsets, control cache sync across hibernate/run/stop, bus error logging, watchdog callbacks, and write-sequence update/add behavior.
