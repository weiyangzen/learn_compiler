# Research: sources/linux/include/linux/sysrq.h

## Purpose
Defines the Magic SysRq key operation interface and feature masks used to register emergency keyboard or driver-triggered commands.

## Important APIs/Data Structures
`struct sysrq_key_op` contains a key handler, help text, action text, and enable mask. Masks such as `SYSRQ_ENABLE_LOG`, `SYSRQ_ENABLE_SYNC`, `SYSRQ_ENABLE_BOOT`, and `SYSRQ_ENABLE_RTNICE` classify operations. With `CONFIG_MAGIC_SYSRQ`, APIs include `handle_sysrq()`, `__handle_sysrq()`, `register_sysrq_key()`, `unregister_sysrq_key()`, `sysrq_toggle_support()`, `sysrq_mask()`, and `__sysrq_reboot_op`.

## Control Flow
Drivers or core code register an operation for a key. Input paths call `handle_sysrq()` or `__handle_sysrq()`, optionally checking the configured mask before invoking the operation handler.

## Dependencies
The header uses errno and fixed-width integer types. Feature behavior depends entirely on `CONFIG_MAGIC_SYSRQ`.

## Integration Points
Keyboard, serial, tty, and low-level recovery paths use this API to trigger dumps, syncs, reboots, signal delivery, and logging commands.

## Risks
Handlers can execute under emergency conditions and must be robust. Disabled builds return `-EINVAL` for registration and silently ignore key handling, which callers must tolerate. Enable-mask mistakes can expose powerful operations unexpectedly.

## Test/Build Signals
Compile both enabled and disabled SysRq configurations. Runtime tests should register/unregister keys, verify mask enforcement, and confirm disabled builds produce no unresolved references.
