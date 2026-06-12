# Research: sources/linux/tools/lib/bpf/nlattr.c

## Purpose
`nlattr.c` implements netlink attribute parsing, validation, nested parsing, and extended ACK error-message dumping for libbpf's netlink users.

## Important APIs/Data Structures
- `nla_attr_minlen` maps libbpf attribute policy types to minimum payload lengths.
- `nla_next`, `nla_ok`, and `nla_type` implement iteration and basic structural checks.
- `validate_nla` applies a `struct libbpf_nla_policy` to one attribute, including min/max length and NUL-terminated string validation.
- `libbpf_nla_parse` builds a type-indexed attribute table from a linear stream.
- `libbpf_nla_parse_nested` parses attributes contained inside a nested attribute.
- `libbpf_nla_dump_errormsg` extracts and logs `NLMSGERR_ATTR_MSG` from netlink extended ACK data.

## Control Flow
`libbpf_nla_parse` clears the output table, iterates over each structurally valid attribute using `libbpf_nla_for_each_attr`, ignores attributes above `maxtype`, optionally validates the attribute against the policy, warns on duplicate types, and stores the latest pointer by type. Nested parsing forwards the inner payload pointer and length into the same parser. Extended ACK dumping first checks `NLM_F_ACK_TLVS`, computes where ACK TLVs begin depending on `NLM_F_CAPPED`, parses those attributes with a local policy, and logs the kernel error message when present.

## Dependencies
The file includes standard errno/string/stdio headers, Linux rtnetlink definitions, `nlattr.h`, and `libbpf_internal.h` for logging. It depends on netlink macros such as `NLA_ALIGN`, `NLA_HDRLEN`, `NLA_TYPE_MASK`, `NLMSG_DATA`, and `NLMSGERR_ATTR_*`.

## Integration Points
`netlink.c` uses this parser for link, XDP, generic-netlink, and TC attributes. `nlattr.h` declares the functions and supplies inline request-building/accessor helpers. Extended ACK dumping is called from netlink error handling to surface kernel diagnostics through libbpf logging.

## Risks
The parser intentionally ignores unknown attributes above `maxtype` for compatibility, so callers must ensure required attributes are checked after parsing. Duplicate attributes only warn and the later attribute wins. String validation assumes non-empty string payload due to min length. Extended ACK parsing is best-effort and returns 0 even if parsing fails, so it should not be used as the primary error source. Incorrect length arithmetic could point into malformed netlink messages, making the structural checks important.

## Test/Build Signals
Test signals include valid and malformed attribute streams, too-short and too-long attributes, non-NUL strings, duplicate attributes, unknown high-numbered attributes, nested attributes, and extended ACK messages with capped and uncapped inner errors. Build signals include availability of netlink/rtnetlink macros and consistency with declarations in `nlattr.h`.
