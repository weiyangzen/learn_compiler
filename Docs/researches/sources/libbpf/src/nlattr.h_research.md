# Research: sources/libbpf/src/nlattr.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/nlattr.h`
- Purpose: declarations and inline helpers for constructing and parsing netlink attributes/messages in libbpf.
- Important symbols/configuration: defines libbpf-local attribute policy types (`LIBBPF_NLA_*`), `struct libbpf_nla_policy`, and compact request wrapper `struct libbpf_nla_req` with a fixed 128-byte attribute buffer. Inline helpers provide typed attribute reads, payload length calculation, attribute iteration, message tail calculation, attribute append, and nested-attribute begin/end.
- Dependencies/integration: includes Linux netlink/rtnetlink/genetlink UAPI headers and is used directly by `netlink.c` and `nlattr.c`.
- Risks: `nlattr_add()` is strict about buffer capacity and about `data`/`len` consistency. Because request storage is fixed-size, callers must keep message layouts small or handle `-EMSGSIZE`.
- Study notes: this header explains the message-building style in `netlink.c`; `nlattr_begin_nested()`/`nlattr_end_nested()` are the core primitives for composing nested kernel netlink attributes.
