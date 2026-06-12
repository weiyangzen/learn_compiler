# Research: sources/linux/arch/loongarch/kernel/relocate_kernel.S

## Purpose
Contains the executable relocation stub used by `kexec` to copy destination pages into place and jump into the next kernel, plus a secondary-CPU wait loop for SMP kexec.

## Important APIs/data structures
- `relocate_new_kernel` is the copied control-code entry used by `machine_kexec.c`.
- `kexec_smp_wait` is the loop where secondary CPUs park until the boot CPU publishes a start PC in the mailbox.
- `relocate_new_kernel_size` exports the stub size for copying.

## Control flow
- The stub receives firmware and entry arguments plus the current indirection page pointer.
- It walks the kexec page-list encoding, remembering destination pages, following indirection pages, and copying source pages word-by-word into the selected destination page.
- When the `IND_DONE` marker is reached, it issues instruction/data barriers and jumps to the new kernel entry in `a3` without disturbing the other boot arguments.
- Secondary CPUs repeatedly poll mailbox register 0 until the boot CPU publishes the resume PC, then convert it into cached address space and jump there.

## Dependencies
- Kexec page-list flag definitions from `<linux/kexec.h>`, mailbox/IOCSR definitions, and cached/uncached address helpers.
- `machine_kexec.c` copies this stub into the safe control buffer and computes `kexec_smp_wait`’s relocated address.

## Integration points
- This is the architecture-specific code that actually makes a `kexec -e` transition happen after Linux has quiesced the machine.

## Risks
- The page-list walker is tiny and non-defensive; malformed metadata would miscopy the target kernel.
- The mailbox-based secondary wakeup protocol must match the platform SMP boot mechanism exactly.

## Test/build signals
- Runtime validation is successful `kexec` transitions and secondaries parking/rejoining correctly.
- `relocate_new_kernel_size` gives an explicit copy-size contract to C code.
