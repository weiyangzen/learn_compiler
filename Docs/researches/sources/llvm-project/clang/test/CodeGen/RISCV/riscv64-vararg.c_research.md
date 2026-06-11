# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv64-vararg.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv64-vararg.c`
- Purpose: RV64 variadic ABI regression test, focusing on sign extension and aligned-register-pair handling for varargs.
- Important symbols: `f_va_caller` is the main call-site stress case, checking signext on register-passed varargs and transitions when `long double`, `struct small_aligned`, and `struct small` occupy aligned slots; `f_va_1`..`f_va_4` validate `va_arg` stepping for `int`, `long double`, repeated aligned pairs, and aggregate fetches.
- Dependencies/config: Single `CHECK` prefix is reused across `lp64`, `lp64f`, `lp64d`, and `lp64e`; the IR assertions depend on `llvm.ptrmask`, `llvm.memcpy`, precise stack increments, and explicit `signext` in call signatures.
- Integration role: Complements `riscv32-vararg.c` by pinning 64-bit behavior where stack slot size, natural alignment, and `fp128` handling differ materially.
- Risks/study notes: The subtle failure mode is not just wrong data layout but wrong cursor advancement inside the `va_list`. Study the examples where a 16-byte aligned vararg causes later scalar arguments to shift, because that is where ABI bugs usually surface.
