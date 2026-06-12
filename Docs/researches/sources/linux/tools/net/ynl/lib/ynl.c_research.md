# Research: sources/linux/tools/net/ynl/lib/ynl.c

## Purpose

`ynl.c` implements the C YNL runtime: netlink socket creation, generic-netlink family discovery, request execution, dump collection, notification parsing, attribute validation, and rich error reporting for generated C clients.

## Important APIs and Data Structures

- Public runtime functions include `ynl_sock_create()`, `ynl_sock_destroy()`, `ynl_subscribe()`, `ynl_socket_get_fd()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, `ynl_ntf_free()`, `ynl_exec()`, and `ynl_exec_dump()`.
- Message builders include `ynl_msg_start()`, `ynl_msg_start_req()`, `ynl_msg_start_dump()`, `ynl_gemsg_start()`, `ynl_gemsg_start_req()`, and `ynl_gemsg_start_dump()`.
- Error helpers populate `struct ynl_error` with errno-style codes or YNL-specific codes and optional bad-attribute offsets.
- `__ynl_attr_validate()` enforces generated response policy constraints for scalar widths, strings, nests, binary lengths, flags, and bitfield32 attributes.
- `YNL_LIST_END` and dump list helpers provide the sentinel used by public dump iteration.

## Control Flow

Socket setup in `ynl_sock_create()` allocates one object plus transmit and receive buffers, opens either classic netlink or generic netlink, enables CAP_ACK and EXT_ACK, binds the socket, seeds the sequence number, and resolves the generic family id plus multicast groups when needed. Family resolution sends `CTRL_CMD_GETFAMILY`, parses `CTRL_ATTR_FAMILY_ID` and multicast group attributes, then waits for ACK.

Request execution starts with a generated message builder, then `ynl_exec()` finalizes the internal length marker, sends the request, and reads messages until callbacks stop. `ynl_req_trampoline()` filters "alien" messages by expected command and routes unexpected messages into notification parsing when possible. `ynl_exec_dump()` follows the same send/read loop, but `ynl_dump_trampoline()` allocates one list node per response object and closes the list with `YNL_LIST_END`.

Receive handling is centralized in `__ynl_sock_read_msgs()`. It loops over all netlink messages in a recv buffer, rejects invalid/truncated responses, detects interrupted dumps, handles `NLMSG_ERROR` and `NLMSG_DONE`, and dispatches normal messages to the supplied parser callback. Extended ACK parsing walks kernel error attributes and attempts to turn bad or missing attribute offsets into schema-style paths.

Notifications are parsed by `ynl_ntf_parse()` using the generated `ntf_info` table. Parsed notifications are appended to the socket queue and later consumed through `ynl_ntf_dequeue()`.

## Dependencies

The file depends on Linux netlink UAPI headers, libc socket APIs, `poll.h`, `errno`, allocation/string routines, and the private/public YNL declarations from `ynl.h` and `ynl-priv.h`. It assumes generated families provide `struct ynl_family` metadata, policies, callbacks, allocation sizes, and free functions.

## Integration Points

Generated C code calls the message start helpers, attribute put helpers from the private header, and `ynl_exec()`/`ynl_exec_dump()` to implement family-specific operations. Applications create and destroy `ynl_sock`, inspect `ys->err` on failure, subscribe to multicast groups by name, poll with `ynl_socket_get_fd()`, and dequeue parsed notifications.

## Risks

Extended ACK path reconstruction depends on request policy metadata and offsets matching the exact encoded request. The code uses fixed-size internal buffers, so large generated messages fail through the overflow marker. `ynl_get_family_info_cb()` initializes `found_id` to true, which weakens the missing-family-id check. Notification parsing assumes allocation succeeds before assigning `rsp->free`; a failed `calloc()` would need care. Dump interruption currently returns a retry-oriented error rather than recovery.

## Test and Build Signals

Build signals are successful compilation of `ynl.c` with generated C bindings and Linux UAPI headers. Runtime signals include successful generic-family discovery, ACK and EXT_ACK handling, request/dump execution against real netlink families, correct empty dump sentinel behavior, invalid response detection, policy validation errors with useful messages, multicast subscription by group name, and parsed notifications appearing in the queue after `ynl_ntf_check()`.
