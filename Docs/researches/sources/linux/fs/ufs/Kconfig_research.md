# Research: sources/linux/fs/ufs/Kconfig

## Purpose
`Kconfig` declares the kernel configuration options controlling UFS filesystem support, experimental write support, and debug logging.

## Important APIs/Data Structures
- `CONFIG_UFS_FS` is a tristate option for UFS filesystem support, depends on `BLOCK`, and selects `BUFFER_HEAD`.
- `CONFIG_UFS_FS_WRITE` enables dangerous experimental write support and depends on `UFS_FS`.
- `CONFIG_UFS_DEBUG` enables additional debug output and depends on `UFS_FS`.

## Control Flow
There is no runtime control flow. Kconfig dependency resolution controls whether the UFS module/object files are built and whether debug/write code paths are compiled or allowed by surrounding source.

## Dependencies
The main dependency is block-device support. The `BUFFER_HEAD` selection is required by the UFS implementation, which uses buffer heads throughout inode, directory, allocation, and cylinder-group code.

## Integration Points
`Makefile` consumes `CONFIG_UFS_FS` to build `ufs.o`. Debug configuration feeds `ccflags-$(CONFIG_UFS_DEBUG)` in the Makefile. Source files reference UFS write support and debug helpers through headers not in this work item.

## Risks
The user-visible prompt labels UFS support as read-only, while a separate dangerous write option exists. Misconfiguration can expose experimental write paths on filesystems with complex allocation and endian variants. Debug mode can produce large logs.

## Test/Build Signals
Build matrix signals are `UFS_FS=n`, built-in, and module, with and without `UFS_DEBUG`, and with `UFS_FS_WRITE` enabled. Documentation references `Documentation/admin-guide/ufs.rst` for operational guidance.

