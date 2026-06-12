# Research: sources/linux/tools/lib/bpf/libbpf.h

## Purpose
`libbpf.h` is the primary public C API surface for libbpf. It declares version, error, object, program, map, link, attach, buffer, probing, skeleton, generated-loader, linker, and custom program-handler APIs used by applications that load and manage BPF objects.

## Important APIs/Data Structures
- Version and diagnostics: `libbpf_major_version`, `libbpf_minor_version`, `libbpf_version_string`, `libbpf_strerror`, enum `libbpf_errno`, enum `libbpf_print_level`, and `libbpf_set_print`.
- Object lifecycle: opaque `struct bpf_object`, `struct bpf_object_open_opts`, `bpf_object__open*`, `bpf_object__prepare`, `bpf_object__load`, `bpf_object__close`, pin/unpin helpers, BTF accessors, and BPF token access through `bpf_object__token_fd`.
- Program lifecycle and attach API: opaque `struct bpf_program`, instruction accessors and mutators, log buffer accessors, program type/attach target setters, and many `bpf_program__attach_*` entry points for perf events, kprobes, uprobes, USDT, tracepoints, raw tracepoints, tracing, LSM, cgroup, netns, sockmap, XDP, freplace, netfilter, TCX, netkit, and iterators.
- Link API: opaque `struct bpf_link`, FD/pin path accessors, `bpf_link__pin`, `bpf_link__unpin`, `bpf_link__update_program`, `bpf_link__disconnect`, `bpf_link__detach`, and `bpf_link__destroy`.
- Map API: opaque `struct bpf_map`, iteration macros, FD/name/type/size/flag accessors and setters, pinning helpers, initial-value helpers, map element wrappers, inner-map and exclusive-program helpers, and struct_ops attach/update.
- Network APIs: XDP option structs and `bpf_xdp_attach`, `bpf_xdp_detach`, `bpf_xdp_query`, `bpf_xdp_query_id`; TC hook/option structs and `bpf_tc_hook_create`, `bpf_tc_hook_destroy`, `bpf_tc_attach`, `bpf_tc_detach`, `bpf_tc_query`.
- Event-buffer APIs: `ring_buffer`, `ring`, `user_ring_buffer`, `perf_buffer`, callback typedefs, options structs, poll/consume/accessor functions, and user-ring reserve/submit/discard operations.
- Higher-level loading helpers: skeleton and subskeleton structs, `bpf_object__open_skeleton`, load/attach/detach/destroy skeleton helpers, `gen_loader_opts`, and `bpf_object__gen_loader`.
- Linker and extension hooks: `bpf_linker` public lifecycle, `libbpf_register_prog_handler`, `libbpf_unregister_prog_handler`, handler callback typedefs, and `bpf_program__clone`.

## Control Flow
This header expresses the user-facing lifecycle as: open a BPF object from file or memory, optionally configure object/program/map options, prepare or load it, attach programs or maps to kernel hooks, consume emitted data through ring/perf buffers, and close/destroy resources. Option structs use a common `sz` field and `__last_field` macros to support forward/backward compatible ABI validation in implementation files. Iterator macros expose program and map traversal through `bpf_object__next_program` and `bpf_object__next_map`.

## Dependencies
The file depends on standard C headers, `<linux/bpf.h>`, `libbpf_common.h`, and `libbpf_legacy.h`. Many declared types are opaque and implemented in other libbpf compilation units. It also references UAPI types such as `enum bpf_prog_type`, `enum bpf_attach_type`, `union bpf_iter_link_info`, `struct bpf_func_info`, `struct bpf_line_info`, `struct perf_event_attr`, and `struct bpf_prog_info`.

## Integration Points
`libbpf.h` is consumed by libbpf users and by internal files that need public type declarations. `netlink.c` implements the XDP and TC declarations. `libbpf_probes.c` implements probing declarations. `linker.c` implements `bpf_linker__*`. Internal option validation uses the `__last_field` markers declared here through `OPTS_VALID`, `OPTS_GET`, and `OPTS_SET` in `libbpf_internal.h`.

## Risks
The surface is ABI-sensitive: adding fields requires preserving `sz`-based compatibility and updating the matching `__last_field` macro. Misdocumented attach semantics or option defaults can cause applications to load programs with the wrong attach type. Many functions return either negative error codes or NULL with `errno`; callers must follow the documented convention for each API. Network and attach APIs depend on kernel capability, privilege, and version-specific behavior.

## Test/Build Signals
Build signals include C compilation of every public declaration against Linux UAPI headers and implementation symbol coverage for each `LIBBPF_API` declaration. Runtime signals include object open/load tests, map and program accessor tests, XDP/TC netlink tests, ring/perf buffer tests, skeleton open/load/attach tests, probe tests, and ABI compatibility tests that verify old and new option struct sizes are accepted only when trailing bytes are zero.
