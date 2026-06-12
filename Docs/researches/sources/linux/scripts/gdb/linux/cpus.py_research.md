# Research: sources/linux/scripts/gdb/linux/cpus.py

## Purpose
`cpus.py` provides per-CPU helpers for Linux kernel debugging in GDB. It lists CPU masks, resolves per-CPU variables/pointers, and returns the current task for supported architectures.

## Important APIs/data structures
- `get_current_cpu()` supports QEMU gdbserver and KGDB.
- `per_cpu(var_ptr, cpu)` applies `__per_cpu_offset` or sparc trap-block base.
- `cpu_list()` iterates bitmasks such as `__cpu_online_mask`.
- Commands/functions: `lx-cpus`, `$lx_per_cpu`, `$lx_per_cpu_ptr`, and `$lx_current`.

## Control flow
CPU mask iteration caches mask data until GDB stop/new-objfile events invalidate it. Per-CPU resolution chooses current CPU when `-1` is supplied. Current-task lookup dispatches by target architecture: x86/UML, aarch64, and riscv have specific register/symbol logic.

## Dependencies
It depends on GDB Python, `linux.tasks`, and `linux.utils`, including architecture and gdbserver detection helpers.

## Integration points
Other helper modules, notably `interrupts.py`, use `each_online_cpu()` and `per_cpu()` to print per-CPU data. User-facing functions expose per-CPU access in GDB expressions.

## Risks
Unsupported gdbservers or architectures raise GDB errors. Cached masks can be stale between hotplug changes until an invalidating event. Current-task logic depends on architecture-specific register conventions.

## Test/build signals
Signals include correct CPU mask lists, valid per-CPU variable values compared with kernel state, and `$lx_current()` returning the expected task on supported arches.
