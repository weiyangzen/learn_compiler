# Research: sources/linux/tools/testing/selftests/filesystems/devpts_pts.c

## Purpose
Tests `TIOCGPTPEER` and `/proc/<pid>/fd` symlink behavior for standard, invalid, and non-standard devpts/ptmx mount arrangements.

## Important APIs/Data Structures
`open(ptmx)`, `unlockpt`, `ioctl(TIOCGPTPEER)`, `setsid`, `ioctl(TIOCSCTTY)`, `dup2`, `readlink('/proc/self/fd/N')`, `unshare(CLONE_NEWNS)`, `mount`/`bind mount`, and `waitpid`.

## Control Flow
The program requires stdin to be a terminal, enters a private mount namespace, makes mounts private, then checks three scenarios: `/dev/ptmx` bound to `/dev/pts/ptmx`, an invalid bind mount of ptmx onto a regular temp file that should not behave as valid, and a new devpts instance mounted at a non-standard temporary path. In each valid case it forks a child that makes the slave its controlling terminal and verifies procfd symlink contents match the expected devpts mount path.

## Dependencies
Requires a terminal stdin, mount namespace privileges, devpts support, `/dev/pts/ptmx`, procfs, and `TIOCGPTPEER` support or skip for that ioctl.

## Integration Points
Filesystem/tty regression test for devpts path resolution and peer lookup.

## Risks
It unmounts `/dev/pts` inside its private namespace and manipulates `/dev/ptmx`; failure before namespace setup would be dangerous, but it unshares first. Some environments lack a controlling TTY and skip.

## Test/Build Signals
Exit success after all scenarios; `KSFT_SKIP` when no tty or unsupported ioctl path is encountered.
