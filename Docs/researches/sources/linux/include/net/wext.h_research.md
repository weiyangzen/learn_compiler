# Research: sources/linux/include/net/wext.h

## Purpose
This header declares Wireless Extensions ioctl, proc, statistics, commit, and private-handler entry points, with stubs for configurations where WEXT support is disabled.

## Important APIs/Data Structures
- `wext_handle_ioctl()` and `compat_wext_handle_ioctl()` dispatch native and compat wireless ioctls when `CONFIG_WEXT_CORE` is enabled.
- `get_wireless_stats()` retrieves per-device wireless statistics.
- `call_commit_handler()` invokes a device commit callback.
- `wext_proc_init()` and `wext_proc_exit()` manage per-net proc entries.
- `ioctl_private_call()`, `compat_private_call()`, and `iw_handler_get_private()` support private wireless handlers when `CONFIG_WEXT_PRIV` is enabled.

## Control Flow
Networking ioctl paths pass commands and user arguments to WEXT handlers. WEXT-capable drivers provide handlers and stats through netdevice wireless extension fields. Proc setup installs per-net reporting, and private ioctl paths dispatch driver-specific commands if enabled.

## Dependencies
The header depends on net namespaces, netdevices, socket ioctl argument conventions, user pointers, compat pointers, and wireless extension UAPI types such as `iwreq`, `iw_request_info`, and `iw_statistics`.

## Integration Points
It connects legacy wireless drivers and userspace tools to networking ioctl/proc infrastructure. The private-handler section integrates driver-specific WEXT commands with both native and compat syscall paths.

## Risks
WEXT is legacy and ioctl-heavy, so user pointer handling and compat translation are high-risk. Disabled configurations return `-EINVAL` or no-op, which callers must handle. Private handlers are driver-specific and can vary in validation quality.

## Test/Build Signals
Build should cover `CONFIG_WEXT_CORE`, `CONFIG_WEXT_PROC`, and `CONFIG_WEXT_PRIV` enabled/disabled combinations. Runtime tests should exercise standard and compat ioctls, proc entry lifecycle per namespace, stats retrieval, commit callbacks, and private ioctl validation.
