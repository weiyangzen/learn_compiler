# Research: sources/linux/drivers/remoteproc/remoteproc_coredump.c

## Purpose
This file implements remoteproc coredump generation. It lets platform drivers register memory segments, select ELF class/machine metadata, and produce a Linux devcoredump either by copying all remote memory into a buffer or by exposing an inline reader that copies from remote memory on demand.

## Important APIs/Data Structures
Exports are `rproc_coredump_cleanup()`, `rproc_coredump_add_segment()`, `rproc_coredump_add_custom_segment()`, `rproc_coredump_set_elf_info()`, `rproc_coredump()`, and `rproc_coredump_using_sections()`. Dump content is described by `struct rproc_dump_segment` entries on `rproc->dump_segments`. Local `struct rproc_coredump_state` carries the active `struct rproc`, generated ELF header buffer, and completion used by inline devcoredump reads.

## Control Flow
Drivers register dump segments before a crash path using normal or custom segment APIs. `rproc_coredump()` validates that dumping is enabled and that an ELF class is configured, computes the ELF header plus program-header size, optionally includes segment data, fills ELF core/program headers, and either calls `dev_coredumpv()` for copied dumps or `dev_coredumpm()` with `rproc_coredump_read()` for inline dumps. `rproc_coredump_read()` first serves the generated header from vmalloc memory, then walks registered segments to copy requested data through `rproc_copy_segment()`. `rproc_coredump_using_sections()` performs the same role with section headers and a string table, using segment `priv` as section names.

## Dependencies
The file depends on devcoredump, vmalloc, completions, ELF helpers from `remoteproc_elf_helpers.h`, and address translation from `rproc_da_to_va()` declared through `remoteproc_internal.h`. It also depends on platform-provided segment registration and optional custom dump callbacks.

## Integration Points
`remoteproc_core.c` installs `rproc_coredump()` as the default `rproc_ops.coredump` callback and invokes `rproc->ops->coredump()` during boot recovery after stopping the crashed processor. STM32 code adds reserved memory and trace buffers to the segment list. Sysfs/debugfs coredump knobs control `rproc->dump_conf`.

## Risks
Inline dumps intentionally stall recovery until userspace reads or devcoredump times out. Invalid address translations are converted to `0xff` bytes, which preserves dump shape but can hide missing mappings unless logs are monitored. Section-based dumps assume `segment->priv` is a valid string. Data-size calculation uses cumulative segment sizes, so unusually large dumps can fail vmalloc or expose long recovery delays. Segment cleanup must run on all shutdown/error paths to avoid stale entries.

## Test/Build Signals
Build signals are exported symbols and successful linkage with ELF helper generated accessors. Runtime signals include devcoredump device creation, "ELF class is not set" on missing metadata, invalid copy request errors, and "Ramdump done" when inline reads reach EOF.
