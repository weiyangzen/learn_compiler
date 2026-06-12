# Research: sources/linux/fs/jffs2/ioctl.c

## Purpose
Provides the JFFS2 ioctl entry point, currently as a stub that rejects all commands.

## Important APIs/data structures
- `jffs2_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)` is the only function.
- The function currently returns `-ENOTTY` for every ioctl.

## Control flow
There is no command dispatch yet. All calls from file or directory operations enter `jffs2_ioctl()` and immediately fail with `-ENOTTY`, indicating the ioctl is not supported for the object.

## Dependencies
- Includes Linux VFS file definitions and `nodelist.h`.
- The comment mentions future `lsattr.jffs2` and `chattr.jffs2` support, including compression attributes.

## Integration points
- `jffs2_file_operations` and `jffs2_dir_operations` both set `.unlocked_ioctl = jffs2_ioctl`.
- Prototype exposure comes from OS/JFFS2 headers included by the operation table files.

## Risks
- User space expecting filesystem-specific attributes cannot use ioctls yet.
- Adding command support later will need careful validation of copy_to/from_user, permissions, and on-flash metadata compatibility.
- Current behavior is intentionally simple but may surprise generic tools probing common FS_IOC_* ioctls.

## Test/build signals
- Build signal is VFS ioctl signature compatibility.
- Runtime tests should see `ENOTTY` for unsupported ioctls on JFFS2 files and directories.
- No flash state should change from ioctl calls in this implementation.
