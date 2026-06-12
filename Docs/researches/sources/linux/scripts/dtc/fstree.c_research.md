# Research: sources/linux/scripts/dtc/fstree.c

## Purpose
`fstree.c` imports a directory hierarchy as a device tree. Directories become nodes, regular files become properties, and each file's raw bytes become the property value.

## Important APIs/Data Structures
- `dt_from_fs(const char *dirname)` is the public entry point and returns a `struct dt_info`.
- `read_fstree(const char *dirname)` recursively builds a `struct node` from a filesystem directory.
- Uses live-tree constructors `build_node()`, `build_property()`, `name_node()`, `add_property()`, `add_child()`, `build_dt_info()`, and `guess_boot_cpuid()`.

## Control Flow
`dt_from_fs()` calls `read_fstree()` on the requested root directory, names that root node `""`, and wraps it in a `dt_info` with `DTSF_V1`. `read_fstree()` opens the directory, skips `.` and `..`, stats each entry, and branches by file type. Regular files are opened in binary mode and copied into a property named after the directory entry. Subdirectories are recursively converted into child nodes and named after the entry.

## Dependencies
- Includes `dtc.h` for tree/data helpers and fatal error handling.
- Uses POSIX directory/stat APIs from `<dirent.h>` and `<sys/stat.h>`.
- Uses libc file I/O and `errno` reporting.

## Integration Points
- Serves dtc's filesystem input mode, where a pre-expanded device tree can be represented as directories and files.
- Hands the resulting tree to the same validation, sorting, and output pipeline as parsed DTS or blob input.
- File contents are opaque property bytes, so downstream interpretation is handled by dtc checks and output serializers.

## Risks
- Only regular files and directories are represented; symlinks, devices, and other file types are silently ignored.
- Directory iteration order is filesystem-dependent unless a later `sort_tree()` pass is applied.
- File-open failures are warnings, not fatal errors, so missing/unreadable properties can lead to partial trees.
- It reads each regular file according to `st_size`; racing file changes can produce short or stale reads depending on `data_copy_file()` behavior.

## Test/Build Signals
- Build signal: host dtc links successfully with POSIX directory functions.
- Functional signal: a directory containing files and nested directories converts to matching properties and nodes.
- Error-path signal: nonexistent root directory dies with a clear `opendir()` error, while unreadable regular files warn and continue.
