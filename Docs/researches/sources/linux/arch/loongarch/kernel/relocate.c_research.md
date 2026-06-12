# Research: sources/linux/arch/loongarch/kernel/relocate.c

## Purpose
Performs early kernel relocation and optional KASLR placement for LoongArch at boot, then reports relocation offsets on panic.

## Important APIs/data structures
- `relocate_kernel()` is the main boot-time entry point.
- `relocate_relative()` applies `R_LARCH_RELATIVE` and optional RELR fixups against `reloc_offset`.
- `relocate_absolute()` rewrites absolute load-immediate instruction sequences described by `struct rela_la_abs`.
- `reloc_offset` tracks the final delta from `VMLINUX_LOAD_ADDRESS`.

## Control flow
- Boot command line is early-mapped from `fw_arg1` and copied into `boot_command_line`.
- If KASLR is enabled and not suppressed by `nokaslr`, hibernation resume arguments, or `kexec_file`, the code picks an aligned randomized destination beyond the original kernel image.
- When relocation is required, it copies the kernel image to the new address, flushes caches, updates `__current_thread_info`, and patches the relocated copy of `reloc_offset`.
- Relative relocations are then replayed against the new base, and absolute instruction sequences are rewritten for the randomized offset.
- A panic notifier later prints relocation information if the kernel moved.

## Dependencies
- ELF relocation metadata from linker-defined sections, boot parameters, early ioremap, and section symbols.
- Setup/boot code that invokes `relocate_kernel()` before normal initialization.
- `machine_kexec_file.c` intentionally appends `kexec_file` so this code disables KASLR on file-loaded kernels.

## Integration points
- Bridges early firmware command-line state to the rest of kernel boot.
- The panic notifier adds relocation visibility to crash diagnostics.

## Risks
- Early relocation runs before most subsystems exist; mistakes in copy, cache flush, or fixups are fatal and hard to debug.
- KASLR suppression logic is policy-heavy and must remain synchronized with hibernation and kexec behavior.
- The random source is intentionally simple early-boot entropy, not a strong CSPRNG.

## Test/build signals
- Built when relocation/KASLR support is enabled.
- Boot logs on panic include relocation offsets; ordinary successful randomized boots are otherwise mostly silent.
- A working randomized boot and correct symbol addresses in crash reports are the main runtime indicators.
