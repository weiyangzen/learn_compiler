# Research: sources/linux/net/unix/Kconfig

## Purpose
This Kconfig file defines build-time options for Unix domain sockets, optional out-of-band message support, and the UNIX socket diagnostic netlink interface.

## Important APIs/data structures
- `config UNIX` is the core boolean option enabling AF_UNIX sockets.
- `config AF_UNIX_OOB` depends on `UNIX`, defaults to enabled, and gates `MSG_OOB` support in `af_unix.c`.
- `config UNIX_DIAG` is a tristate option depending on `UNIX`; it builds the SOCK_DIAG monitoring interface used by tools such as `ss`.

## Control flow
- The file has no runtime control flow; it influences conditional compilation and object selection through Kconfig symbols.
- Help text recommends `UNIX=y` for almost all systems and `AF_UNIX_OOB=y` if unsure.

## Dependencies
- `AF_UNIX_OOB` and `UNIX_DIAG` both depend on the base `UNIX` feature.
- The Makefile consumes these symbols to include `af_unix.o`, `garbage.o`, `sysctl_net_unix.o`, `unix_bpf.o`, and `diag.o` as appropriate.

## Integration points
- `CONFIG_UNIX` registers the PF_UNIX protocol family used by local sockets.
- `CONFIG_AF_UNIX_OOB` controls OOB-specific code paths in stream send, receive, poll, and ioctl handling.
- `CONFIG_UNIX_DIAG` builds the netlink diagnostic module described in `diag.c`.

## Risks
- Disabling `UNIX` removes a widely assumed local IPC mechanism and can break user space unexpectedly.
- `AF_UNIX_OOB` changes behavior for `MSG_OOB`, `SIOCATMARK`, `EPOLLPRI`, and SIGURG handling, so toggling it affects ABI-visible behavior.
- `UNIX_DIAG` default is `n` even though its help says tools may rely on it, so minimal configs may lack socket introspection.

## Test/build signals
- Kconfig builds should verify `UNIX=y/m/n` as supported by surrounding kernel configuration.
- OOB-specific tests require `CONFIG_AF_UNIX_OOB=y`.
- `ss -x`/SOCK_DIAG tests require `CONFIG_UNIX_DIAG` built-in or loaded as a module.
