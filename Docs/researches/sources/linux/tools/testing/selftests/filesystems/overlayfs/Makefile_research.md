# Research: sources/linux/tools/testing/selftests/filesystems/overlayfs/Makefile

## Purpose
This Makefile builds overlayfs selftests for mount identity in `/proc/maps` and fd-based layer configuration.

## Important APIs/Data Structures
It sets warning flags, kernel header includes, `-lcap`, local headers `../wrappers.h log.h`, and generated programs `dev_in_maps` and `set_layers_via_fds`.

## Control Flow
The standard selftest rules are imported from `../../lib.mk`. The `set_layers_via_fds` target also links `../utils.c`.

## Dependencies
It depends on overlayfs kernel support, libcap, local syscall wrappers, kselftest infrastructure, and kernel headers for the new mount API.

## Integration Points
The generated tests exercise overlayfs behavior through `fsopen`, `fsconfig`, `fsmount`, and mount namespace helpers.

## Risks
Runtime support for overlayfs and new fd-based options is environment-specific; build rules do not detect unsupported kernel behavior.

## Test/Build Signals
Successful build emits `dev_in_maps` and `set_layers_via_fds`; runtime pass/fail comes from kselftest output.
