# Research: sources/linux/net/unix/Makefile

## Purpose
This Makefile selects the object files that implement the Linux Unix domain socket subsystem and its optional diagnostic module.

## Important APIs/data structures
- `obj-$(CONFIG_UNIX) += unix.o` builds the main AF_UNIX composite object.
- `unix-y := af_unix.o garbage.o` always includes core socket operations and SCM_RIGHTS garbage collection when `CONFIG_UNIX` is enabled.
- `unix-$(CONFIG_SYSCTL) += sysctl_net_unix.o` adds sysctl support.
- `unix-$(CONFIG_BPF_SYSCALL) += unix_bpf.o` adds BPF sockmap support.
- `obj-$(CONFIG_UNIX_DIAG) += unix_diag.o` and `unix_diag-y := diag.o` build the diagnostic module/object.

## Control flow
- There is no runtime control flow; kbuild expands these variables according to active configuration symbols.
- Optional features are linked into either the main `unix.o` object or the separate `unix_diag.o` object.

## Dependencies
- Mirrors Kconfig symbols from `sources/linux/net/unix/Kconfig` plus global `CONFIG_SYSCTL` and `CONFIG_BPF_SYSCALL`.
- Assumes `af_unix.c` and `garbage.c` are always needed together for SCM_RIGHTS lifecycle correctness.

## Integration points
- The main object provides PF_UNIX registration at init time through `af_unix.c`.
- Diagnostic support is isolated so SOCK_DIAG can be modular when `UNIX_DIAG=m`.
- Sysctl and BPF support are compiled into the main socket layer only when globally available.

## Risks
- Omitting `garbage.o` from the main object would break file-descriptor passing cleanup and can leak cyclic SCM_RIGHTS references.
- BPF proto update hooks in `af_unix.c` are stubbed when `CONFIG_BPF_SYSCALL` is off, so object selection must stay consistent with header stubs.
- Sysctl registration in namespace init depends on `sysctl_net_unix.o` being present when `CONFIG_SYSCTL=y`.

## Test/build signals
- Build matrix should cover `CONFIG_UNIX=y`, `CONFIG_UNIX=m`, `CONFIG_SYSCTL` on/off, `CONFIG_BPF_SYSCALL` on/off, and `CONFIG_UNIX_DIAG=y/m`.
- Link errors around `unix_sysctl_register`, `unix_bpf_build_proto`, or diag module init would indicate Makefile/Kconfig mismatch.
