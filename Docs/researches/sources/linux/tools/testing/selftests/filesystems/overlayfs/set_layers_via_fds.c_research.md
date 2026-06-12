# Research: sources/linux/tools/testing/selftests/filesystems/overlayfs/set_layers_via_fds.c

## Purpose
This file tests overlayfs configuration using layer directory file descriptors instead of path strings, including many lower layers, data layers, detached mount fds, and credential override options.

## Important APIs/Data Structures
The `set_layers_via_fds` fixture stores a `pidfd` used to clean up child processes. Tests use arrays of layer fds, `fsopen("overlay")`, `FSCONFIG_SET_FD`, `lowerdir+`, `datadir+`, `upperdir`, `workdir`, `override_creds`, `nooverride_creds`, and user namespace helpers from `utils.h`.

## Control Flow
Each test unshares a mount namespace, creates a tmpfs workspace, opens directories as fds, configures an overlay fscontext, calls `FSCONFIG_CMD_CREATE`, mounts it, and often validates `/proc/self/mountinfo`. Specialized cases test the 500-layer limit, O_PATH fds, detached mount fds from `open_tree`, valid/invalid credential override from child/user namespaces, and capability dropping that should make `mknodat()` fail with `EPERM`.

## Dependencies
It depends on overlayfs fd-based fsconfig support, tmpfs, mount namespaces, pidfd helpers, libcap capabilities, `open_tree`, `move_mount`, and local wrappers/utilities.

## Integration Points
The test is linked with `../utils.c` and interacts with overlayfs's new mount API parameter parser.

## Risks
Tests assume specific overlayfs option names and limits, such as failure of a 501st lower layer. Credential tests are sensitive to user namespace and capability policy.

## Test/Build Signals
Passing kselftest output demonstrates successful fd-based layer setup and expected failures for invalid options or permission-restricted operations.
