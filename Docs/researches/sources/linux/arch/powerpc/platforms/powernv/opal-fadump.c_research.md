# Research: sources/linux/arch/powerpc/platforms/powernv/opal-fadump.c

## Purpose
This file provides the PowerNV implementation of firmware-assisted dump (fadump) using OPAL MPIPL services. It supports both registering a crashing kernel's boot-memory regions for preservation and processing the preserved dump in a capture kernel.

## Important APIs/Data Structures
- `struct fadump_ops opal_fadump_ops`: PowerNV fadump vtable.
- Metadata/state globals:
  - `opal_fdm_active`
  - `opal_cpu_metadata`
  - `opal_fdm`
- Registration and teardown:
  - `opal_fadump_setup_metadata()`
  - `opal_fadump_register()`
  - `opal_fadump_unregister()`
  - `opal_fadump_invalidate()`
  - `opal_fadump_cleanup()`
- Crash processing:
  - `opal_fadump_process()`
  - `opal_fadump_build_cpu_notes()`
  - `opal_fadump_trigger()`
- DT discovery entrypoint `opal_fadump_dt_scan()`.
- Shared metadata helper header `opal-fadump.h`.

## Control Flow
- DT scanning differs by build mode:
  - With `CONFIG_PRESERVE_FA_DUMP`, `opal_fadump_dt_scan()` only detects an active dump and marks memory above `boot_mem_top` as preserved for a later processing kernel.
  - Without it, `opal_fadump_dt_scan()` also installs `fadump_conf->ops`, validates firmware compatibility, detects active MPIPL boots, loads kernel/CPU metadata tags, and populates dump configuration from preserved metadata.
- Registration path for a live kernel:
  - `opal_fadump_setup_metadata()` reserves the tail of the dump reservation for kernel metadata and registers OPAL tags for kernel metadata and boot-memory top.
  - `opal_fadump_init_mem_struct()` serializes boot-memory source/destination ranges into the OPAL metadata structure and records the fadump header address.
  - `opal_fadump_register()` iterates each range and calls `opal_mpipl_update(OPAL_MPIPL_ADD_RANGE, ...)`, handling resource exhaustion and failure cleanup.
- Capture-kernel processing:
  - `opal_fadump_process()` finds the crash header and marks `kernel_initiated` when appropriate.
  - `opal_fadump_build_cpu_notes()` uses firmware CPU state data when valid, converts register blocks into ELF notes, and falls back to only the crashing CPU's saved registers when firmware CPU data is absent or invalid.
  - `opal_fadump_region_show()` reports preserved source/destination ranges and how many bytes were actually dumped.
- Invalidating or unregistering uses `opal_mpipl_update()` with `REMOVE_ALL` or `FREE_PRESERVED_MEMORY`.
- Crash triggering records the crashing CPU PIR and requests `opal_cec_reboot2(OPAL_REBOOT_MPIPL, ...)`.

## Dependencies
- Generic fadump infrastructure via `struct fw_dump`, crash dump headers, and ELF note helpers.
- OPAL MPIPL tags and range update APIs.
- Firmware-provided metadata and CPU state data formats defined partly in `opal-fadump.h`.
- Device-tree `dump` node compatibility and `fw-load-area` constraints.

## Integration Points
- Supplies the PowerNV `fadump_ops` implementation to generic crash dump code.
- Shares metadata conventions with `opal-core.c`, which can also export OPAL firmware core data after MPIPL.
- Uses OPAL reboot services to trigger MPIPL instead of a normal reboot path.

## Risks
- The design trusts preserved firmware metadata and only partially guards version mismatches, warning that the resulting core may be corrupted.
- Partial registration is explicitly possible when firmware range limits are reached; the code proceeds but warns that vmcore fidelity may be degraded.
- CPU-state reconstruction depends on firmware HDAT format correctness and endianness handling.
- The file has two substantially different compile-time modes, so behavior differs materially with `CONFIG_PRESERVE_FA_DUMP`.

## Test/Build Signals
- Built when either `CONFIG_FA_DUMP` or `CONFIG_PRESERVE_FA_DUMP` selects `opal-fadump.o`.
- The file is activated through early DT scanning and generic fadump integration rather than a standalone initcall in this unit.
- Runtime signals include logs showing active firmware-assisted dump detection, successful MPIPL range registration, and valid vmcore/CPU notes in the capture kernel.
