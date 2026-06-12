# Research: sources/linux/arch/mips/kernel/head.S

## Purpose
This file provides the earliest MIPS kernel entry code. It establishes initial CP0 status, clears `.bss`, records firmware arguments, sets up the boot stack, handles relocatable-kernel handoff, and defines the SMP secondary CPU bootstrap entry.

## Important APIs/Data Structures
- Entry symbols are `_stext`, `__kernel_entry`, `kernel_entry`, and `smp_bootstrap`.
- Macros `setup_c0_status_pri` and `setup_c0_status_sec` prepare initial `CP0_STATUS` for primary and secondary CPUs.
- The file stores boot arguments into `fw_arg0`..`fw_arg3` and switches to `init_thread_union`.

## Control Flow
- Optional raw boot begins at `__kernel_entry`, which immediately jumps into `kernel_entry`.
- `kernel_entry` performs CPU-specific `kernel_entry_setup`, normalizes status bits, jumps to the linked virtual address, clears `.bss`, stores firmware args, and builds the initial kernel stack.
- In relocatable builds it calls `relocate_kernel`, repoints the stack into the relocated image, then jumps to the returned entry with `jr.hb`.
- Non-relocatable builds jump directly to `start_kernel`; SMP secondaries enter through `smp_bootstrap` and branch to `start_secondary`.

## Dependencies
- Uses low-level assembler helpers from `<asm/asmmacro.h>`, `<asm/stackframe.h>`, and `kernel-entry-init.h`.
- Consumes linker-provided symbols such as `__bss_start`, `__bss_stop`, `init_thread_union`, and `_THREAD_SIZE`.
- Depends on C entry points `start_kernel`, `start_secondary`, and optional `relocate_kernel`.

## Integration Points
- This is the architectural root of kernel execution on MIPS.
- Firmware argument persistence feeds the later board/firmware parsing path.
- SMP board code must arrange stack/gp state before jumping to `smp_bootstrap`.

## Risks
- Any mistake here happens before normal diagnostics, memory allocators, or exception handling exist.
- Stack and relocation setup are especially brittle because they are reused immediately by all later boot code.

## Test/Build Signals
- Successful boot past `start_kernel` is the main runtime signal.
- Relocatable kernels additionally validate the `relocate_kernel` path, while SMP systems validate `smp_bootstrap` and secondary CPU bring-up.
