# Research: sources/linux/tools/testing/selftests/bpf/progs/dmabuf_iter.c

## Purpose
Kernel-object and iterator selftest that reads file, VMA, IMA, or DMA-BUF state through tracing/iterator helpers. The source is part of `tools/testing/selftests/bpf/progs`, so its primary role is to be compiled into an eBPF object used by the kernel selftest suite rather than production kernel code.

## Important APIs/Data Structures
- `map testbuf_hash (BPF_MAP_TYPE_HASH)`
- `program sanitize_string (license)`
- `program sanitize_string (.maps)`
- `program dmabuf_collector (iter/dmabuf)`
- `program iter_dmabuf_for_each (syscall)`
- `helper bpf_core_read`
- `helper bpf_for`
- `helper bpf_for_each`
- `helper bpf_map_lookup_elem`
- `helper bpf_map_update_elem`
- `helper bpf_probe_read_kernel_str`

## Control Flow
- `sanitize_string` attaches at `license` and implements the section-specific assertion with direct C logic.
- `sanitize_string` attaches at `.maps` and implements the section-specific assertion with direct C logic.
- `dmabuf_collector` attaches at `iter/dmabuf` and reads or mutates context fields; calls `bpf_core_read`, `bpf_probe_read_kernel_str`; has zero-return paths used for filtering, denial, or success depending on attach type.
- `iter_dmabuf_for_each` attaches at `syscall` and calls `bpf_core_read`, `bpf_for`, `bpf_for_each`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, and 1 more; has zero-return paths used for filtering, denial, or success depending on attach type.

## Dependencies
- Source-level dependencies are `<vmlinux.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_helpers.h>`.
- BPF helper/kfunc calls used in the source include `bpf_core_read`, `bpf_for`, `bpf_for_each`, `bpf_map_lookup_elem`, `bpf_map_update_elem`, `bpf_probe_read_kernel_str`.
- Local preprocessor symbols shape test cases: `DMA_BUF_NAME_LEN`.

## Integration Points
- Loaded by the BPF selftest harness as one or more libbpf programs identified by their `SEC(...)` names.
- Section set: `license`, `.maps`, `iter/dmabuf`, `syscall`.
- Maps provide the user-space synchronization surface: `testbuf_hash (BPF_MAP_TYPE_HASH)`.

## Risks
- The main risk is semantic drift in verifier/helper contracts, because these programs encode precise accepted and rejected behavior.

## Test/Build Signals
- Expected to be compiled by the kernel BPF selftests build with Clang targeting eBPF and libbpf CO-RE support where `vmlinux.h`/BTF types are used.
- Direct includes: `<vmlinux.h>`, `<bpf/bpf_core_read.h>`, `<bpf/bpf_helpers.h>`.
- Important local macros/constants: `DMA_BUF_NAME_LEN`.
- Declares GPL license data, enabling GPL-only helpers or kfuncs used by the program.
- A useful validation signal is that the generated BPF object loads or fails exactly as the paired selftest expects, with any global result variables matching the user-space assertions.
