# Research: sources/linux/tools/include/linux/rcu.h

## Purpose

`rcu.h` is a minimal RCU compatibility shim for tools code. It satisfies Linux APIs that ask about RCU scheduler or CPU state while not implementing a real read-copy-update subsystem.

## Important APIs/Data Structures

The file declares `int rcu_scheduler_active` and defines inline stubs `rcu_lockdep_current_cpu_online()`, `rcu_is_cpu_idle()`, and `rcu_is_watching()`, all returning values that make simple checks succeed. It also defines `rcu_assign_pointer(p, v)` and `RCU_INIT_POINTER(p, v)` as direct assignments.

## Control Flow

There is no real synchronization control flow. Calls collapse to constants or simple assignment statements.

## Dependencies

The header has no includes. It assumes `bool` is already available when `rcu_is_watching()` is parsed, so practical consumers include a type or compiler header before this one.

## Integration Points

It integrates lockdep- or RCU-aware kernel-derived code with single-process tools builds. Code that only needs API presence can compile without pulling in kernel RCU internals.

## Risks

These APIs do not provide memory ordering, grace periods, lifetime management, or reader tracking. Code that depends on true RCU semantics must use another synchronization mechanism in tools builds.

## Test/Build Signals

Build signals are consumers compiling without missing RCU symbols. Functional signals should focus on the surrounding tool behavior; this shim itself can only be checked for direct assignment behavior and expected constant return values.
