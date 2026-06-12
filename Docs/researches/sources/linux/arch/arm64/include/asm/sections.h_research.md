# Research: sources/linux/arch/arm64/include/asm/sections.h

## Purpose
This header declares arm64 linker-section boundary symbols used by low-level code to identify special text, data, hypervisor, and trampoline regions.

## Important APIs/data structures
It exports numerous linker symbols such as `__alt_instructions`, `__hibernate_exit_text_start/end`, `__hyp_*` ranges, `__idmap_text_start/end`, `__irqentry_text_start/end`, `__entry_tramp_text_start/end`, and `__relocate_new_kernel_start/end`. It also provides `entry_tramp_text_size()`.

## Control flow
The only runtime helper computes trampoline-text size by subtracting the start/end symbol addresses. The rest of the file is declarative.

## Dependencies
It builds on `asm-generic/sections.h` and the linker script’s promise to emit all of these region symbols.

## Integration points
Trap handling (`asm/traps.h`), hibernation, alternative patching, KVM/hyp setup, early boot idmap code, and trampoline-related entry code all depend on these symbols.

## Risks
This header is entirely about linker/layout contracts. If linker scripts or assembly code rename or remove a section without updating these declarations, consumers will either fail to link or reason about the wrong address range at runtime.

## Test/build signals
Link-time resolution is the first signal. Runtime features like entry-range checks, trampoline sizing, hibernation exit, and hypervisor setup provide broader validation.
