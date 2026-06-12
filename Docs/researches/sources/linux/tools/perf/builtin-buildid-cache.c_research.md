# Research: sources/linux/tools/perf/builtin-buildid-cache.c

## Purpose

This file implements `perf buildid-cache`, which manages perf's build-id cache. It can add, remove, update, purge, list, and inspect missing cached objects, including special support for caching kernel `kcore` snapshots.

## Important APIs and Data Structures

The command operates on `struct strlist` file lists, `struct build_id`, `struct perf_data`, `struct perf_session`, `struct nsinfo`, and `struct perf_debuginfod`. Key helpers include `build_id_cache__add_file()`, `build_id_cache__remove_file()`, `build_id_cache__update_file()`, `build_id_cache__purge_path()`, `build_id_cache__purge_all()`, and `build_id_cache__show_all()`.

The `kcore` path uses `build_id_cache__kcore_buildid()`, `build_id_cache__kcore_existing()`, `same_kallsyms_reloc()`, and `build_id_cache__add_kcore()` to avoid duplicate kernel core snapshots when module lists and relocation symbols match.

## Control Flow

`cmd_buildid_cache()` reads config for `buildid-cache.debuginfod`, parses command options, validates that at least one operation is selected, initializes debuginfod, optionally enters a target namespace, and creates a perf session when `--missing` is requested. It initializes symbols and the pager, then runs selected operations in sequence: list, add, remove, purge, purge-all, missing, update, and kcore add.

File-list options are parsed into `strlist` objects and processed entry by entry. Add, remove, update, and purge operations log warnings but generally keep processing later list entries. Cleanup deletes any session and releases namespace info.

## Dependencies

The implementation depends on perf build-id helpers, symbol/session infrastructure, namespace helpers, probe-file helpers for kcore copying and module comparison, time utilities for timestamped directories, config parsing, debuginfod setup, and standard directory and filesystem APIs.

## Integration Points

`cmd_buildid_cache()` is the builtin entry point for `perf buildid-cache`. It integrates with the shared build-id cache directory `buildid_dir`, perf config, debuginfod settings, namespace-aware file access, and perf session DSO enumeration for `--missing`.

## Risks

Many operations report warnings without updating the final return value, so partial failures can be easy to miss from exit status alone. Kcore deduplication depends on comparing module files and selected relocation symbols, which may not catch every meaningful difference. Namespace entry is used around build-id reads, but cache operations still have host-side filesystem effects. `--list` is exclusive with mutations and is enforced, but other mutation options can be combined and execute in a fixed order.

## Test and Build Signals

Build coverage requires build-id, session, namespace, debuginfod, symbol, and kcore helper availability. Runtime checks include `perf buildid-cache --list`, adding and removing a known ELF file, `perf buildid-cache --missing perf.data`, and optional `--target-ns` behavior. Kcore tests require a valid `/proc/kcore` path and permissions. Verbose mode should expose add/remove/update success or failure messages.
