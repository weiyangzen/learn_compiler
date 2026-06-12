# Research: sources/linux/tools/net/ynl/lib/ynl-priv.h

## Purpose

`ynl-priv.h` defines the private C runtime contract used by generated YNL client code. It supplies policy metadata, parser callback state, dump and notification list layouts, request construction entry points, execution helpers, error helpers, and inline netlink attribute/message accessors.

## Important APIs and Data Structures

- `enum ynl_policy_type` describes supported schema-driven attribute kinds, including scalar, string, binary, nest, bitfield32, sub-message, reject, and ignore policies.
- `struct ynl_policy_attr` and `struct ynl_policy_nest` encode generated validation policy tables, including selector/sub-message metadata.
- `struct ynl_parse_arg`, `struct ynl_req_state`, and `struct ynl_dump_state` carry socket, response policy, callback, expected response command, and allocation state through parser callbacks.
- `struct ynl_dump_list_type` and `YNL_LIST_END` implement intrusive dump result lists whose public object pointer points at the aligned `data[]` member.
- `struct ynl_ntf_base_type` and `struct ynl_ntf_info` define the common notification queue header and generated per-command notification parser metadata.
- Inline helpers cover netlink message headers, payload offsets, attribute iteration, nest start/end, scalar get/put, string get/put, auto-width integer helpers, and buffer overflow tracking.

## Control Flow

Generated code starts requests through `ynl_msg_start_req()`, `ynl_msg_start_dump()`, `ynl_gemsg_start_req()`, or `ynl_gemsg_start_dump()`, then appends attributes with the inline `ynl_attr_put_*()` helpers. The implementation in `ynl.c` later finalizes and sends the message through `ynl_exec()` or `ynl_exec_dump()`. Response parsing walks attributes with the `ynl_attr_for_each*` macros, validates each attribute with `ynl_attr_validate()`, and uses `ynl_parse_arg` to pass decoded objects back to generated callbacks.

Dump results are allocated as `ynl_dump_list_type` nodes but exposed as pointers to each node's `data[]`; `ynl_dump_obj_next()` and `ynl_dump_obj_is_last()` reverse that offset to traverse. Notifications follow the same aligned flexible-array pattern through `ynl_ntf_base_type`.

## Dependencies

The header depends on Linux UAPI netlink structures such as `struct nlmsghdr`, `struct nlattr`, `NLA_*`, `NLMSG_*`, and fixed-width `__u*`/`__s*` types. It includes the public `struct ynl_sock` type through `ynl.h` in normal builds and is paired tightly with the implementation in `ynl.c`.

## Integration Points

Generated C bindings include this file to share the runtime ABI with `ynl.c`. Public users mostly see `ynl.h`, but generated request/reply functions rely on these private structures to allocate dumps, validate response policies, enqueue notifications, and report parser errors.

## Risks

The header encodes low-level pointer arithmetic and alignment assumptions, so changes to `data[]` placement or `YNL_LIST_END` semantics can break every generated dump iterator. Buffer sizing uses `nlmsg_pid` as a temporary internal capacity field until `ynl_msg_end()` clears it, so callers must finalize messages before send. Attribute iteration trusts length checks in `ynl_attr_if_good()`; malformed lengths or incorrect skip offsets would affect parser safety.

## Test and Build Signals

Build coverage comes from compiling generated YNL C clients against this header and `ynl.c`. Runtime signals include successful request encoding without `YNL_ERROR_INPUT_TOO_BIG`, valid dump traversal through `ynl_dump_foreach()`, correct notification dequeue/free behavior, and attribute validation failures producing the expected YNL error codes instead of memory faults.
