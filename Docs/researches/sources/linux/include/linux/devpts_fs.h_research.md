# Research: sources/linux/include/linux/devpts_fs.h

## Purpose
This header declares the internal devpts filesystem interface used by tty and pty code to allocate, expose, and remove pseudo-terminal slave nodes.

## Important APIs/Data Structures
`struct pts_fs_info` is opaque and represents a devpts instance. APIs include `devpts_acquire()`, `devpts_release()`, `devpts_mntget()`, index allocation via `devpts_new_index()` and `devpts_kill_index()`, node lifecycle via `devpts_pty_new()` and `devpts_pty_kill()`, private data access with `devpts_get_priv()`, and peer opening through `ptm_open_peer()`.

## Control Flow
PTY master open paths acquire the devpts instance, allocate an index, create the slave dentry, and associate private tty data. Teardown kills the dentry, releases the index, and drops the filesystem reference.

## Dependencies
The declarations depend on VFS objects such as `struct file`, `struct dentry`, and `struct vfsmount`, plus `struct tty_struct` from tty internals.

## Integration Points
This is the boundary between tty/pty allocation logic and devpts namespace-aware filesystem state. The fallback inline `ptm_open_peer()` returns `-EIO` when Unix98 PTY support is disabled.

## Risks
Index allocation and dentry lifetime must stay paired. Namespace and mount references are sensitive: leaking `pts_fs_info` or using a killed dentry can corrupt PTY visibility across containers.

## Test/Build Signals
Relevant signals are successful builds with and without `CONFIG_UNIX98_PTYS`, PTY open/close tests, container devpts mount tests, and failure-injection paths around index allocation and dentry creation.
