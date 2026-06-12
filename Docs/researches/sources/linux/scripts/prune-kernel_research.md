# Research: sources/linux/scripts/prune-kernel

## Purpose
`prune-kernel` removes old locally installed kernel boot files and module trees.

## Important APIs/Data Structures
It accepts kernel release names as positional arguments and checks each against RPM ownership and the running `uname -r`.

## Control Flow
For each release, it keeps RPM-owned module trees, keeps the running kernel, otherwise removes matching `/boot` files and `/lib/modules/<release>`, then calls `new-kernel-pkg --remove` or `kernel-install remove` when available.

## Dependencies
It depends on Bash, `rpm`, `uname`, `rm`, and optional `new-kernel-pkg` or `kernel-install`.

## Integration Points
It is a local cleanup helper for systems where repeated custom kernel installs fill `/boot` and `/lib/modules`.

## Risks
It performs destructive deletes based on arguments. It assumes RPM-based ownership checks and hardcoded boot filename conventions.

## Test/Build Signals
Output lines state `keeping` or `removing` each release; removed releases should no longer have corresponding `/boot` files or module directories.
