# Research: sources/linux/kernel/liveupdate/Kconfig

## Purpose
This Kconfig menu defines build-time feature switches for Kexec Handover and the Live Update Orchestrator. It constrains the feature set to architectures and memory initialization modes that can support preserving state across kexec.

## Important APIs and Data Structures
The configuration symbols are `KEXEC_HANDOVER`, `KEXEC_HANDOVER_DEBUG`, `KEXEC_HANDOVER_DEBUGFS`, `KEXEC_HANDOVER_ENABLE_DEFAULT`, `LIVEUPDATE`, and `LIVEUPDATE_MEMFD`. These symbols gate source files and compile-time branches throughout the liveupdate subsystem.

## Control Flow
There is no executable control flow, but symbol selection controls runtime availability. `KEXEC_HANDOVER` selects KHO dependencies such as `KEXEC_FILE`, `LIBFDT`, `CMA`, and `MEMBLOCK_KHO_SCRATCH`. `LIVEUPDATE` depends on KHO. `LIVEUPDATE_MEMFD` adds memfd preservation support when live update, memfd, and shmem are available.

## Dependencies
The menu depends on `!DEFERRED_STRUCT_PAGE_INIT`. KHO further depends on architecture support for KHO and kexec file loading. Debugfs support selects `DEBUG_FS`.

## Integration Points
`Makefile` uses these symbols to build KHO, debug helpers, debugfs, and `luo.o`. The C files use `IS_ENABLED()` and `#ifdef` paths for defaults, debugfs stubs, and optional debug checks.

## Risks
Incorrect dependencies could expose live update on platforms that cannot preserve and restore memory safely. Enabling debugfs exposes binary FDT blobs and scratch metadata to root through debugfs.

## Test/Build Signals
Build matrix coverage should include KHO off, KHO on, debug on, debugfs on/off, liveupdate on, and liveupdate memfd support. Kconfig dependency tests should verify that impossible architecture and deferred page-init combinations do not select these features.
