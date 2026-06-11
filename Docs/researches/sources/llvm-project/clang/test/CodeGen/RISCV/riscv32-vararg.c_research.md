# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-vararg.c

Source group: `group-005180-d7906b6160d0`
Grouped report: `Docs/researches/groups/group-005180-d7906b6160d0_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv32-vararg.c`
- Purpose: ABI/codegen regression test for RV32 variadic calls and `va_arg` lowering across `ilp32`, `ilp32f`, `ilp32d`, and `ilp32e`.
- Important symbols: `f_va_caller` checks call-site lowering for scalars plus `struct tiny/small/small_aligned/large`; `f_va_1` through `f_va_4` exercise `__builtin_va_start`, `__builtin_va_arg`, and `__builtin_va_end` for plain ints, aligned `double`, mixed aligned pairs, `long double`, and small/large aggregates.
- Dependencies/config: `clang_cc1 -emit-llvm` plus `FileCheck`; ABI-sensitive prefixes (`CHECK-ILP32F`, `CHECK-ILP32D`, `CHECK-ILP32E`) assert exact IR details such as `llvm.ptrmask`, `llvm.memcpy`, alignment, and byval/sret-style lowering.
- Integration role: Locks Clang’s RISC-V ABI lowering against regressions in `CGCall`/target ABI rules, especially even-register alignment for 2xXLEN varargs and how aggregates are coerced or copied.
- Risks/study notes: This test is intentionally brittle because it matches exact IR. The key thing to study is the divergence between normal RV32 ABIs, which realign 64-bit varargs with `ptrmask`, and `ilp32e`, which advances linearly without the same aligned-pair behavior shown here.
