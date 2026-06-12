# Research: sources/linux/arch/x86/boot/startup/la57toggle.S

## Purpose
Provides the 32-bit trampoline template used to toggle CR4.LA57 and switch between 4-level and 5-level paging during compressed x86_64 boot.

## Important APIs/Data Structures
- `trampoline_32bit_src` is the copyable trampoline body placed in low memory by `pgtable_64.c`.
- Local labels preserve and restore 64-bit callee-save registers across the mode transition.
- `trampoline_ljmp_imm_offset` publishes the location of the far-jump immediate that callers must patch after copying the template.

## Control Flow
The trampoline begins in 64-bit mode, saves all callee-save registers plus the high half of RSP, and uses a far return to enter compatibility mode. In 32-bit mode it disables paging, loads the caller-prepared top-level page table into CR3, ensures EFER.LME is set, toggles CR4.LA57, reenables paging, and finally uses a patched far jump back to 64-bit mode. Back in long mode it reconstructs RSP, restores preserved registers, and returns normally.

## Dependencies
Depends on x86 segment constants, MSR definitions, and the copy/patch logic in `boot/compressed/pgtable_64.c`.

## Integration Points
This file is not called directly in place; `pgtable_64.c` copies it into a low-memory buffer that is reachable in 32-bit mode, patches the far-jump immediate, and executes it as a function.

## Risks
The trampoline has a strict size budget enforced with `.org`, so even small changes can break the copy buffer contract. It also assumes the caller already built a valid temporary CR3 and that the hypervisor will tolerate the EFER/CR4 sequence.

## Test/Build Signals
Build signal is assembly success plus the size check not overflowing `TRAMPOLINE_32BIT_CODE_SIZE`. Runtime signal is a clean LA57 toggle without losing return state or crashing when paging mode changes.
