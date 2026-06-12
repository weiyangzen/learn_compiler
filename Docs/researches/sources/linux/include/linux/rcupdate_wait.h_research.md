# Research: sources/linux/include/linux/rcupdate_wait.h

## Purpose
This header provides helpers for waiting on one or more RCU grace-period domains using callback completion. It also contains small scheduler-facing helpers for rescheduling within RCU read-side sections and detecting blocked preemptible RCU readers.

## Important APIs/Data Structures
`struct rcu_synchronize` combines an `rcu_head`, `completion`, and debug `rcu_gp_oldstate`. `wakeme_after_rcu()` completes an asynchronous wait. `__wait_rcu_gp()` is the implementation hook behind `_wait_rcu_gp()`, `wait_rcu_gp()`, `wait_rcu_gp_state()`, and `synchronize_rcu_mult()`. `cond_resched_rcu()` and `has_rcu_reader_blocked()` provide read-side scheduling utilities.

## Control Flow
The variadic wait macros build arrays of `call_rcu_func_t` callbacks and matching `struct rcu_synchronize` records, then pass them to `__wait_rcu_gp()` for concurrent waiting. `synchronize_rcu_mult()` uses the Tiny RCU shortcut flag because eligible Tiny RCU contexts have already passed a full grace period. `cond_resched_rcu()` temporarily exits and re-enters an RCU read-side critical section only for configurations where this is necessary.

## Dependencies
The header depends on generic RCU callback types, completions, scheduler task state, and `CONFIG_TINY_RCU`, `CONFIG_DEBUG_ATOMIC_SLEEP`, and `CONFIG_PREEMPT_RCU` conditionals.

## Integration Points
Users include teardown paths that must wait for multiple RCU flavors, such as classic RCU plus tasks RCU. The macros integrate with RCU implementations by accepting callback functions rather than hard-coding a single grace-period domain.

## Risks
Variadic macro misuse can pass an incompatible callback function. Sleeping behavior depends on the selected task state. `has_rcu_reader_blocked()` is meaningful only for preemptible RCU and should not be treated as a universal blocked-reader detector.

## Test/Build Signals
Build signals include successful compilation across Tiny, Tree, preemptible, and non-preemptible RCU configs. Runtime signals include callback completion, absence of atomic-sleep warnings around `cond_resched_rcu()`, and correct wait behavior for multi-domain synchronization.
