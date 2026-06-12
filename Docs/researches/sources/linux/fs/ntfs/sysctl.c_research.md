# Research: sources/linux/fs/ntfs/sysctl.c

## Purpose
This file implements the legacy NTFS driver's optional debug sysctl registration. It is compiled only when both `DEBUG` and `CONFIG_SYSCTL` are enabled.

## Important APIs/Data Structures
The primary API is `ntfs_sysctl(int add)`. The file defines a `ctl_table` entry named `ntfs-debug`, backed by the global `debug_msgs` variable from the debug subsystem, and stores the registered `ctl_table_header` in `sysctls_root_table`.

## Control Flow
When `ntfs_sysctl(1)` is called during driver initialization, it registers the table under `fs/ntfs`. Failure to obtain a header returns `-ENOMEM`. When `ntfs_sysctl(0)` is called during cleanup or registration rollback, it unregisters `sysctls_root_table` and clears the pointer.

## Dependencies
The implementation depends on `<linux/proc_fs.h>`, `<linux/sysctl.h>`, `<linux/module.h>`, local `sysctl.h`, and `debug.h`. The proc handler is the kernel's `proc_dointvec`.

## Integration Points
`super.c` calls `ntfs_sysctl(1)` in `init_ntfs_fs` after slab cache creation and calls `ntfs_sysctl(0)` on failure rollback and module exit. The resulting `/proc/sys/fs/ntfs/ntfs-debug` knob controls debug message behavior for the driver.

## Risks
The file is hidden behind preprocessor guards, so non-debug builds have no object-level symbol here and rely on the inline stub in `sysctl.h`. The unregister path assumes it is paired with a successful register path. If future call sites invoke removal without prior registration, `unregister_sysctl_table(NULL)` behavior must remain acceptable.

## Test/Build Signals
Relevant build checks are `DEBUG=y CONFIG_SYSCTL=y`, `DEBUG=y CONFIG_SYSCTL=n`, and non-debug builds. Runtime checks are presence of `/proc/sys/fs/ntfs/ntfs-debug`, successful writes of integer values, and clean module unload without sysctl leaks.
