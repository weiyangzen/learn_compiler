# Research: sources/linux/arch/arm64/include/asm/kprobes.h

## Purpose
Declares the arm64-specific kprobes and kretprobes control structures and breakpoint handlers used to emulate probed instructions and manage per-CPU probe state.

## Important APIs/Data Structures
Important pieces are `__ARCH_WANT_KPROBES_INSN_SLOT`, `MAX_INSN_SIZE`, `struct prev_kprobe`, `struct kprobe_ctlblk`, `arch_remove_kprobe()`, `kprobe_fault_handler()`, `__kretprobe_trampoline()`, `trampoline_probe_handler()`, and the BRK handlers `kprobe_brk_handler()`, `kprobe_ss_brk_handler()`, and `kretprobe_brk_handler()`.

## Control Flow
When `CONFIG_KPROBES` is enabled, the generic kprobes core uses this header to know that arm64 wants instruction slots up to two instructions long and that probe state is tracked per CPU via `kprobe_ctlblk`. Breakpoint exceptions and single-step completions then route into the declared handlers, while return probes rendezvous through the trampoline symbols.

## Dependencies
Depends on generic kprobes APIs, `asm/probes.h`, `linux/ptrace.h`, per-CPU support, and arm64 BRK-based exception handling.

## Integration Points
Serves as the architecture adapter between generic kprobes infrastructure and arm64 trap handlers. The declared trampoline and fault paths are consumed by the low-level probe decoder and by return-probe bookkeeping.

## Risks
Probe handlers run in fragile exception contexts. Errors in saved IRQ flags, previous-probe nesting, or BRK dispatch can corrupt control flow or deadlock the kernel during instrumentation.

## Test/Build Signals
Signals include successful `CONFIG_KPROBES` builds, selftests that place entry and return probes on arm64 functions, and clean handling of faulting probes without recursive trap storms.
