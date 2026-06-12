# Research: sources/linux/tools/perf/builtin-buildid-list.c

## Purpose

This file implements `perf buildid-list`, which prints build IDs from a perf data file, a standalone ELF file, the running kernel, or current kernel/module maps.

## Important APIs and Data Structures

`buildid__map_cb()` prints a map's build ID, address range, and DSO name. `buildid__show_kernel_maps()` creates a host `machine` and iterates kernel maps. `sysfs__fprintf_build_id()` reads the running kernel build ID from sysfs. `filename__fprintf_build_id()` reads a build ID directly from a file.

`perf_session__list_build_ids()` handles the perf.data path. It configures a `struct perf_tool` to process samples, mmap events, forks, exits, attrs, and build-id records so DSOs with hits can be marked before printing.

## Control Flow

`cmd_buildid_list()` parses options, sets up the pager, and selects one of three modes: current kernel build ID with `--kernel`, current kernel maps with `--kernel-maps`, or input listing through `perf_session__list_build_ids()`.

The session path first tries to treat `input_name` as a standalone ELF and print its build ID. If that fails, it creates a perf session, adjusts `with_hits` based on AUXTRACE and build-id header features, initializes zstd decompression if available, processes events when needed, and prints DSO build IDs.

## Dependencies

The file depends on perf build-id, DSO, map, machine, session, symbol, data, pager, and debug utilities. It also depends on zstd session data initialization for compressed perf data and on sysfs build-id access for kernel reporting.

## Integration Points

`cmd_buildid_list()` is the builtin entry for `perf buildid-list`. It shares `input_name`, `verbose`, and perf data/session conventions with other perf commands. It uses `build_id__mark_dso_hit` as the sample callback for `--with-hits`.

## Risks

The ELF fast path means a file with a readable build ID is not treated as perf.data. If zstd initialization fails, the command warns but continues, potentially producing incomplete output. `with_hits` is disabled for AUXTRACE data because traces are not decoded, which broadens output. Pipe mode must process events because build IDs arrive in the stream.

## Test and Build Signals

Build coverage requires session, symbol, build-id, and machine helpers. Runtime checks include `perf buildid-list -i perf.data`, `perf buildid-list -H -i perf.data`, `perf buildid-list --kernel`, `perf buildid-list --kernel-maps`, and passing a standalone ELF with a build ID. Expected output is one build ID per line, optionally with map address ranges for kernel maps.
