# Research: sources/linux/arch/arm64/mm/ptdump_debugfs.c

## Purpose
This file is the minimal debugfs wrapper around the ARM64 page-table dump walker. It exposes a `seq_file` view that calls into the architecture ptdump core.

## Important APIs/Data Structures
- `ptdump_show()` retrieves `struct ptdump_info` from `seq_file->private` and calls `ptdump_walk()`.
- `DEFINE_SHOW_ATTRIBUTE(ptdump)` generates the standard open/read/llseek/release file operations.
- `ptdump_debugfs_register()` creates the read-only debugfs file.

## Control Flow
- Another subsystem, normally `ptdump.c`, passes a populated `struct ptdump_info` plus a debugfs file name to `ptdump_debugfs_register()`.
- When the file is read, `ptdump_show()` runs and delegates the full rendering to `ptdump_walk()`.

## Dependencies
- `debugfs`, `seq_file`, and the ARM64 `ptdump` API.

## Integration Points
- This file is the bridge from internal page-table dump state to the user-visible `debugfs` node such as `kernel_page_tables`.

## Risks
- It assumes the lifetime of the supplied `struct ptdump_info` outlives the debugfs file.
- There is no policy here beyond filesystem permissions, so accidental registration of sensitive walks would expose them directly.

## Test/Build Signals
- `DEFINE_SHOW_ATTRIBUTE(ptdump)` is the main generated interface signal.
- `debugfs_create_file(name, 0400, NULL, info, &ptdump_fops)` shows the file is read-only and rooted at the default debugfs directory.
