# Research: sources/linux/tools/hv/Makefile

## Purpose

`Makefile` builds and installs the Hyper-V guest userspace tools and helper scripts.

## Important APIs and Data Structures

- `ALL_TARGETS` always includes `hv_kvp_daemon` and `hv_vss_daemon`; `hv_fcopy_uio_daemon` is added for x86/x86_64.
- `ALL_SCRIPTS` contains DHCP, DNS, and interface-configuration helper scripts for KVP.
- Install directories are `sbindir`, `libexecdir/hypervkvpd`, and `sharedstatedir`.
- `CFLAGS` adds `_GNU_SOURCE`, tools include path, and suppresses packed-member address warnings.

## Control Flow

The build resolves `srctree`, imports the tools build framework, builds each daemon through `$(MAKE) $(build)=...`, links final executables, and installs daemons, `lsvmbus`, and helper scripts. Script install names drop the `.sh` suffix.

## Dependencies

The file depends on the tools build infrastructure, Linux Hyper-V UAPI headers consumed by the sources, a C compiler, and architecture detection through `uname -m` unless `ARCH` is supplied.

## Integration Points

It packages the userspace side of Hyper-V KVP, VSS, and file-copy services. Installed helper scripts are called by `hv_kvp_daemon` from the `hypervkvpd` libexec directory.

## Risks

`hv_fcopy_uio_daemon` is architecture-gated, so non-x86 builds intentionally omit it. Install paths must match daemon constants for helper scripts and state files. Suppressing packed-member warnings can hide real alignment-sensitive changes.

## Test and Build Signals

Successful builds produce the expected daemons for the current architecture. Install checks should verify executable daemons in `sbin`, `lsvmbus` in `sbin`, and helper scripts installed without `.sh` under `libexecdir/hypervkvpd`.
