# Research: sources/linux/drivers/remoteproc/remoteproc_internal.h

## Purpose
This header defines private cross-file interfaces for the remoteproc framework. It connects core, ELF loading, virtio, sysfs, debugfs, cdev, and feature helpers without exposing all internals through the public remoteproc API.

## Important APIs/Data Structures
Important data structures are `struct rproc_debug_trace` and `struct rproc_vdev_data`. Inline helpers include `rproc_has_feature()`, `rproc_set_feature()`, and wrappers around optional `struct rproc_ops` callbacks such as `rproc_prepare_device()`, `rproc_unprepare_device()`, `rproc_attach_device()`, `rproc_fw_sanity_check()`, `rproc_get_boot_addr()`, `rproc_load_segments()`, `rproc_parse_fw()`, `rproc_handle_rsc()`, `rproc_find_loaded_rsc_table()`, and `rproc_get_loaded_rsc_table()`. It also declares internal functions for vrings, ELF loader, debugfs, sysfs, cdev, recovery, and address translation.

## Control Flow
The inline wrappers make core lifecycle code callback-driven while preserving defaults: absent optional prepare/unprepare/attach/parse callbacks become no-ops, absent load returns `-EINVAL`, absent vendor resource handling returns `RSC_IGNORED`, and absent loaded-resource-table callbacks return `NULL`. Optional cdev support compiles either real declarations or no-op stubs depending on `CONFIG_REMOTEPROC_CDEV`.

## Dependencies
The header depends on Linux firmware and IRQ return types, plus public remoteproc structures included by consumers. It assumes `struct rproc` and related public types are visible before inline field access is compiled.

## Integration Points
Every listed C file except pure platform headers includes or depends on this header. It is the main contract between `remoteproc_core.c`, `remoteproc_virtio.c`, `remoteproc_elf_loader.c`, `remoteproc_debugfs.c`, and `remoteproc_sysfs.c`. Platform drivers use declared ELF helpers and `rproc_of_parse_firmware()`.

## Risks
Because wrappers silently no-op for several optional callbacks, a missing callback can produce a valid build but different runtime semantics. The cdev stubs intentionally hide missing optional support from callers. `rproc_u64_fit_in_size_t()` must be used before converting firmware-provided 64-bit sizes; missed checks elsewhere would be an overflow risk.

## Test/Build Signals
Compile-time coverage is the main signal: mismatched prototypes or missing declarations would break the framework. Runtime evidence is indirect through successful boot, virtio, debugfs, sysfs, ELF, cdev-optional, and recovery behavior across remoteproc drivers.
