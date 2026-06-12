# Research: sources/linux/include/linux/notifier.h

## Purpose
`notifier.h` defines the kernel notifier-chain API used to broadcast lifecycle or state-change events to registered callbacks. It supports atomic, blocking, raw, and SRCU-protected chains for different locking and sleepability requirements.

## Important APIs/Data Structures
- `struct notifier_block` stores a callback, RCU next pointer, and priority.
- `notifier_fn_t` callbacks receive the notifier block, an action code, and event data.
- `struct atomic_notifier_head`, `blocking_notifier_head`, `raw_notifier_head`, and `srcu_notifier_head` represent the four chain types.
- Initialization macros include `ATOMIC_NOTIFIER_HEAD`, `BLOCKING_NOTIFIER_HEAD`, `RAW_NOTIFIER_HEAD`, `SRCU_NOTIFIER_HEAD`, and their init variants.
- Event constants in this header include `NETLINK_URELEASE` and keyboard notifier event codes.

## Control Flow
Clients register a `notifier_block` with the appropriate chain type. When an event occurs, the chain walker invokes callbacks in priority order until callbacks complete or a stop condition is reached, depending on implementation details outside this header. Locking policy is selected by chain type: spinlock for atomic, rwsem for blocking, caller-owned locking for raw, and SRCU for low-overhead read-side traversal.

## Dependencies
The header depends on `linux/errno.h`, `linux/mutex.h`, `linux/rwsem.h`, and `linux/srcu.h`. The actual registration, unregistration, and call-chain functions are declared in this family of APIs and implemented outside the header.

## Integration Points
Subsystems use notifier chains for cross-module event delivery, including netdevice, reboot, suspend/hibernate, virtual terminal, keyboard, and NVMEM events. Modules can subscribe without hard-coding direct callback lists into the owning subsystem.

## Risks
Choosing the wrong chain type can cause sleeping in atomic context or insufficient synchronization. The header explicitly warns that unregister calls for atomic, blocking, and SRCU chains must not run from within their own call chain. Raw chains require callers to provide all serialization.

## Test/Build Signals
Useful tests register multiple priorities and verify callback ordering, stop-code handling, and unregister behavior. Build coverage should include `CONFIG_TREE_SRCU` and non-SRCU variants. Runtime diagnostics should focus on lockdep warnings, sleep-in-atomic reports, and stale callback use after module unload.
