# Research: sources/linux/security/integrity/ima/ima_kexec.c

## Purpose
This file preserves and restores IMA measurement lists across kexec boots and validates previous-kernel measurement buffer ranges.

## Important APIs/data structures
- Under `CONFIG_IMA_KEXEC`, `ima_add_kexec_buffer()` reserves a segment in a kexec image for measurements.
- `ima_kexec_post_load()` maps the reserved segment and registers a reboot notifier.
- `ima_update_kexec_buffer()` dumps measurements into the mapped segment during kexec.
- `ima_measure_kexec_event()` measures metadata about kexec buffer sizing/counts.
- `ima_load_kexec_buffer()` restores a previous kernel's measurement list.
- `ima_validate_range()` verifies a physical buffer lies in available RAM.

## Control flow
On kexec load, the code estimates binary measurement size plus extra memory, allocates a seq buffer, adds an aligned kexec segment, and records the segment location. After load it maps the segment and registers a reboot notifier. During kexec execution, it serializes the append-only measurement list with an `ima_kexec_hdr`, copies it to the mapped segment, and unmaps it. Early in the next kernel, `ima_load_kexec_buffer()` retrieves and restores the list if available.

## Dependencies
The file depends on kexec image/buffer APIs, reboot notifiers, vmalloc, IMA measurement list serialization, architecture memory range checks, overflow checking, and optional device-tree/platform kexec buffer discovery.

## Integration points
`ima_init.c` calls `ima_load_kexec_buffer()` before digest initialization. Kexec syscall paths call `ima_add_kexec_buffer()` and `ima_kexec_post_load()`. Buffer restore feeds `ima_restore_measurement_list()`.

## Risks
Buffer sizing must leave room for measurements added between load and execute; too small a segment causes dump failure. Crash kernels skip buffer addition. Range validation prevents trusting invalid physical memory from a previous kernel.

## Test/build signals
Tests should load a kexec image, confirm an IMA segment is added, perform kexec, and verify prior measurements are restored. Logs report allocation, dump, mapping, and restore failures.
