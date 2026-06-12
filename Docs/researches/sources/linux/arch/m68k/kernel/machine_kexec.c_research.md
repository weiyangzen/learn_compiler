# Research: sources/linux/arch/m68k/kernel/machine_kexec.c

## Purpose
This file implements the machine-dependent side of m68k kexec: copying the relocation stub into control-code memory, shutting off normal execution, and jumping into the new kernel image.

## Important APIs/data structures
Important functions are `machine_kexec_prepare()`, `machine_kexec_cleanup()`, `machine_shutdown()`, `machine_crash_shutdown()`, and `machine_kexec()`. The core data path uses `struct kimage`, `image->control_code_page`, `image->head`, and `image->start`. It calls the assembly stub via `relocate_kernel_t`.

## Control flow
The prepare/cleanup/shutdown hooks are currently stubs. `machine_kexec()` copies `relocate_new_kernel` into the control-code page, disables local interrupts, flushes caches, packs CPU/MMU flags into one word, and tail-calls the relocation code with the segment list pointer and target entry address.

## Dependencies
It depends on Linux kexec infrastructure, page helpers, reboot interfaces, and m68k globals `m68k_cputype` and `m68k_mmutype`. It pairs directly with `relocate_kernel.S`.

## Integration points
`relocate_kernel.S` performs the actual page copying, MMU teardown, cache flush, and final jump. The image layout and control page come from the generic kexec loader.

## Risks
This is a no-return path with very little validation. If the relocation stub size, control page mapping, or CPU/MMU flags are wrong, the old kernel is already mostly gone and recovery is unlikely.

## Test/build signals
Build linkage to `relocate_new_kernel` and `relocate_new_kernel_size` is essential. Runtime validation is only a successful kexec transition; there are no local safety checks beyond cache flush and IRQ disable.
