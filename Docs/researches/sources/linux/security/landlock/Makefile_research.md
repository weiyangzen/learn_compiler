# Research: sources/linux/security/landlock/Makefile

## Purpose
Builds the `landlock.o` composite object and conditionally includes networking and audit-related Landlock components.

## Important APIs and Data Structures
- Core objects: `setup.o`, `syscalls.o`, `object.o`, `ruleset.o`, `cred.o`, `task.o`, `fs.o`, and `tsync.o`.
- `net.o` is included when `CONFIG_INET` is enabled.
- `id.o`, `audit.o`, and `domain.o` are included when `CONFIG_AUDIT` is enabled.

## Control Flow
Kbuild includes `landlock.o` only for `CONFIG_SECURITY_LANDLOCK`. Conditional object lists line up with `#ifdef CONFIG_AUDIT` and `IS_ENABLED(CONFIG_INET)` paths in headers and C files.

## Dependencies
Depends on core Landlock source files outside this work item as well as the subset listed here. Audit and network objects depend on their respective kernel subsystems.

## Integration Points
The object list must match setup-time calls in `setup.c`: credential, task, filesystem, network, audit ID initialization, and syscall support.

## Risks
If a conditional object is omitted while a non-stub symbol is referenced, link failures occur. If audit objects are included without matching config guards, logging code could bloat non-audit builds.

## Test/Build Signals
Build matrix should cover `CONFIG_AUDIT` on/off and `CONFIG_INET` on/off to validate stub paths in `audit.h`, `domain.h`, `id.h`, and `net.h`.
