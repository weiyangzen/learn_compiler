# Research: sources/linux/arch/sh/kernel/kdebugfs.c

## Purpose
Creates the top-level SH debugfs directory.

## Important APIs/Data Structures
- Key functions: `arch_kdebugfs_init()`
- Exported symbols: `arch_debugfs_dir`

## Control Flow
arch_kdebugfs_init() creates a `sh` directory in debugfs and publishes the resulting dentry through arch_debugfs_dir; arch_initcall wires it into early architecture init.

## Dependencies
- Included headers indicate dependencies on `linux/module.h`, `linux/init.h`, `linux/debugfs.h`.
- Lifecycle hooks are wired through initcalls: `arch_kdebugfs_init`.

## Integration Points
Other SH-specific debugfs producers can hang files beneath arch_debugfs_dir instead of creating their own top-level roots.

## Risks
Low functional risk, but null or duplicate directory handling matters because other debugfs users may assume the exported dentry is valid once initcall ordering reaches them.

## Test/Build Signals
- Build signals are the export and arch_initcall. Runtime signal is the presence of `/sys/kernel/debug/sh` and successful child-file creation by other SH code.
- Observed initcall hooks in the source: `arch_kdebugfs_init`.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
