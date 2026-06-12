# Research: sources/linux/tools/lib/bpf/nlattr.h

## Purpose
`nlattr.h` declares libbpf's small netlink attribute helper layer. It provides validation policy types, a bounded request structure, iteration/accessor helpers, parser declarations, and inline helpers to append simple and nested attributes.

## Important APIs/Data Structures
- Attribute policy enum values include `LIBBPF_NLA_UNSPEC`, integer types, string, flag, msecs, and nested attributes.
- `struct libbpf_nla_policy` describes expected type, minimum length, and maximum length for an attribute type.
- `struct libbpf_nla_req` combines `struct nlmsghdr`, a union of common route/generic payload headers (`ifinfomsg`, `tcmsg`, `genlmsghdr`), and a 128-byte inline attribute buffer.
- `libbpf_nla_for_each_attr` iterates over an attribute stream.
- Accessors include `libbpf_nla_data`, typed integer getters, `libbpf_nla_getattr_str`, and `libbpf_nla_len`.
- Parser declarations: `libbpf_nla_parse`, `libbpf_nla_parse_nested`, and `libbpf_nla_dump_errormsg`.
- Request builders: `nla_data`, `req_tail`, `nlattr_add`, `nlattr_begin_nested`, and `nlattr_end_nested`.

## Control Flow
Callers initialize `struct libbpf_nla_req` with a netlink header and message body, then call `nlattr_add` for each attribute. `nlattr_add` checks the total aligned request size against `sizeof(*req)`, rejects mismatched data/length pairs, writes the attribute header and payload, and advances `nlmsg_len`. Nested attributes start by reserving an empty nested attribute with `NLA_F_NESTED`, add inner attributes normally, then patch the nested attribute length at the end.

## Dependencies
The header includes standard integer/string/errno headers and Linux netlink, rtnetlink, and genetlink headers. It defines `__LINUX_NETLINK_H` to avoid multiple netlink feature definitions. Implemented parser functions live in `nlattr.c`; request helpers are inline in the header.

## Integration Points
`netlink.c` uses `struct libbpf_nla_req` and inline append helpers for XDP, TC, route, and generic-netlink requests. `nlattr.c` implements the parser and extended ACK dumper declared here. The typed getters are used after parsing to extract kernel response fields.

## Risks
The inline request buffer is intentionally small, so new netlink users can hit `-EMSGSIZE` if they add many or large attributes. The typed getters do not validate payload size themselves; callers should parse with policies or check required attributes before reading. Nested attribute length is patched by pointer arithmetic, so callers must always call `nlattr_end_nested` after a successful begin/add sequence. `libbpf_nla_for_each_attr` relies on non-inline helpers implemented in `nlattr.c`.

## Test/Build Signals
Build signals include compiling against Linux netlink headers without macro conflicts. Tests should cover request length accounting, aligned appends, data/length mismatch rejection, nested begin/end length updates, typed accessors after policy validation, parser linkage with `nlattr.c`, and `-EMSGSIZE` behavior near the fixed request-size boundary.
