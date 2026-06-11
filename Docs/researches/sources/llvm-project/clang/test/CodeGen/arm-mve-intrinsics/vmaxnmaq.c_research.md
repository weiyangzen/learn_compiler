# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmaxnmaq.c

Source group: `group-005744-68c1c0dc6f6c`
Grouped report: `Docs/researches/groups/group-005744-68c1c0dc6f6c_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vmaxnmaq.c`
Purpose: tests floating-point “max number of absolute values” intrinsics, including strict vs non-strict FP modes and masked forms. Important configuration is the four `RUN` lines: normal and `POLYMORPHIC`, plus strict FP builds using `-frounding-math -fexperimental-strict-floating-point`; checks split between `CHECK-NOSTRICT` and `CHECK-STRICT`. Dependencies are `arm_mve.h`, `llvm.fabs.*`, `llvm.maxnum.*` in non-strict mode, and `llvm.arm.mve.vmaxnm*` / `vmaxnma.predicated.*` in strict mode, with attribute placeholders guarding constrained behavior. Integration role: this file documents that frontend lowering changes materially under strict FP, preferring target intrinsics over generic `maxnum` composition. Risks: strict-FP behavior is configuration-sensitive and easy to regress because both opcode choice and function attributes matter. Study note: this is one of the clearest files for understanding how Clang’s floating-point mode affects MVE intrinsic lowering.
