# Research: sources/linux/fs/xfs/xfs_hooks.h

## Purpose
`xfs_hooks.h` defines the optional XFS live hook abstraction. It exposes real notifier-chain helpers when `CONFIG_XFS_LIVE_HOOKS` is enabled and no-op stubs otherwise, allowing callers to compile unconditionally.

## Important APIs/Data Structures
- Enabled config: `struct xfs_hooks` wraps `struct blocking_notifier_head`; `struct xfs_hook` wraps `struct notifier_block`.
- `DEFINE_STATIC_XFS_HOOK_SWITCH`, `xfs_hooks_switch_on`, `xfs_hooks_switch_off`, and `xfs_hooks_switched_on` wrap static keys for low-overhead disabled hooks.
- `xfs_hook_setup` initializes a hook callback and zero priority.
- Function declarations cover init/add/delete/call.
- Disabled config: empty `struct xfs_hooks`, empty switch macros, false `xfs_hooks_switched_on`, no-op init, and `NOTIFY_DONE` calls.

## Control Flow
- Hook providers define a chain and static switch, initialize the chain, and call it only when switched on.
- Hook consumers initialize `struct xfs_hook`, register it, switch on if needed, and later unregister/switch off.
- With live hooks disabled, the same call sites collapse to no-ops or `false`.

## Dependencies
- Depends on Linux notifier blocks and static keys in enabled builds.
- Depends on kernel `NOTIFY_*` return values.
- The static-key note warns about CPU hotplug locking and memory reclaim/writeback lock interactions when switching.

## Integration Points
- Provides compile-time feature gating for optional XFS live hook users.
- The no-op API lets source files avoid pervasive `#ifdef CONFIG_XFS_LIVE_HOOKS` around every hook call.
- Hook callbacks use the notifier function signature and can recover their container because `nb` is first.

## Risks
- Static branch inc/dec can take locks that interact poorly with memory reclaim; callers must not toggle hooks under reclaim/writeback-sensitive locks.
- Disabled builds return `false` from `xfs_hooks_switched_on`, so callers must not rely on side effects in arguments hidden behind conditional evaluation.
- Priority is forced to zero by `xfs_hook_setup`; callers needing ordering must customize after setup.

## Test/Build Signals
- Both enabled and disabled configurations should compile.
- Enabled tests should confirm switch macros gate call sites and notifier registration works.
- Disabled tests should confirm callers do not require storage or runtime side effects from hook calls.
