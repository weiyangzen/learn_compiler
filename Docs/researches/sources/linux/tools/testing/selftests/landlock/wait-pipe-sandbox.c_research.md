# Research: sources/linux/tools/testing/selftests/landlock/wait-pipe-sandbox.c

## Purpose
Helper that synchronizes with a parent, validates an inherited Landlock signal restriction, adds filesystem and signal layers, and tests expected denials.

## Important APIs/Data Structures
Uses `sync_with()` around pipe read/write, `landlock_ruleset_attr` for filesystem read-dir and signal scope layers, `landlock_restrict_self`, `kill(getppid(), 0)`, and `open("/", O_DIRECTORY)`.

## Control Flow
After parsing two pipe fd arguments, the program first lets the parent test its layer, verifies parent signaling is denied, synchronizes again, installs a filesystem-denying layer, verifies signal and directory access denials, synchronizes a third time, installs a signal-scoped layer, and verifies filesystem and signal denials.

## Dependencies
Depends on `wrappers.h`, inherited `PR_SET_NO_NEW_PRIVS`, and parent-provided synchronization pipes.

## Integration Points
Used by Landlock audit exec tests to exercise stacked restrictions across exec/helper boundaries.

## Risks
Because it exits on first unexpected access success, diagnostics identify the failed expectation but not full parent state. It assumes parent already installed an initial signal-denying layer.

## Test/Build Signals
Success is exit status `0` after all pipe handshakes and denial checks. Failures return `1` with stderr messages.
