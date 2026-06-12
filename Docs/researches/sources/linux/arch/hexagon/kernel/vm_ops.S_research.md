# Research: sources/linux/arch/hexagon/kernel/vm_ops.S

## Purpose
This file exposes thin assembly wrappers around Hexagon virtual-machine control instructions. It gives C code callable entry points for low-level VM operations that cannot be expressed directly in portable C.

## Important APIs/Data Structures
Exported entry points include `__vmrte`, `__vmsetvec`, `__vmsetie`, `__vmgetie`, `__vmintop`, `__vmclrmap`, `__vmnewmap`, `__vmcache`, `__vmgettime`, `__vmsettime`, `__vmwait`, `__vmyield`, `__vmstart`, `__vmstop`, `__vmvpid`, `__vmsetregs`, and `__vmgetregs`. These are the primitive architecture APIs consumed by interrupt, time, reset, and MM code.

## Control Flow
Each symbol is effectively a single-purpose wrapper: load arguments in the ABI-prescribed registers, execute the corresponding VM instruction, and return. There is almost no internal branching because the complexity lives in the caller and the VM itself.

## Dependencies
The file depends on `<asm/hexagon_vm.h>` and standard linkage macros. Correct behavior also relies on every caller using the right calling convention and argument semantics for the targeted VM operation.

## Integration Points
This file underpins `irq_cpu.c`, `reset.c`, `time.c`, `dma.c`, and other Hexagon low-level code that manipulates interrupt state, time, mappings, or VM execution. Several symbols are re-exported to modules by `hexagon_ksyms.c`.

## Risks
These are privileged primitives, so a wrong wrapper signature or instruction choice can destabilize the whole architecture port. Because the helpers are thin, any misuse by callers tends to fail far away from the original call site.

## Test/Build Signals
Assembly success is the build signal. Runtime validation comes indirectly from the subsystems that use these wrappers: interrupts, reboot, timers, address-space changes, and module consumers of exported VM helpers.
