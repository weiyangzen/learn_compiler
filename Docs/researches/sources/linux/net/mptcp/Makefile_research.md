# Research: sources/linux/net/mptcp/Makefile

## Purpose

The MPTCP `Makefile` maps Kconfig symbols to the MPTCP core object, optional syncookie and diagnostic modules, KUnit tests, and BPF integration object.

## Important APIs/Data Structures

- `obj-$(CONFIG_MPTCP) += mptcp.o` builds the linked core MPTCP object.
- `mptcp-y` lists the core compilation units: protocol, subflow, options, token, crypto, control, path manager, diagnostics, MIB, netlink/userspace PM, fastopen, scheduler, generated PM netlink, and kernel PM.
- `obj-$(CONFIG_SYN_COOKIES) += syncookies.o` builds MPTCP syncookie support when TCP syncookies are enabled.
- `obj-$(CONFIG_INET_MPTCP_DIAG) += mptcp_diag.o` builds socket diagnostics.
- KUnit object groups map `mptcp_crypto_test.o` and `mptcp_token_test.o` to their source files.
- `obj-$(CONFIG_BPF_SYSCALL) += bpf.o` builds MPTCP BPF kfunc integration when BPF syscall support exists.

## Control Flow

Kbuild links all `mptcp-y` files into `mptcp.o` when `CONFIG_MPTCP` is enabled. Optional objects are compiled independently according to their own symbols. The KUnit lines define module object composition before adding the test modules to `obj-*`.

## Dependencies

This file depends on Kbuild conventions and the symbols defined by `Kconfig` plus `CONFIG_SYN_COOKIES` and `CONFIG_BPF_SYSCALL`. It assumes the listed core source files provide the internal symbols needed across the MPTCP implementation.

## Integration Points

The file is the build integration point for `options.c`, `pm.c`, `pm_kernel.c`, `ctrl.c`, `diag.c`, `mib.c`, `crypto.c`, `fastopen.c`, and generated `mptcp_pm_gen.c` in this work item. Optional diagnostics and tests are compiled as separate modules or built-ins depending on their config symbols.

## Risks

Adding a core source to the wrong object group can produce missing symbols only in specific configurations. `bpf.o` is gated by BPF syscall support rather than directly by MPTCP in this file, so build context must ensure it is only reached under the MPTCP directory when appropriate. KUnit object grouping must match source filenames exactly.

## Test/Build Signals

Build signals include successful `mptcp.o` linkage with `CONFIG_MPTCP`, optional `mptcp_diag.o`, optional syncookie object, optional BPF object, and KUnit modules when `CONFIG_MPTCP_KUNIT_TEST` is enabled.
