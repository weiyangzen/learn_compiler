# Research: sources/linux/drivers/of/kexec.c

## Purpose
`kexec.c` prepares a modified FDT for a kexec or crash-kexec target kernel. It removes stale reservations and properties from the current kernel, adds next-kernel initrd, command line, crash metadata, entropy seeds, IMA buffer metadata, and kexec handover properties.

## Important APIs/Data Structures
- `of_kexec_alloc_and_setup_fdt()` is the main allocator and mutator for the next-kernel FDT.
- `ima_get_kexec_buffer()` and `ima_free_kexec_buffer()` read and free an IMA buffer inherited from a previous kernel when `CONFIG_HAVE_IMA_KEXEC` is enabled.
- Internal helpers: `fdt_find_and_del_mem_rsv()`, `get_addr_size_cells()`, `do_get_kexec_buffer()`, `remove_ima_buffer()`, `setup_ima_buffer()`, `kho_add_chosen()`.
- Constants: `RNG_SEED_SIZE` and `FDT_EXTRA_SPACE`.

## Control Flow
The main function sizes a new FDT buffer from the current `initial_boot_params`, command line length, fixed extra space, and caller-supplied extra space. It opens the current FDT into the new buffer, removes the reservation for the current DTB, ensures `/chosen` exists, deletes stale crash-related properties, and removes old initrd reservations if present. It then adds or removes `linux,initrd-start/end`.

For crash images it appends `linux,elfcorehdr`, optional `linux,dmcryptkeys`, memory reservations for both, and `linux,usable-memory-range` entries derived from crashkernel resources. It updates kexec handover properties when configured, sets or removes `bootargs`, replaces `kaslr-seed`, adds `rng-seed` when RNG is initialized, tags `linux,booted-from-kexec`, removes stale IMA buffer metadata, and optionally adds a new IMA buffer reservation.

## Dependencies
This file depends on libfdt, kexec image fields, memblock, IMA APIs, random APIs, root cell helpers from OF core, global `of_chosen`, `initial_boot_params`, and `initial_boot_params_pa`. Crash-dump and kexec-handover support are compile-time conditional.

## Integration Points
Architecture kexec file-load code calls `of_kexec_alloc_and_setup_fdt()` before handing the image to firmware or the relocation path. IMA uses the buffer helpers to transfer measurement logs across kernels. Crash dump kernels consume the chosen-node metadata populated here and parsed later by `fdt.c`.

## Risks
FDT mutation must keep enough free space for appended properties and reservations; underestimating `extra_fdt_size` causes libfdt failures. Reservation deletion treats malformed reservation tables as fatal but ignores missing reservations in several expected cases. Entropy seed properties are omitted when the RNG is not initialized, producing notice-level logs. Address/size decoding depends on current root cell counts, so malformed root cells can break inherited buffer parsing.

## Test/Build Signals
Build coverage varies with `CONFIG_KEXEC`, `CONFIG_IMA_KEXEC`, `CONFIG_HAVE_IMA_KEXEC`, `CONFIG_CRASH_DUMP`, and `CONFIG_KEXEC_HANDOVER`. Runtime validation comes from successful kexec boot, crash-kernel boot, IMA log handoff, and libfdt error paths logged as setup failures.
