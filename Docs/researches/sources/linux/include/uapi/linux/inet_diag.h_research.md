# Research: sources/linux/include/uapi/linux/inet_diag.h

## Purpose
Defines inet_diag netlink request, response, bytecode filter, socket ID, memory, sockopt, and TCP congestion-control info structures.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_INET_DIAG_H_`, 7 object-like macros, 0 function-like macros, 14 named struct/union declarations, 5 enum declarations. Named structures/unions: `inet_diag_sockid`, `inet_diag_req`, `inet_diag_req_v2`, `inet_diag_req_raw`, `inet_diag_bc_op`, `inet_diag_hostcond`, `inet_diag_markcond`, `inet_diag_msg`, `inet_diag_meminfo`, `inet_diag_sockopt`, `tcpvegas_info`, `tcp_dctcp_info`, `tcp_bbr_info`, `tcp_cc_info`. Enum namespaces: `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`, `<anonymous>`. Function-like helper macros: none. Dominant constant families: `INET_DIAG` (4), `TCPDIAG` (1), `DCCPDIAG` (1), `INET_ULP` (1).

Representative constants and aliases:
- `TCPDIAG_GETSOCK` = `18`
- `DCCPDIAG_GETSOCK` = `19`
- `INET_DIAG_GETSOCK_MAX` = `24`
- `INET_DIAG_NOCOOKIE` = `(~0U)`
- `INET_DIAG_REQ_MAX` = `(__INET_DIAG_REQ_MAX - 1)`
- `INET_DIAG_MAX` = `(__INET_DIAG_MAX - 1)`
- `INET_ULP_INFO_MAX` = `(__INET_ULP_INFO_MAX - 1)`

## Control Flow
User space sends INET_DIAG requests with family/protocol/state filters and optional bytecode; the kernel replies with inet_diag_msg plus nested attributes.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
ss/netstat-style tools, TCP/DCCP diagnostics, netlink sock_diag, congestion-control modules, and monitoring agents depend on this ABI.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
Bytecode filter lengths, cookie handling, attribute enum ranges, and congestion-control union interpretation need strict validation.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
sock_diag selftests, ss compatibility, TCP info parsing tests, and netlink policy checks are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
