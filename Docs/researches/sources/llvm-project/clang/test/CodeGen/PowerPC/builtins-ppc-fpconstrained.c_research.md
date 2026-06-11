# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fpconstrained.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fpconstrained.c`
Purpose: Tests strict floating-point lowering for VSX builtins, comparing unconstrained IR, constrained IR under `-ffp-exception-behavior=strict`, and emitted assembly.

Important symbols/configuration: Covers vector sqrt, floor, round, rint, ceil, trunc, and FMA-family builtins. `CHECK-UNCONSTRAINED` expects generic LLVM ops like `@llvm.sqrt`, `@llvm.fma`; `CHECK-CONSTRAINED` expects `@llvm.experimental.constrained.*` with explicit rounding and exception metadata. Assembly checks verify mnemonics such as `xvsqrtsp`, `xvrdpip`, `xvmaddadp`; the `FIXME-CHECK` comments document that `xvnmaddasp` is not emitted directly in one strict-FP path.

Dependencies: Requires `+vsx`, PowerPC target registration, and strict-FP frontend mode. Also runs one 32-bit strict-FP emit-LLVM case with `-fexperimental-strict-floating-point`.

Integration role: This file protects Clang’s strict-FP contract for target-specific builtins, ensuring that exception behavior changes not just generic math but also builtin lowering and, indirectly, instruction selection expectations.

Risks: It is intentionally sensitive to backend codegen details in the assembly checks, including a known FIXME. Constrained lowering for negative multiply-add/subtract is implemented compositionally with `fneg`, so canonicalization differences can break textual expectations.

Study notes: The interesting distinction is that not every target builtin stays target-specific in IR; under strict FP many are rewritten into constrained generic operations plus sign transforms. The assembly section shows where backend matching is expected to reconstruct PPC mnemonics.
