# Research: sources/linux/include/linux/rcu_notifier.h

## Purpose
This header declares the RCU CPU stall notifier interface while avoiding include loops with the main RCU header.

## Important APIs/data structures
`RCU_STALL_NOTIFY_NORM` and `RCU_STALL_NOTIFY_EXP` identify normal and expedited stall-notifier actions. When `CONFIG_RCU_STALL_COMMON` and `CONFIG_RCU_CPU_STALL_NOTIFIER` are enabled, APIs are `rcu_stall_chain_notifier_register()` and `rcu_stall_chain_notifier_unregister()`. Otherwise, inline stubs return `-EEXIST` and `-ENOENT`.

## Control flow
Consumers register a notifier block to observe RCU CPU stall warnings. RCU stall code later invokes the chain with an action code. Disabled builds reject registration through deterministic stub errors.

## Dependencies
Enabled builds include notifier and type definitions. Stub returns rely on errno constants being visible in the kernel include environment.

## Integration points
Diagnostics and platform code that need to react to RCU stalls use this interface without depending on `rcupdate.h` internals.

## Risks
Consumers must handle registration failure in configurations without stall notifier support. Action codes are simple macros, so callback code must distinguish normal and expedited stalls explicitly.

## Test/build signals
Signals include builds with stall notifier enabled and disabled, successful notifier registration/unregistration, callback invocation for normal and expedited stall paths, and correct handling of stub error returns.
