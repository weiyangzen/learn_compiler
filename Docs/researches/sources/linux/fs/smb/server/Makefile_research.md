# Research: sources/linux/fs/smb/server/Makefile

## Purpose
This Makefile assembles the Linux SMB3 kernel server object. It lists the core ksmbd compilation units, declares ASN.1 generated-header dependencies, and conditionally adds RDMA and procfs support.

## Important APIs/Data Structures
The key build target is `obj-$(CONFIG_SMB_SERVER) += ksmbd.o`. `ksmbd-y` aggregates protocol, VFS, authentication, management, transport, ACL, SMB2, and ASN.1 objects. Dependency rules ensure `asn1.o` waits for generated `ksmbd_spnego_negtokeninit.asn1.h` and `ksmbd_spnego_negtokentarg.asn1.h`. Conditional fragments add `transport_rdma.o` and `proc.o`.

## Control Flow
At build time, Kbuild expands `ksmbd-y` into one linked object. ASN.1 source files generate C/header outputs before dependent objects compile. Optional object inclusion follows config symbols from Kconfig.

## Dependencies
This file depends on Kbuild conventions and on generated ASN.1 artifacts for SPNEGO token parsing. It is tied to the configuration symbols `CONFIG_SMB_SERVER`, `CONFIG_SMB_SERVER_SMBDIRECT`, and `CONFIG_PROC_FS`.

## Integration Points
It integrates all listed server subsystems: authentication, connection handling, workqueue management, crypto context pooling, user/share/session/tree management, IPC, TCP/RDMA transports, and SMB2 protocol handlers. Any source file added to these subsystems must be represented here to link into ksmbd.

## Risks
Build order mistakes around ASN.1 generated headers can cause intermittent compile failures. Missing an object from `ksmbd-y` can compile individual files but fail linking. Adding optional code outside the right config guard can create unresolved symbols when RDMA or procfs is disabled.

## Test/Build Signals
Build signals are successful `ksmbd.o` linking for built-in and module configurations, with `CONFIG_PROC_FS` and `CONFIG_SMB_SERVER_SMBDIRECT` toggled. ASN.1 dependency correctness is signaled by clean parallel builds.
