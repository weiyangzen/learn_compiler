# Research: sources/libbpf/src/bpf_endian.h

Source group: `group-004753-2c1ff2d7c271`
Grouped report: `Docs/researches/groups/group-004753-2c1ff2d7c271_research.md`

## `sources/libbpf/src/bpf_endian.h`
- Purpose: endian-conversion helpers usable from both BPF programs and user-space code without depending on libc byte-order macros that may not match the BPF target endianness.
- Important symbols/configuration: internal byte-move and swap macros `___bpf_mvb`, `___bpf_swab16/32/64`; target-endianness branches keyed on compiler-provided `__BYTE_ORDER__`; public wrappers `bpf_htons`, `bpf_ntohs`, `bpf_htonl`, `bpf_ntohl`, `bpf_cpu_to_be64`, and `bpf_be64_to_cpu`.
- Design detail: distinguishes constant vs non-constant values using `__builtin_constant_p`, routing constants through macro-only swaps and dynamic values through builtin byte-swap operations or identity mappings depending on target endianness.
- Integration role: this is a small portability header for BPF-side and application-side code that needs stable byte-order conversions aligned with the actual compilation target (`bpfel`/`bpfeb`), not the host libc environment.
- Dependencies: relies on `__u16/__u32/__u64` types being available from surrounding includes; otherwise self-contained.
- Risks: correctness hinges on compiler-defined `__BYTE_ORDER__`. The header explicitly rejects unknown byte order with `#error`. Because it avoids libc `__BYTE_ORDER`, inclusion context matters less, but users must still ensure integer types are defined before inclusion.
- Study notes: the main insight is that BPF target endianness is a compiler target property, so normal userspace endian headers are not authoritative here. This header exists to keep generated BPF bytecode semantically correct under `bpfel` and `bpfeb`.
