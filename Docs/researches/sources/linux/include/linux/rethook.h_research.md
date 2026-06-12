# Research: sources/linux/include/linux/rethook.h

## Purpose
This header defines the generic return-hook interface backed by a list-based shadow stack. It is used by instrumentation code that needs to replace a function return address and run a handler when the function returns.

## Important APIs/data structures
`rethook_handler_t` is the callback type. `struct rethook` stores user data, an RCU-protected handler pointer, an object pool of nodes, and RCU state. `struct rethook_node` stores list linkage, owning rethook, original return address, and frame. APIs include allocation/free/stop, node get/recycle, hook installation, return-address lookup, arch preparation/trampoline/fixup hooks, and `rethook_trampoline_handler`.

## Control flow
Instrumentation obtains a node from the rethook pool, calls `rethook_hook` to replace the return path using architecture code, and later the trampoline handler invokes the registered handler and recycles state. Task flush cleanup is enabled only with `CONFIG_RETHOOK`.

## Dependencies
It includes compiler, objpool, kallsyms, llist, and RCU headers. It depends on architecture implementations of `arch_rethook_prepare`, `arch_rethook_trampoline`, and optional return fixup.

## Integration points
It integrates generic tracing/probing infrastructure with architecture-specific return-address manipulation and per-task rethook lists.

## Risks
Return-address manipulation is fragile: bad frame tracking can corrupt control flow. RCU and pool lifetime rules matter because `rethook` is self-destructive after nodes are freed. Architecture trampoline correctness is critical.

## Test/build signals
Signals include builds with `CONFIG_RETHOOK`, probe tests that hook function returns, nested return-hook coverage, task exit flush tests, and architecture trampoline/fixup validation.
