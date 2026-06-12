# Research: sources/linux/tools/net/ynl/pyynl/lib/ynl.py

## Purpose

`ynl.py` is the Python YNL runtime. It implements netlink and generic-netlink message encoding/decoding, YAML-spec-driven operation execution, dump handling, notification handling, extended ACK annotation, display-hint conversion, and kernel policy introspection.

## Important APIs and Data Structures

- `YnlException`, `NlError`, and `ConfigError` report runtime, kernel, and configuration failures.
- `Netlink` stores protocol constants, message flags, generic-netlink control attributes, extended ACK attributes, policy attributes, and the `AttrType` enum.
- `NlPolicy` wraps kernel policy dumps and exposes nested policy entries through mapping and attribute-style access, with cycle-safe `to_dict()`.
- `NlAttr`, `NlAttrs`, `NlMsg`, and `NlMsgs` parse raw netlink attributes and messages, including scalar formats, strings, binary payloads, arrays, and extended ACK attributes.
- `GenlMsg`, `NetlinkProtocol`, and `GenlProtocol` abstract classic netlink versus generic netlink message headers, family ids, multicast ids, and decoding.
- `SpaceAttrs` tracks nested attribute scopes so sub-message selectors can be resolved from current or outer decoded/encoded attributes.
- `YnlFamily` extends `SpecFamily` with sockets, dynamic operation methods, encode/decode helpers, notification queues, and public methods `do()`, `dump()`, `do_multi()`, `get_policy()`, `ntf_subscribe()`, `check_ntf()`, and `poll_ntf()`.

## Control Flow

Generic-netlink support first discovers families through `_genl_load_families()` by dumping `CTRL_CMD_GETFAMILY`. `YnlFamily.__init__()` parses the spec, chooses `NetlinkProtocol` or `GenlProtocol`, opens a raw netlink socket, enables ACK, EXT_ACK, and strict checking, records async message ids, and binds convenience methods for each operation.

Operation execution uses `_encode_message()` to build netlink headers, fixed headers, and spec-defined attributes. `_ops()` batches one or more encoded requests, sends them, receives replies, matches replies by sequence, annotates extended ACKs, raises `NlError` on kernel failures, decodes expected responses, queues async notifications that arrive during command processing, and returns do/dump-shaped results. `do()`, `dump()`, and `do_multi()` are thin public wrappers.

Decoding walks `NlAttrs` through `_decode()`, maps attribute ids through the active `SpecAttrSet`, and dispatches by spec type for nests, strings, binary structs, flags, auto-scalars, fixed scalars, indexed arrays, bitfield32, sub-messages, and nest-type-value forms. Encoding mirrors this in `_add_attr()` and helper methods.

Notifications are subscribed with `ntf_subscribe()`, drained with `check_ntf()`, decoded by `handle_ntf()`, and yielded by `poll_ntf()`. Kernel policy introspection uses `_genl_policy_dump()` and returns `NlPolicy` for a requested operation mode.

## Dependencies

The runtime depends on Python standard modules `socket`, `struct`, `random`, `queue`, `selectors`, `time`, `os`, `sys`, `ipaddress`, `uuid`, `functools`, `enum`, and `collections`. It depends on `SpecFamily` and the parsed spec classes from `nlspec.py`, plus Linux netlink behavior from the running kernel.

## Integration Points

`cli.py` uses `YnlFamily` for all command execution, notification polling, and policy queries. Installed callers can import `YnlFamily` from `pyynl.lib`. The runtime integrates YAML spec metadata with actual kernel netlink families, including dynamic generic-netlink ids and multicast group ids discovered from the kernel.

## Risks

The runtime is tightly coupled to Linux netlink binary layout, alignment, and kernel support for strict checking and extended ACKs. `NlAttr.type_formats` contains a malformed `s64` little-endian `Struct("<q")` definition, which would fail if that entry is evaluated. `_add_attr()` uses `elif attr['type'] in "bitfield32"`, a substring test rather than equality, which can misclassify short type strings if introduced. `_encode_struct()` mutates the input dict with `pop()`, so callers should avoid reusing nested fixed-header dicts after encoding. Unknown attributes either raise or are decoded generically depending on `process_unknown`, changing compatibility behavior.

## Test and Build Signals

Signals include importing `YnlFamily`, opening a family supported by the running kernel, successful `do()` and `dump()` responses from known specs, `do_multi()` preserving per-sequence responses, notification subscription and polling returning named messages, `get_policy()` returning nested `NlPolicy` dictionaries, display hints round-tripping for IP/MAC/hex/UUID values, and extended ACKs replacing raw offsets with attribute paths where possible.
