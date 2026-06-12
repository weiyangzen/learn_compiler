# Research: sources/linux/include/linux/srcutree.h

## Purpose
This header defines the scalable Tree SRCU implementation data structures, static initializers, state constants, and fast read-side primitives.

## Important APIs/Data Structures
Important structures are `srcu_ctr`, `srcu_data`, `srcu_node`, `srcu_usage`, and `srcu_struct`. Macros define initialization states such as `SRCU_SIZE_SMALL` through `SRCU_SIZE_BIG`, grace-period states, expedited counter states, and `DEFINE_SRCU*()` variants for normal, static, fast, and fast-updown SRCU instances. APIs include `__srcu_read_lock()`, `synchronize_srcu_expedited()`, `srcu_barrier()`, `srcu_expedite_current()`, `srcu_torture_stats_print()`, fast counter conversion helpers, and `srcu_check_read_flavor()`.

## Control Flow
Tree SRCU uses per-CPU `srcu_data`, a combining tree of `srcu_node` objects when scaled up, and callback/work state in `srcu_usage`. Fast readers increment per-CPU counters and return counter pointers; unlocks decrement matching counters. Initialization can start small and transition through allocation/wait states before becoming fully large-tree SRCU.

## Dependencies
It depends on per-CPU counters, spinlocks, mutexes, delayed work, SRCU callback lists, RCU sequence counters, lockdep, and the public wrapper logic in `srcu.h`.

## Integration Points
`srcu.h` includes this file under `CONFIG_TREE_SRCU`. RCU torture, callback execution, expedited grace periods, and lockdep/prove-RCU read-flavor checking all integrate through these definitions.

## Risks
Risks include corrupting per-CPU counter pointer/index relationships, mishandling dynamic transition from small to big SRCU, mixing read flavors, and failing to drain callback or barrier state during teardown.

## Test/Build Signals
Signals include `CONFIG_TREE_SRCU` builds, rcutorture coverage for normal/fast/updown/NMI readers, callback fanout stress, expedited grace-period tests, CPU hotplug behavior, and lockdep/prove-RCU warnings for flavor misuse.
