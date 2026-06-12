# Research: sources/linux/tools/bpf/bpftool/main.h

## Purpose
`main.h` is the central shared header for bpftool command implementations. It declares global process state, command dispatch structures, argument macros, common helpers, object reference structures, command entry points, parser APIs, disassembly APIs, and small pointer conversion utilities.

## Important APIs/Data Structures
- Argument macros: `NEXT_ARG()`, `NEXT_ARGP()`, `BAD_ARG()`, `GET_ARG()`, and `REQ_ARGS()`.
- Global flags and objects: `json_wtr`, `json_output`, `show_pinned`, `show_pids`, `block_mount`, `verifier_logs`, `relaxed_maps`, `use_loader`, `base_btf`, `refs_table`, `sign_progs`, and signing paths.
- `enum bpf_obj_type` defines bpftool's object categories for unknown, program, map, link, and BTF.
- `struct obj_ref` and `struct obj_refs` model process references and optional BPF cookies.
- `struct cmd` is the dispatch table entry used by `cmd_select()`.
- Helper declarations cover pinning, fd parsing, BTF/disassembly output, device formatting, kernel config reading, and path construction.

## Control Flow
The header itself has no runtime flow, but it shapes every command parser. Commands use the macros to consume argc/argv in place, use `cmd_select()` with local `struct cmd` arrays, and call shared parse helpers to convert user object specs into fds. Feature-conditional inline stubs for disassembly provide compile-time fallback when neither LLVM nor BFD support is enabled.

## Dependencies
The header depends on libbpf, Linux BPF/compiler/kernel headers, `bpf/skel_internal.h`, hashmap APIs, and `json_writer.h`. It deliberately poisons kernel-only integer typedef names such as `u32` and `s64`, forcing user-space code to use `__u32`-style UAPI types.

## Integration Points
All listed `.c` files include or rely on this header. `main.c` defines most globals and command dispatch; `common.c` implements many declared helpers; `map.c`, `link.c`, `feature.c`, `gen.c`, `iter.c`, and `map_perf_ring.c` expose command functions declared here. The header is also the contract between optional build modes and command availability through weak declarations and inline disassembly stubs.

## Risks
The argument macros mutate local variables and call `usage()` on underflow, so they require consistent parser conventions. Globals make command behavior implicit and can complicate tests or nested command execution. Weak command declarations enable bootstrap builds but make missing commands a runtime dispatch concern. Header changes can have wide rebuild impact because it is included broadly.

## Test/Build Signals
Build signals include all command files compiling with poisoned typedefs, optional bootstrap builds resolving weak command symbols, and disassembly fallback compiling without LLVM/BFD. Runtime signals are broad: every bpftool command uses this header's parser and output contract. Focused checks include invalid argument count handling, JSON error behavior, and fd parser integration for prog/map/link specs.
