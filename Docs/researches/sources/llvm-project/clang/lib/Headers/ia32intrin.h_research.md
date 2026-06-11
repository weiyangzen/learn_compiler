# Research: sources/llvm-project/clang/lib/Headers/ia32intrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/ia32intrin.h`
Purpose: x86 scalar intrinsic layer that must be reached through `<x86intrin.h>`, exposing bit scans, byte swaps, popcount, flag register access, CRC32C, timestamp/perf-counter reads, bit-casts, cache writeback, and rotate helpers.

- Important symbols/config: `__DEFAULT_FN_ATTRS`, `__DEFAULT_FN_ATTRS_CRC32`, and C++11-dependent `constexpr` macros control inlining, debug elision, and per-function ISA targeting. `__x86_64__`, `__LP64__`, and `_MSC_VER` decide 32/64-bit variants and whether macro aliases are emitted.
- Dependencies: almost every intrinsic is a thin wrapper over Clang builtins such as `__builtin_ctz`, `__builtin_bswap32`, `__builtin_ia32_rdpmc`, `__builtin_rotateleft32`, or `__builtin_ia32_crc32*`.
- Integration role: this is the compatibility surface mapping familiar Intel/MSVC spellings like `_bit_scan_forward`, `_popcnt32`, `_rotl`, `_bswap64`, `_rdpmc` onto compiler builtins with the right target attributes.
- Risks: several operations document undefined behavior on zero or oversized rotate counts (`__bsfd`, `__bsrd`, rotate family). `__writeeflags`, `_wbinvd`, `__rdpmc`, and `__rdtscp` are privileged/special instructions with runtime availability constraints not checked here. Bit-cast helpers rely on `__builtin_bit_cast`.
- Study notes: useful pattern file for how Clang headers separate user-facing macro aliases from builtin-backed static inline implementations and how per-intrinsic ISA enablement (`target("crc32")`) is attached locally.
