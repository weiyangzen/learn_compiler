# Research: sources/linux/fs/autofs/init.c

## Purpose
This file registers and unregisters the autofs filesystem module. It binds the VFS filesystem type named `autofs` to the mount context setup and superblock teardown implemented elsewhere.

## Important APIs/Data Structures
The central object is `struct file_system_type autofs_fs_type`, with `.name = "autofs"`, `.init_fs_context = autofs_init_fs_context`, `.parameters = autofs_param_specs`, and `.kill_sb = autofs_kill_sb`. Module entry and exit are `init_autofs_fs` and `exit_autofs_fs`.

## Control Flow
Module initialization first calls `autofs_dev_ioctl_init`, then registers `autofs_fs_type`. If registration fails, it unwinds the device ioctl setup. Module exit reverses the order by shutting down the ioctl device side and unregistering the filesystem.

## Dependencies
It depends on `autofs_i.h` for filesystem declarations, the module/init framework, VFS `register_filesystem` and `unregister_filesystem`, and the autofs misc-device ioctl setup functions.

## Integration Points
This is the entry point connecting autofs to the kernel filesystem registry. Successful registration lets mount requests reach `inode.c` through `autofs_init_fs_context`, while teardown reaches `autofs_kill_sb`.

## Risks
The main risk is ordering: the ioctl side must not remain registered if filesystem registration fails, and exit must stop ioctl access before the filesystem type disappears. Since this file only wires lifecycle callbacks, most behavioral risk lives in the callbacks.

## Test/Build Signals
Build signals are module aliases for `autofs` and successful linkage against `autofs_dev_ioctl_init`, `autofs_dev_ioctl_exit`, `autofs_init_fs_context`, `autofs_param_specs`, and `autofs_kill_sb`. Runtime signals are successful module load/unload and mount attempts resolving to the autofs fs context parser.
