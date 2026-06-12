# Research: sources/linux/arch/x86/kernel/hw_breakpoint.c

## Purpose
Implements the x86 backend for Linux hardware breakpoints using debug registers DR0-DR7. It translates perf breakpoint attributes into architecture encodings, installs and removes breakpoints on each CPU, protects sensitive entry-area addresses from being watched, restores debug state on context transitions, and handles `#DB` notifications for perf and ptrace users.

## Important APIs/Data Structures
- Per-CPU state `cpu_dr7`, `cpu_debugreg[]`, and `bp_per_reg[]` mirror the live hardware debug register contents and ownership.
- `encode_dr7()` and `decode_dr7()` convert between Linux breakpoint semantics and the DR7 bitfield encoding.
- `arch_install_hw_breakpoint()` and `arch_uninstall_hw_breakpoint()` allocate/free a hardware slot and update DR7 plus optional AMD address masks.
- `hw_breakpoint_arch_parse()` and its helpers validate requested types, lengths, alignment, and AMD range-breakpoint rules.
- `hw_breakpoint_restore()` and `hw_breakpoint_exceptions_notify()` reconnect saved debug state to context-switch/KVM paths and `DIE_DEBUG` exception handling.

## Control Flow
When a breakpoint is requested, the backend first validates the address range, rejects overlaps with CPU entry structures, translates the abstract perf request into x86 `len/type/mask` fields, and checks alignment. Installation then scans the per-CPU slot array, writes the address into DR0-DR3, updates the cached DR7 image, publishes it to the live DR7 register, and programs any AMD range mask. On a debug exception, the notifier examines the incoming DR6 trap bits, walks all active slots, ignores merged TF-vs-instruction-breakpoint corner cases, clears handled trap bits, reports each hit through `perf_bp_event()`, and sets RF on execute breakpoints to avoid immediate recursion. Ptrace teardown and restore paths clear or reapply the cached register state around task/KVM transitions.

## Dependencies
Depends on perf-event and generic hw_breakpoint infrastructure, x86 debug-register helpers, task/thread structures, kprobe blacklist checks, per-CPU descriptor/TLB data, and die-notifier delivery for `#DB`.

## Integration Points
This file is the architecture backend used by perf hardware breakpoints, ptrace DR emulation, and KVM debug-state restoration. It also coordinates with fragile CPU-entry structures by explicitly forbidding watchpoints on data the entry path touches.

## Risks
Debug-register handling is NMI- and exception-sensitive, so ordering between cached `cpu_dr7` and the real DR7 register matters. The CPU-entry exclusion logic is also security- and stability-relevant: missing a sensitive range could make normal entry code trigger spurious `#DB` faults in unrecoverable contexts.

## Test/Build Signals
Build signals are successful compilation across 32/64-bit and AMD breakpoint-extension configurations. Runtime signals are working perf/ptrace breakpoints, correct `#DB` delivery through the notifier path, and absence of recursion or entry-path breakage when breakpoints are active.
