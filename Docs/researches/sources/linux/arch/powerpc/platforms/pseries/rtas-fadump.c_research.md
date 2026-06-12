# Research: sources/linux/arch/powerpc/platforms/pseries/rtas-fadump.c

## Purpose
This file implements RTAS firmware-assisted dump support on PowerVM. It constructs the dump-memory registration structure, registers/unregisters or invalidates dump state with firmware, parses active dump metadata in the capture kernel, and converts saved CPU-state data into ELF notes for vmcore consumption.

## Important APIs/Data Structures
- Global dump structures: `fdm` for the pending registration and `fdm_active` for firmware-provided active dump metadata.
- Registration helpers: `rtas_fadump_init_mem_struct()`, `rtas_fadump_register()`, `rtas_fadump_unregister()`, and `rtas_fadump_invalidate()`.
- Dump-processing helpers: `rtas_fadump_get_config()`, `rtas_fadump_process()`, `rtas_fadump_build_cpu_notes()`, and register parsers such as `rtas_fadump_set_regval()`.
- `rtas_fadump_ops`: operation table exported into the generic fadump framework.

## Control Flow
Early DT scanning via `rtas_fadump_dt_scan()` discovers whether firmware-assisted dump is supported, records the `ibm,configure-kernel-dump` token, parses section-size properties, and, if an active dump exists, reconstructs the boot-memory layout from `ibm,kernel-dump`. When the normal kernel registers a future dump, `rtas_fadump_init_mem_struct()` lays out CPU-state, HPTE, boot-memory, and parameter sections in `fdm`, and `rtas_fadump_register()` submits the exact used portion of that structure to RTAS. In a capture kernel, `rtas_fadump_process()` validates the dumped sections and `rtas_fadump_build_cpu_notes()` walks the firmware register-save format to rebuild ELF cpu notes.

## Dependencies
It depends on the generic powerpc fadump framework, RTAS call helpers, OF flat-device-tree access, crash dump helpers, and the layout definitions in `rtas-fadump.h`. The CPU-note path also depends on generic ELF note builders from the fadump core.

## Integration Points
The core integration point is the `struct fadump_ops` table used by the generic fadump infrastructure. It also interacts with firmware through `ibm,configure-kernel-dump`, with kdump/vmcore consumers through the rebuilt ELF notes, and with DT boot properties for active-dump discovery.

## Risks
This code is sensitive to exact firmware layout contracts: section counts, section sizes, and packed register-save formats must all match PAPR/firmware expectations. Registration uses busy-delay retry loops with no explicit upper bound. The capture-kernel path trusts firmware-provided dump sections enough to map addresses and parse saved CPU data, so validation failures are fatal to dump processing.

## Test/Build Signals
There is no local initcall; the code is activated through DT scanning in the broader fadump path. Runtime signals include info logs for successful registration or active-dump detection and error logs on registration, invalidation, or CPU-note parsing failures. Real validation requires fadump-capable PowerVM firmware and end-to-end crash/capture testing.
