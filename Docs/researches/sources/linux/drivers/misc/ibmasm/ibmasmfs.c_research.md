# Research: sources/linux/drivers/misc/ibmasm/ibmasmfs.c

## Purpose
Implements `ibmasmfs`, a pseudo-filesystem exposing IBM ASM service processors to userspace for dot commands, event reads, reverse heartbeats, and remote-video setting registers.

## Important APIs/Data Structures
Public functions are `ibmasmfs_register()`, `ibmasmfs_unregister()`, and `ibmasmfs_add_sp()`. It defines per-open state for command, event, and reverse-heartbeat files. File operations cover `command`, `event`, `reverse_heartbeat`, and remote video setting files.

## Control Flow
Filesystem registration installs a single-superblock pseudo-fs. Mount fill creates a root inode and then iterates the global `service_processors` list, creating one directory per SP with command/event/reverse-heartbeat files and a `remote_video` subdirectory with `width`, `height`, and `depth`. Command writes validate a dot command, execute it, and wait; command reads return the completed buffer once. Event reads register a reader and block until an event arrives; event writes cancel. Reverse-heartbeat reads run the heartbeat loop; writes stop it. Remote setting files read/write MMIO registers directly.

## Dependencies
Depends on VFS pseudo-filesystem helpers, simple directory operations, user-copy helpers, `ibmasm.h`, `remote.h`, and `dot_command.h`.

## Integration Points
`module.c` registers the filesystem at module init and adds service processors after successful device setup. User applications mount `ibmasmfs` to interact with the service processor.

## Risks
The global service-processor list is not protected while mounts create files. Files store raw `struct service_processor *` pointers and MMIO addresses, so device removal while mounted/open would be dangerous unless external lifetime rules prevent it. Remote setting writes use `simple_strtoul()` and write unvalidated values to hardware registers.

## Test/Build Signals
Runtime signals include successful `mount -t ibmasmfs`, expected directory hierarchy per service processor, command write/read cycles, blocking event reads and cancellation, reverse heartbeat stop behavior, and remote video setting register reads/writes.
