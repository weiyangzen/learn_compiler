# Research: sources/linux/tools/bpf/bpftool/link.c

## Purpose
`link.c` implements `bpftool link`: listing/showing BPF links, pinning links, and detaching links. It formats many kernel link subtypes in plain text or JSON, including tracing, cgroup, iterator, netfilter, TCX/netkit, sockmap, XDP, struct_ops, kprobe/uprobe multi, and perf-event links.

## Important APIs/Data Structures
- `link_parse_fd()` resolves `id LINK_ID` or `pinned FILE`.
- `show_link_close_json()` and `show_link_close_plain()` format subtype-specific fields.
- `do_show_link()` owns the repeated `bpf_link_get_info_by_fd()` flow for variable-length fields.
- Subtype helpers include `show_iter_*()`, `netfilter_dump_*()`, `show_kprobe_multi_*()`, `show_uprobe_multi_*()`, and `show_perf_event_*()`.
- Perf-event name tables map hardware/software/cache event constants to strings.
- `struct addr_cookie` pairs kprobe addresses with cookies and supports sorting before symbol lookup.

## Control Flow
`do_link()` dispatches to `show/list`, `pin`, `detach`, or `help`. `do_show()` optionally builds a pinned-path table and object reference table, then either shows a requested link or iterates all link ids with `bpf_link_get_next_id()`. `do_show_link()` first fetches basic link info, then repeats the syscall with caller-provided buffers when the kernel reports pointer-sized fields for names, addresses, offsets, cookies, or paths. The final populated `bpf_link_info` is passed to the JSON or plain formatter and the fd is closed.

Pinning reuses `do_pin_any()` with `link_parse_fd()`. Detach parses a single link spec, calls `bpf_link_detach()`, closes the fd, and emits JSON null on success.

## Dependencies
The file depends on libbpf/kernel BPF link APIs, perf-event and netfilter UAPI constants, libbpf hashmap utilities, shared pinning/reference helpers from `common.c`, JSON writer APIs, and symbol loading helpers from `xlated_dumper.h`. It also reads kernel config through `read_kernel_config()` to account for x86 IBT address offsets when matching kprobe symbols.

## Integration Points
`main.c` exposes `link`. `common.c` supplies fd opening, pinned table construction, object reference output, and pointer conversion helpers from `main.h`. Links pinned by `iter.c` can be displayed here. Program metadata is fetched with `bpf_prog_get_fd_by_id()` to enrich tracing link output.

## Risks
Variable-length kernel link info requires careful retry logic and buffer lifetime; missing a field can produce empty or incomplete output. Kprobe symbol matching depends on kernel symbol availability and special x86 IBT handling. Some JSON helper calls use global `json_wtr` even when a writer parameter is present, so alternate-writer reuse would be fragile. `do_show()` returns based on `errno == ENOENT`, so stale errno after showing a single requested link is a subtle behavior to watch.

## Test/Build Signals
Build signals include UAPI support for all referenced `BPF_LINK_TYPE_*` and `BPF_PERF_EVENT_*` values. Runtime validation includes `bpftool link show`, `bpftool -j link show`, `bpftool link show id <id>`, `bpftool link pin id <id> FILE`, and `bpftool link detach id <id>`. Subtype coverage should include iterator, cgroup, tracing, netfilter, XDP, kprobe_multi, uprobe_multi, and perf_event links when kernels support them.
