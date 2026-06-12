# Research: sources/linux/arch/s390/kernel/kdebugfs.c

## Purpose
Creates and exports the root debugfs directory for s390 architecture-specific debug files.

## Important APIs/Data Structures
- `struct dentry *arch_debugfs_dir`: exported root directory handle.
- `arch_kdebugfs_init()`: `postcore_initcall` that creates `debugfs_create_dir("s390", NULL)`.

## Control Flow
- During postcore init, the file creates `/sys/kernel/debug/s390` and stores the dentry in `arch_debugfs_dir`.
- Later architecture code reuses that directory when adding debugfs files.

## Dependencies
- Depends on debugfs infrastructure and the initcall framework.

## Integration Points
- `hiperdispatch.c` places its counters below `arch_debugfs_dir`.
- Any future s390 debugfs publisher can use the exported symbol instead of creating its own root.

## Risks
- Minimal; the main failure mode is a missing directory, which leaves dependent debugfs files uncreated or under a null parent.

## Test/Build Signals
- Boot-time visibility of `/sys/kernel/debug/s390` is the practical runtime signal.
- The file has no tests and almost no logic.
