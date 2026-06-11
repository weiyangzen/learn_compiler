# Research: sources/llvm-project/clang/lib/Headers/larchintrin.h

Source group: `group-004936-0e50148c3614`
Grouped report: `Docs/researches/groups/group-004936-0e50148c3614_research.md`

## `sources/llvm-project/clang/lib/Headers/larchintrin.h`
Purpose: base LoongArch intrinsic header covering timing, CRC, barriers, cache ops, CSR/IOCSR access, syscall/break, and optional floating-point reciprocal-estimate operations.

- Important symbols/config: exports `__rdtime_t` and, on `__loongarch_grlen == 64`, `__drdtime_t`. Many APIs are gated by `__loongarch_grlen`, `__loongarch_hard_float`, and `__loongarch_frecipe`.
- Dependencies: uses both inline asm (`rdtime*`) and many LoongArch builtins like `__builtin_loongarch_crc_w_b_w`, `__builtin_loongarch_csrrd_w`, `__builtin_loongarch_iocsrrd_*`, `__builtin_loongarch_cpucfg`, etc.
- Integration role: primary scalar/system intrinsic surface for LoongArch, spanning privileged control register access, I/O CSR access, and optional FP estimate instructions.
- Risks: many operations are clearly privileged or system-facing (`csr*`, `iocsr*`, cache ops, barriers, syscall/break). Macro-based wrappers enforce immediate-operand conventions only by naming/comments, not by type system. Behavior varies materially between 32-bit and 64-bit LoongArch.
- Study notes: good reference for Clang’s non-x86 intrinsic style, where inline asm is used sparingly and most ISA exposure goes through target-specific builtins.
