# Research: sources/libbpf/src/nlattr.c

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/nlattr.c`
- Purpose: parser/validator utilities for netlink attribute streams plus extended-ACK error message extraction.
- Important symbols/configuration: `nla_attr_minlen` maps attribute type to minimum payload size; `libbpf_nla_parse()` walks attributes, validates them against optional `libbpf_nla_policy`, and builds a type-indexed table; `libbpf_nla_parse_nested()` parses nested attrs; `libbpf_nla_dump_errormsg()` extracts `NLMSGERR_ATTR_MSG` from `NLM_F_ACK_TLVS`.
- Dependencies/integration: tightly coupled with `nlattr.h` iteration/data access helpers and with `netlink.c`, which uses these functions for route/genetlink parsing and kernel error reporting.
- Risks: duplicate attribute types are allowed but older ones are silently overwritten after a warning. Validation is intentionally minimal and policy-driven; callers must supply correct `maxtype` and policies.
- Study notes: this is a thin userspace netlink parsing layer, not a full generic framework. The extended ACK dump path is important for actionable kernel-side diagnostics.
