# Research: sources/linux/arch/arm/mm/ptdump_debugfs.c

## Purpose
This small file exposes ARM page-table dumps through `debugfs`, providing a minimal glue layer between the generic `ptdump` walker and a read-only debugfs file.

## Important APIs/Data Structures
- `ptdump_show(struct seq_file *m, void *v)` fetches `struct ptdump_info *` from `m->private` and calls `ptdump_walk_pgd`.
- `DEFINE_SHOW_ATTRIBUTE(ptdump)` generates the `file_operations` wrapper around the show function.
- `ptdump_debugfs_register(struct ptdump_info *info, const char *name)` creates the debugfs entry.

## Control Flow
- Registration code calls `ptdump_debugfs_register`, which installs a debugfs file named by the caller with `info` as private data.
- When userspace reads the file, the generated show/open plumbing reaches `ptdump_show`, which invokes the page-table walker and writes formatted output to the `seq_file`.
- The file itself does not interpret page tables; it delegates all decoding to `ptdump_walk_pgd`.

## Dependencies
- Includes `<linux/debugfs.h>`, `<linux/seq_file.h>`, and `<asm/ptdump.h>`.
- Requires debugfs to be available at runtime and a valid `struct ptdump_info` provided by the caller.

## Integration Points
- Provides the ARM-specific registration helper that other MM/debug code can call when exposing page-table dumps.
- Depends on `ptdump_walk_pgd` and the `struct ptdump_info` contract defined in ARM ptdump support.

## Risks
- The file is tiny, so most risk is misuse: passing invalid `ptdump_info`, registering duplicate names, or assuming debugfs exists in production.
- Since the permissions are read-only (`0400`), changing them would alter the security/debugging surface.

## Test/Build Signals
- Build signal is successful compilation against seq_file/debugfs APIs.
- Runtime validation is seeing the expected debugfs file and correct page-table output when read.
- No dedicated tests are present here.

