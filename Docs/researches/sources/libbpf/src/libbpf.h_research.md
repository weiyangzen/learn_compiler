# Research: sources/libbpf/src/libbpf.h

Source group: `group-004757-c53c2edb904d`
Grouped report: `Docs/researches/groups/group-004757-c53c2edb904d_research.md`

## `sources/libbpf/src/libbpf.h`
- Purpose: primary public libbpf API surface for opening ELF BPF objects, preparing/loading them, attaching programs, manipulating maps/links, probing kernel support, and working with skeletons, ring/perf buffers, and the static linker.
- Important symbols/configuration: `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()` expose library version; `enum libbpf_errno` defines libbpf-private error space starting at 4000; most extensible option structs begin with `size_t sz` and end with a `...__last_field` macro for forward/backward compatibility checks; `bpf_object_open_opts` is especially important because it controls object naming, relaxed map parsing, pin root, custom kconfig/BTF, verifier/BTF log buffers, and BPF token creation.
- API organization: opaque handles are `bpf_object`, `bpf_program`, `bpf_map`, `bpf_link`, `ring_buffer`, `perf_buffer`, and skeleton structs. The header groups lifecycle APIs (`bpf_object__open*`, `prepare`, `load`, `close`), iterators/macros (`bpf_object__for_each_program`, `bpf_object__for_each_map`), attach helpers for many attach types, map metadata and CRUD helpers, XDP/TC helpers, feature probes, and skeleton/linker APIs.
- Dependencies/integration: depends directly on kernel UAPI types from `<linux/bpf.h>` and on local compatibility headers `libbpf_common.h` and `libbpf_legacy.h`. Many prototypes mirror kernel concepts closely, so ABI stability depends on consistent struct layout and option-struct size validation.
- Risks: this file is ABI-critical; renaming/removing exported functions or reordering public struct fields would break consumers. Many APIs are phase-sensitive (`set_*` before load, `attach_*` after load). Some helpers rely on exact buffer sizing, especially per-CPU map values and verifier log buffers. Automatic pinning/token behavior can also be surprising if env vars or default paths are active.
- Study notes: pay attention to the `sz`-based options pattern, the split between generic attach (`bpf_program__attach`) and explicit attach helpers, and the distinction between public stable names here versus compatibility aliases in `libbpf_legacy.h`.
