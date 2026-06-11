# Research: sources/libbpf/src/usdt.bpf.h

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/usdt.bpf.h`
Purpose: BPF-side runtime support for libbpf USDT attachments, including map definitions, per-argument decoding metadata, and helper APIs/macros for reading USDT probe arguments inside BPF programs.

- Important symbols: `struct __bpf_usdt_arg_spec`, `struct __bpf_usdt_spec`, maps `__bpf_usdt_specs` and `__bpf_usdt_ip_to_spec_id`, helpers `bpf_usdt_arg_cnt()`, `bpf_usdt_arg_size()`, `bpf_usdt_arg()`, `bpf_usdt_cookie()`, and the `BPF_USDT(...)` wrapper macro.
- Key logic/configuration: default capacities are controlled by `BPF_USDT_MAX_SPEC_CNT` and `BPF_USDT_MAX_IP_CNT`; `LINUX_HAS_BPF_COOKIE` decides whether spec lookup uses attach cookies or IP-to-spec map; bitfield-like packed metadata is explicitly versioned for compatibility, with `ARG_SIB` requiring newer libbpf.
- Dependencies: BPF helper headers, `struct pt_regs` access macros, BPF maps, probe-read helpers, and `__kconfig` support.
- Integration role: pairs with `usdt.c`; user space populates maps/spec IDs, and BPF-side helpers decode arguments at runtime from registers or user memory.
- Risks: comments mark this API as unstable/internal; map sizing must cover total distinct specs/attach points; endian-sensitive bitfield layout and big-endian fixups matter for portability.
- Study notes: `bpf_usdt_arg()` is the main execution path and cleanly shows the four supported argument location modes: constant, register, register dereference, and SIB.
