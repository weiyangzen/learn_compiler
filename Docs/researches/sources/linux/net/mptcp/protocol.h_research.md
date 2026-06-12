# Research: sources/linux/net/mptcp/protocol.h

## Purpose

`protocol.h` is the internal MPTCP protocol contract. It defines option constants, wire-format lengths, socket/subflow/path-manager data structures, inline helpers, state bits, and cross-file function declarations used by the MPTCP implementation.

## Important APIs and Data Structures

- Option constants cover MP_CAPABLE, MP_JOIN, DSS, ADD_ADDR, RM_ADDR, MP_PRIO, MP_FAIL, FASTCLOSE, and RST suboptions, lengths, and flags.
- `struct mptcp_options_received` is the parsed incoming MPTCP option bundle.
- `struct mptcp_pm_data`, `struct mptcp_pm_local`, and `struct mptcp_pm_addr_entry` define per-connection PM state and endpoint entries.
- `struct mptcp_sock` is the central MPTCP connection object embedding `struct inet_connection_sock` first, with MPTCP sequence counters, queues, PM data, scheduler pointer, timers, flags, and subflow list heads.
- `struct mptcp_subflow_context` stores per-TCP-subflow MPTCP mapping, token/key, join, priority, reset, stale, delegated-work, sockopt-sync, and backpointer fields.
- Inline helpers provide sequence comparison, send/receive queue access, RTT estimate, MPTCP/TCP socket casts, subflow access, PM signal tests, ADD_ADDR/RM_ADDR length calculation, fallback checks, and writeability tests.
- Prototypes connect protocol, subflow, PM, token, crypto, scheduler, sockopt, diagnostic, and event modules.

## Control Flow

The header does not implement long control flows, but it establishes the shared state machine surface. Core protocol code sets socket flags such as `MPTCP_WORK_RTX` and callback flags such as `MPTCP_PUSH_PENDING`; PM code uses `enum mptcp_pm_status` and `enum mptcp_addr_signal_status`; subflow code sets mapping and option state in `struct mptcp_subflow_context`; scheduler code inspects scheduled and active flags.

Inline helpers encode important branch decisions. `mptcp_pm_is_userspace()` and `mptcp_pm_is_kernel()` decide PM backend behavior. `__mptcp_check_fallback()` and `mptcp_try_fallback()` gate fallback behavior and may trigger TCP shutdown for pending DATA_FIN. `__mptcp_subflow_active()` blocks send selection until MP_JOIN subflows are fully established. `mptcp_stream_memory_free()` and `__mptcp_stream_is_writeable()` drive send wakeups and poll behavior.

## Dependencies

This header includes TCP, inet connection socket, generic netlink, reset reason, randomness, and UAPI MPTCP definitions. It exposes many functions implemented outside the listed subset, including subflow, PM kernel, options, token, crypto, fastopen, and diagnostic helpers.

Within this subset, it directly ties together `protocol.c`, `pm_netlink.c`, `pm_userspace.c`, `sched.c`, and `sockopt.c` through shared structs and prototypes.

## Integration Points

- Core MPTCP modules include this header as their shared ABI.
- Generic netlink code uses `extern struct genl_family mptcp_genl_family` and PM/event declarations.
- Scheduler registration and per-socket scheduler hooks are declared here.
- Sockopt synchronization and fallback helpers expose cross-module behavior to `sockopt.c`.
- PM userspace/kernel helpers share address-entry, PM data, and event prototypes from this file.

## Risks

- `struct mptcp_sock` and `struct mptcp_subflow_context` layout changes have broad impact because many fields are accessed locklessly with `READ_ONCE()`/`WRITE_ONCE()` assumptions.
- Several struct groups named `reset` are used for bulk state clearing. Adding fields to the wrong side of a group can break reset semantics.
- Inline helpers encode protocol invariants. Small changes to fallback, active-subflow checks, or PM signal tests can alter behavior across all modules.
- The header is a dense dependency hub. New declarations can mask layering problems if modules begin calling across ownership boundaries too freely.

## Test and Build Signals

- Compile-time signals include `BUILD_BUG_ON()` checks in implementation files that rely on structures defined here, plus successful builds with and without `CONFIG_MPTCP_IPV6` and `CONFIG_SYN_COOKIES`.
- Runtime signals are indirect: successful MPTCP selftests for option parsing, subflow joins, PM signaling, scheduler selection, fallback, DATA_FIN, sockopts, and diagnostics validate the contracts declared here.
- Static analysis should watch for missing `READ_ONCE()`/`WRITE_ONCE()` on fields documented or used locklessly.
