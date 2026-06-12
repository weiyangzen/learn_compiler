# Research: sources/linux/scripts/gdb/linux/proc.py

## Purpose
`proc.py` implements GDB commands that approximate selected `/proc` views: command line, kernel version, I/O resources, mounts, and flattened device-tree dumping.

## Important APIs/Data Structures
Commands include `lx-cmdline`, `lx-version`, `lx-iomem`, `lx-ioports`, `lx-mounts`, and `lx-fdtdump`. Helper data includes `FS_INFO`, `MNT_INFO`, cached `struct mount` type, recursive `get_resources()`, mount option formatter `info_opts()`, and FDT header conversion `fdthdr_to_cpu()`.

## Control Flow
The simple commands print `saved_command_line` and `linux_banner`. Resource commands traverse `iomem_resource` or `ioport_resource` child/sibling trees. `lx-mounts` resolves a PID to a task, obtains its mount namespace, walks the namespace mount rbtree, reconstructs pathnames through parent dentries, and prints mount options. `lx-fdtdump` validates FDT magic, reads the blob from `initial_boot_params`, and writes it to a local file.

## Dependencies
The module uses `linux.constants`, `utils`, `tasks`, `lists`, `vfs`, `rbtree`, and Python `struct`. It depends on kernel globals and VFS/mount layout debug info.

## Integration Points
`tasks.py`, `vfs.py`, and `rbtree.py` provide the main traversal primitives. The commands are user-facing debugger equivalents for common procfs diagnostics.

## Risks
Mount output cannot call filesystem `show_options` methods, so it only reports directly inspectable flags. Recursive dentry traversal can be confused by corrupted parent links. `lx-fdtdump` writes to the debugger host and requires `CONFIG_OF`.

## Test/Build Signals
Compare command output with `/proc/cmdline`, `/proc/version`, `/proc/iomem`, `/proc/ioports`, `/proc/mounts`, and a known DTB on a live or captured target with matching debug info.
