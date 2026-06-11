# Research: sources/libbpf/src/usdt.c

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/usdt.c`
Purpose: user-space half of libbpf USDT support, covering ELF note discovery, USDT argument-spec parsing, target address resolution, spec-ID allocation/deduplication, and uprobe attachment.

- Important symbols: `struct usdt_manager`, `struct usdt_target`, `struct usdt_spec`, `struct bpf_link_usdt`; `usdt_manager_new/free()`, `usdt_manager_attach_usdt()`, `collect_usdt_targets()`, `parse_usdt_note()`, `parse_usdt_spec()`, and the architecture-specific `parse_usdt_arg()` implementations.
- Key logic/configuration: validates ELF kind/class/type/endianness; scans `.note.stapsdt` and optional `.stapsdt.base`; compensates for prelink base differences; translates virtual probe addresses to file offsets and optionally absolute IPs; supports BPF cookie and non-cookie fallback via IP-to-spec-ID map; deduplicates repeated spec strings within one attach operation.
- Dependencies: libelf/gelf, `/proc/<pid>/maps`, libbpf map/program/link APIs, feature detection (`kernel_supports`), hashmap, and architecture-specific register layout headers.
- Integration role: orchestrates attachment-time preparation so that BPF-side helpers in `usdt.bpf.h` can cheaply fetch arguments at runtime.
- Risks: shared-library attachment without PID is unsupported on kernels lacking BPF cookies; semaphore-backed probes require kernel refcount support; spec-ID reuse/free-list handling is stateful and link-lifetime dependent; architecture parsing support is selective and any unsupported spec form fails hard.
- Study notes: the file has two main halves: generic ELF/note/attach orchestration and per-architecture USDT argument parsers. The comments up front are unusually complete and worth reading before the code.
