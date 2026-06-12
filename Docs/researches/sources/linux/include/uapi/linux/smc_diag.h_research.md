# Research: sources/linux/include/uapi/linux/smc_diag.h

## Purpose
`smc_diag.h` defines the socket diagnostics ABI for SMC sockets. It lets userspace request SMC socket state and receive connection, link, link-group, fallback, and SMC-D buffer details.

## Important APIs/Data Structures
`struct smc_diag_req` embeds an inet diagnostic request plus SMC-specific extension fields. `struct smc_diag_msg` reports family, state, fallback state, shutdown, inode, cookie, and socket IDs. Attribute enums define extension selectors and diagnostic attributes. Structures include `smc_diag_cursor`, `smc_diag_conninfo`, `smc_diag_linkinfo`, `smc_diag_lgrinfo`, `smc_diag_fallback`, and `smcd_diag_dmbinfo`.

## Control Flow
Userspace sends a sock_diag netlink request for SMC sockets, optionally asking for extension data. The kernel walks matching sockets and emits diagnostic messages with requested attributes describing live SMC connection state.

## Dependencies
The header depends on Linux types, `linux/inet_diag.h`, and RDMA user verbs definitions for GID/LID-related link information.

## Integration Points
Integration points include `ss`, SMC diagnostic tools, sock_diag netlink, SMC-R RDMA link state, SMC-D buffer state, and network monitoring systems.

## Risks
Diagnostic dumps race with connection teardown and link changes, so userspace must tolerate partial/stale data. RDMA identifiers and SMC-D buffer fields need correct length handling. Kernel additions must preserve extension numbering and backward-compatible parsing.

## Test/Build Signals
Signals include sock_diag SMC dump tests, extension attribute parsing tests, live connection diagnostics, fallback reporting checks, RDMA link info validation, and userspace tool build compatibility.

