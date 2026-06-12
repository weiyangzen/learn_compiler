# Research: sources/linux/tools/sched_ext/include/scx/bpf_arena_common.bpf.h

## Purpose
This BPF-side header abstracts BPF arena address-space support, arena page kfuncs, and portable breakable-loop helpers. It lets sched_ext BPF code compile across LLVM and kernel feature combinations.

## Important APIs/Data Structures
It defines `__arena`, `__arena_global`, `cast_kern()`, `cast_user()`, `bpf_addr_space_cast()`, `bpf_arena_alloc_pages()`, `bpf_arena_free_pages()`, `bpf_arena_reserve_pages()`, `can_loop`, `cond_break`, and `cond_break_label`. It also declares preemption and arena mapping kfuncs.

## Control Flow
At compile time, the header chooses native address-space casts when `__BPF_FEATURE_ADDR_SPACE_CAST` is available and otherwise emits raw BPF instruction bytes through inline assembly. For loop breaking, it selects `may_goto` support when available or emits architecture-endian-specific bytecode fallback sequences.

## Dependencies
It depends on BPF helper/kfunc infrastructure, LLVM feature macros, endian macros, `BPF_ADDR_SPACE_CAST`, and kernel arena kfunc availability. `PAGE_SIZE` falls back to `__PAGE_SIZE`.

## Integration Points
This header is included by BPF programs through the sched_ext common BPF layer when arena-backed data structures or portable verifier-friendly loops are needed.

## Risks
The inline bytecode sequences are low-level and sensitive to BPF ISA details and endianness. Weak kfunc declarations allow compile/load portability but require callers to handle missing features where applicable.

## Test/Build Signals
Build success across old and new LLVM versions is the primary signal. Runtime behavior depends on verifier acceptance of address-space casts and loop constructs, plus kernel support for the declared arena kfuncs.
