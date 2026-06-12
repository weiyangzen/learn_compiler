# Research: sources/linux/arch/x86/kernel/relocate_kernel_64.S

## Purpose
- Implements the 64-bit kexec relocation/control stub, including preserve-context jumps, page swapping, and optional debug exception/serial output support inside the relocation environment.

## Important APIs/Data Structures
- Main entrypoint `relocate_kernel`.
- Helper routines `identity_mapped`, `virtual_mapped`, `swap_pages`.
- Control data in `.data..relocate_kernel`: saved CRs/RSP, control/swap/table page addresses, backup page map, debug UART settings, synthetic GDT/IDT.
- Debug support routines `pr_char_8250`, `pr_char_8250_mmio32`, `pr_qword`, `kexec_debug_exc_vectors`, `exc_handler`.

## Control Flow
- `relocate_kernel` saves register/flag state, invalidates current GDT/IDT, switches to the identity-mapped page tables, disables global-page and LASS features to ensure RWX relocation code, saves control state, and jumps to the physical copy.
- `identity_mapped` loads a minimal debug GDT/IDT, normalizes CR0/CR4, optionally flushes caches for memory-encryption incoherency, executes `swap_pages`, and either zeroes registers and returns into the new image or performs preserve-context call-and-return sequencing.
- Preserve-context flow calls the purgatory/start address on a swap-page stack, re-swaps pages, jumps back to the virtual mapping, and restores saved CRs/GDT plus callee state in `virtual_mapped`.
- `swap_pages` walks the kexec indirection format and either copies or true-swaps pages depending on the `RELOC_KERNEL_PRESERVE_CONTEXT` flag.
- The debug exception vectors and serial-print routines provide a minimal crash-reporting environment if faults occur during relocation.

## Dependencies
- Depends on kexec control-page conventions, paging/control-register semantics, x86 feature bits such as TDX guest and CET, and optional kexec debug UART parameters.

## Integration Points
- Serves as the executable payload copied into the control page by the x86_64 kexec implementation.
- The debug exception vector block can be installed by surrounding kexec code for low-level fault diagnosis.

## Risks
- This code deliberately tears down normal descriptor tables and manipulates paging state in a tiny standalone environment; correctness margins are narrow.
- Memory-encryption, LA57, CET, LASS, and preserve-context support all add architecture-dependent complexity to the handoff.
- Debug exception handling intentionally only returns from `#BP`; all other exceptions halt in place.

## Test/Build Signals
- As with the 32-bit version, meaningful validation is runtime kexec success, especially for `CONFIG_KEXEC_JUMP` and encrypted-memory platforms.
- The presence of dedicated debug UART and exception-print code is a signal that relocation failures are expected to be hard to diagnose otherwise.

