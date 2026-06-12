# Research: sources/linux/arch/parisc/kernel/kexec.c

## Purpose
`kexec.c` provides the machine-specific execution side of kexec on PA-RISC: stop secondary CPUs, install relocation code in a fixmap page, populate architecture handoff values, and jump into the relocation stub that boots the replacement kernel.

## Important APIs/data structures
- `machine_shutdown()`: stops other CPUs before kexec/reboot.
- `machine_kexec(struct kimage *image)`: main transition routine.
- `machine_kexec_prepare(struct kimage *image)`: currently just logs image layout.
- Debug helpers:
  - `kexec_show_segment_info()`
  - `kexec_image_info()`
- External relocation stub inputs:
  - `relocate_new_kernel`
  - `relocate_new_kernel_size`
  - offset globals for command line, initrd, and free-memory handoff

## Control flow
- `machine_shutdown()` sends SMP stop IPIs and busy-waits until only one CPU remains online.
- `machine_kexec()`:
  - maps `image->control_code_page` at `FIX_TEXT_KEXEC`
  - flushes caches
  - copies the relocation stub into that fixmap page
  - writes PA-RISC-specific handoff values into known offsets inside the stub (`arch.cmdline`, `arch.initrd_start`, `arch.initrd_end`, `PAGE0->mem_free`)
  - flushes caches/TLBs again, disables local IRQs, and calls the relocation entry
  - on 64-bit, wraps the stub address in an `Elf64_Fdesc`
- `machine_kexec_prepare()` emits debug information but performs no validation.

## Dependencies
- Generic kexec structures from `linux/kexec.h`.
- PA-RISC cache/TLB flush helpers and fixmap support.
- `dereference_function_descriptor()` for the relocation stub copy source.
- SMP stop path from `smp_send_stop()`.

## Integration points
- Used by the generic `kexec_load` path after image preparation.
- Consumes `image->arch` fields populated by `kexec_file.c` or userspace kexec loaders.
- The relocation stub is the bridge between the old kernel and the next kernel’s physical entry.

## Risks
- Minimal validation in `machine_kexec_prepare()` means most correctness depends on the generic loader and the relocation stub ABI staying synchronized with the offset globals.
- Failure to stop secondary CPUs or flush caches/TLBs cleanly would corrupt the transition.
- The 64-bit function descriptor wrapper is essential; calling raw text instead of a descriptor would fail on PA-RISC64.

## Test/build signals
- Runtime signal is a successful kexec handoff with preserved cmdline/initrd metadata.
- Debug builds can use `kexec_dprintk` and the local `pr_debug` image dump to inspect segment placement.
- SMP behavior matters because `machine_shutdown()` is meaningful only when multiple CPUs are online.
