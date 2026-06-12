# Research: sources/linux/include/linux/kprobes.h

## Purpose
This header defines the kernel probes and return probes API, including probe descriptors, handlers, optimized/ftrace/rethook integration, architecture hooks, blacklist support, and disabled-configuration stubs.

## Important APIs/Data Structures
`struct kprobe` describes an instruction probe with hash/list linkage, missed count, address or symbol+offset, pre/post handlers, saved opcode, architecture-specific instruction copy, and flags. Handler typedefs define pre, post, and return-probe callbacks.
`struct kretprobe`, `struct kretprobe_instance`, and `struct kretprobe_holder` model function-return probes, per-instance data, and rethook or legacy trampoline backing. `struct kprobe_blacklist_entry`, `struct kretprobe_blackpoint`, `struct kprobe_insn_cache`, and `struct optimized_kprobe` support blacklist, instruction slot, and optimized-probe machinery.
Public APIs include register/unregister for kprobes and kretprobes, enable/disable, lookup, ftrace handling, exception notification, kallsym integration, page-fault handling, and task flush/free-init hooks.

## Control Flow
Registration resolves symbol/address, asks architecture code to prepare and arm the probe, then exceptions or ftrace callbacks invoke handlers. Return probes replace or hook return paths and invoke entry/return handlers with per-instance data. Optimized probes may replace breakpoint flow with architecture jump optimization. Fault handling checks current per-CPU probe state before delegating to kprobe fault recovery.

## Dependencies
The header depends on compiler/linkage/list/notifier/SMP/percpu/spinlock/RCU/mutex/ftrace/objpool/rethook support and architecture `asm/kprobes.h`. Features are gated by `CONFIG_KPROBES`, `CONFIG_KRETPROBES`, `CONFIG_OPTPROBES`, `CONFIG_KPROBES_ON_FTRACE`, and `CONFIG_KRETPROBE_ON_RETHOOK`.

## Integration Points
It integrates dynamic instrumentation with trap handlers, ftrace, rethook, kallsyms, KGDB blocklists, architecture instruction decoding/patching, module/init memory lifecycle, and exception notifiers.

## Risks
Probe handlers execute in sensitive contexts and must avoid recursion, sleeping, and probing blacklisted code. Disabled builds return `-EOPNOTSUPP` or conservative blacklist values. Return-probe `maxactive` and data size limits can cause missed events. Architecture slot and optimization hooks must maintain instruction safety.

## Test/Build Signals
Tests should cover address and symbol registration, handler invocation order, enable/disable, unregister races, kretprobe maxactive/missed counts, blacklist enforcement, ftrace-backed probes, optimized probes, page-fault recovery, and disabled-config stubs.
