# Research: sources/linux/security/landlock/net.h

## Purpose
Declares Landlock network hook registration and TCP port rule insertion, with stubs for kernels built without INET.

## Important APIs and Data Structures
- `landlock_add_net_hooks()` registers socket hooks when `CONFIG_INET` is enabled.
- `landlock_append_net_rule()` adds a TCP port rule to a ruleset.
- Non-INET builds return `-EAFNOSUPPORT` for rule insertion and do not register hooks.

## Control Flow
Setup calls `landlock_add_net_hooks()` unconditionally; the header resolves it to a real function or no-op. Syscall rule addition can call `landlock_append_net_rule()` and receive `-EAFNOSUPPORT` if networking is unavailable.

## Dependencies
Depends on common Landlock headers and `IS_ENABLED(CONFIG_INET)` matching Makefile inclusion of `net.o`.

## Integration Points
Used by `setup.c` and syscall code outside this subset. The real implementation lives in `net.c`.

## Risks
Stub behavior must match UAPI expectations for network rules on non-INET kernels. Mismatched guards would create unresolved symbols.

## Test/Build Signals
Build with `CONFIG_INET=y` and `CONFIG_INET=n`. Runtime non-INET signal is `-EAFNOSUPPORT` from attempts to add network rules.
