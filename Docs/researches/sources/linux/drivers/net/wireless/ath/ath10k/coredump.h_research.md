# Research: sources/linux/drivers/net/wireless/ath/ath10k/coredump.h

## Purpose

`coredump.h` defines the ath10k firmware crash dump ABI, memory-layout descriptors, and public coredump API. It lets the rest of the driver compile against coredump operations regardless of whether `CONFIG_DEV_COREDUMP` is enabled, while preserving a stable binary dump format for userspace crash analysis.

## Important APIs and Data Structures

- `ATH10K_FW_CRASH_DUMP_VERSION` identifies the dump file format version.
- `enum ath10k_fw_crash_dump_type` defines TLV payload types for register data, Copy Engine data, and RAM data.
- `struct ath10k_tlv_dump_data` is the packed TLV container with type, payload length, and variable data.
- `struct ath10k_dump_file_data` is the packed top-level dump file header. It contains magic, total length, version, GUID, chip/bus/target/firmware/capability metadata, firmware string, timestamp, kernel release, reserved bytes, and trailing TLVs.
- `struct ath10k_dump_ram_data_hdr` prefixes each RAM memory-region payload with region type, start address, and data length.
- `ATH10K_MAGIC_NOT_COPIED` marks holes inside partially copied regions where unsafe sections were skipped.
- `enum ath10k_mem_region_type` is part of the userspace ABI and classifies dumped memory ranges.
- `struct ath10k_mem_section`, `struct ath10k_mem_region`, and `struct ath10k_hw_mem_layout` describe safe target memory extraction ranges.
- Public functions under `CONFIG_DEV_COREDUMP` create/register/unregister/destroy coredump storage, start a new crash-data capture, submit a dump, and resolve memory layouts.

## Control Flow

With `CONFIG_DEV_COREDUMP`, callers use the real functions implemented in `coredump.c`. Device creation allocates coredump storage, registration allocates optional RAM buffers, crash handlers obtain a fresh `ath10k_fw_crash_data` through `ath10k_coredump_new()`, recovery submits it through `ath10k_coredump_submit()`, and teardown calls unregister/destroy.

Without `CONFIG_DEV_COREDUMP`, this header provides inline no-op or `NULL` stubs. That keeps core and bus code simple: they can call coredump APIs unconditionally while feature-disabled builds produce no devcoredump output and allocate no coredump storage.

Memory layout lookup has two exposed forms. `ath10k_coredump_get_mem_layout()` respects `ath10k_coredump_mask` and only returns a layout when RAM dumping is enabled. `_ath10k_coredump_get_mem_layout()` returns the layout independent of the RAM dump mask, allowing features such as IRAM recovery to use the same tables without forcing RAM devcoredumps on.

## Dependencies

The header includes `core.h`, so it depends on the full ath10k device object and crash-data definitions. It also depends on kernel endian types, GUIDs, and ETHTOOL firmware-version sizing through the included core headers. The actual implementation depends on devcoredump infrastructure, but this header hides that dependency behind conditional declarations.

## Integration Points

- `core.c` owns coredump lifecycle calls and firmware-recovery submission.
- Bus/HIF crash-capture code can fill `struct ath10k_fw_crash_data` with registers, CE state, and RAM data after obtaining it via `ath10k_coredump_new()`.
- Userspace crash tooling reads the packed dump header and TLVs defined here.
- `ath10k_coredump_mask` is declared here and defined as a module parameter in `core.c`, binding runtime configuration to dump construction.
- `ath10k_mem_region` and section descriptors are consumed by `coredump.c` and by IRAM backup logic in `core.c`.

## Risks

- The packed structures and region type enum form a userspace ABI. Reordering fields, changing sizes, or reassigning enum values would break existing parsers.
- Inline stubs return success for disabled coredump support. Callers must not treat successful stub returns as evidence that a crash artifact exists.
- `ath10k_coredump_new()` returns `NULL` in disabled or masked-off cases; crash handlers must check before writing crash data.
- Memory section ordering requirements are documented but not type-enforced. Incorrect section order can break region processing.
- Because `coredump.h` includes `core.h`, it participates in a broad header dependency graph; adding includes here can increase rebuild scope or introduce cycles.

## Test and Build Signals

- Compile with and without `CONFIG_DEV_COREDUMP` to verify both real prototypes and inline stubs remain compatible with all callers.
- ABI tests should parse generated dumps and confirm header magic, version, endian fields, TLV type values, RAM region headers, and `ATH10K_MAGIC_NOT_COPIED` semantics.
- Static checks should treat `enum ath10k_mem_region_type` and packed dump structures as stable ABI definitions.
- Runtime tests should verify callers handle `NULL` from `ath10k_coredump_new()` and `ath10k_coredump_get_mem_layout()` gracefully.
