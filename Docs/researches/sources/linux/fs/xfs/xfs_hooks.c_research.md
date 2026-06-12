# Research: sources/linux/fs/xfs/xfs_hooks.c

## Purpose
`xfs_hooks.c` provides the runtime implementation of generic XFS hook chains when live hooks are enabled. It wraps Linux blocking notifier chains behind XFS-specific helper functions.

## Important APIs/Data Structures
- `xfs_hooks_init` initializes a `struct xfs_hooks` notifier head.
- `xfs_hooks_add` registers a `struct xfs_hook` and asserts that the notifier callback is present.
- `xfs_hooks_del` unregisters a hook.
- `xfs_hooks_call` invokes the blocking notifier chain for an action value and private data pointer.
- `struct xfs_hook` embeds `struct notifier_block` at offset zero, enforced by `BUILD_BUG_ON`.

## Control Flow
- Hook-chain owners initialize a chain.
- Subscribers call setup from the header, then register with `xfs_hooks_add`.
- Event producers call `xfs_hooks_call`, which delegates to `blocking_notifier_call_chain`.
- Subscribers unregister before teardown.

## Dependencies
- Depends on `xfs_hooks.h` definitions, Linux notifier infrastructure, and XFS assert/trace include environment.
- The file assumes `CONFIG_XFS_LIVE_HOOKS` supplies meaningful struct definitions; the header provides no-op alternatives when disabled.

## Integration Points
- Used by XFS subsystems that want optional live observation or intervention points without hard-coding callback lists.
- Static-key switch helpers in the header are expected to guard calls so the notifier chain overhead is avoided when unused.

## Risks
- Blocking notifier callbacks can sleep, so callers must not invoke hook chains while holding locks incompatible with sleeping callbacks.
- `xfs_hook.nb` must remain first in `struct xfs_hook`; the offset assertion protects casting assumptions.
- Registration and static-key enable/disable ordering is external to this file and must avoid enabling calls before hooks are ready.

## Test/Build Signals
- Build coverage requires `CONFIG_XFS_LIVE_HOOKS` paths to compile with notifier types available.
- Unit-style coverage can initialize a chain, add multiple hooks, verify callback order/return semantics, and delete hooks.
- Lockdep or sleep-in-atomic warnings during hook calls indicate misuse by callers rather than this wrapper.
