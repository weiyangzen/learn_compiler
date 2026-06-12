# Research: sources/linux/tools/lib/bpf/libbpf_probes.c

## Purpose
`libbpf_probes.c` implements kernel feature probing helpers for BPF program types, map types, helper availability, raw BTF loading, and kernel version detection. It performs small real kernel operations and interprets success or selected verifier errors as support signals.

## Important APIs/Data Structures
- `get_kernel_version` returns a `KERNEL_VERSION` value, with Ubuntu `/proc/version_signature` and Debian `utsname.version` handling before falling back to `uname().release`.
- `probe_prog_load` tries loading a minimal BPF program of a requested `enum bpf_prog_type`, with attach-type or kernel-version options adjusted per program type.
- `libbpf_probe_bpf_prog_type` exposes program-type probing using a two-instruction return-zero program.
- `libbpf__load_raw_btf_hdr` and `libbpf__load_raw_btf` construct raw BTF blobs and call `bpf_btf_load`.
- `load_local_storage_btf` builds a small BTF type graph with `bpf_spin_lock` for storage-map probes.
- `probe_map_create` creates minimal maps for a requested `enum bpf_map_type`, including special handling for map-in-map, local-storage BTF, ring buffers, struct_ops, bloom filter, arena, and insn arrays.
- `libbpf_probe_bpf_map_type` exposes map-type probing.
- `libbpf_probe_bpf_helper` probes helper support by loading a program that emits one helper call and interpreting verifier log text.

## Control Flow
Program probing selects special load options for program types that require an expected attach type, kernel version, BTF attach ID, sleepable flag, or expected failure. It calls `bpf_prog_load`, closes any returned FD, and returns 1 for supported, 0 for unsupported, or a negative error for invalid probe setup. Map probing selects key/value sizes, flags, max entries, BTF IDs, and inner-map FDs, calls `bpf_map_create`, then closes all temporary FDs. Helper probing rejects program types that cannot be loaded for this method, emits a helper-call program, and treats verifier messages about invalid or unusable helpers as unsupported while otherwise assuming support.

## Dependencies
The file depends on libc file/utsname APIs, Linux BTF/filter/kernel/version headers, public `bpf.h` syscall wrappers, `libbpf.h`, and internal helpers from `libbpf_internal.h`. BTF construction uses encoding macros from the internal header and kernel UAPI layout assumptions.

## Integration Points
Public declarations live in `libbpf.h`, and implementations are used by applications that dynamically detect kernel support. Internal callers can use `get_kernel_version`, `libbpf__load_raw_btf`, and `libbpf__load_raw_btf_hdr`. The map probes integrate with BPF token-aware BTF loading through raw BTF load options.

## Risks
Probing depends on privileges, rlimits, kernel verifier messages, and distribution-specific kernel version strings. Helper support detection is heuristic because verifier errors can indicate argument mismatch rather than lack of helper support, so the function intentionally assumes support for many non-recognized failures. Hard-coded expected verifier strings for tracing, LSM, and extension probes can become stale. Temporary FD cleanup is critical in map-in-map and BTF-backed map probes.

## Test/Build Signals
Build signals include availability of current Linux BPF UAPI constants and `bpf_*` wrapper prototypes. Runtime signals include probe tests on kernels with known support matrices, unprivileged or permission-denied environments, map-in-map cleanup checks, BTF load success/failure checks, and distro kernel version parsing tests for Ubuntu, Debian, and generic `uname` formats.
