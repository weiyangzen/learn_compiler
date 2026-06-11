# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-bcd-assist.c

Source group: `group-005170-a01089ad98dd`
Grouped report: `Docs/researches/groups/group-005170-a01089ad98dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-bcd-assist.c`
Purpose: Verifies lowering of PowerPC BCD-assist builtins and ensures they are rejected on 32-bit targets.

Important symbols/configuration: `__cdtbcd`, `__cbcdtd`, and `__addg6s` are exercised with both `long long` and `unsigned int` inputs. The IR is expected to use 64-bit intrinsics like `@llvm.ppc.cdtbcdd`, `@llvm.ppc.cbcdtdd`, and `@llvm.ppc.addg6sd`; 32-bit C inputs are zero-extended to i64 and truncated back. `REQUIRES: powerpc-registered-target` and the `CHECK-32-ERROR` prefix pin the unsupported-target diagnostic.

Dependencies: Depends on builtin macro exposure, PowerPC intrinsic lowering, and frontend target-width gating. Runs on Linux and AIX 64-bit triples plus a negative AIX 32-bit case.

Integration role: This is a frontend/codegen contract test for builtins whose real hardware interface is 64-bit only. It ensures Clang accepts convenient narrower C types while still routing through the canonical 64-bit intrinsic.

Risks: The test does not explore signed 32-bit behavior or constant-folding. It also hardcodes exact diagnostic fragments, so wording changes in builtin declarations or error formatting will break it.

Study notes: The key detail is that “available on 64-bit targets” is enforced before IR generation for 32-bit triples. For the accepted cases, type adaptation is purely IR width conversion around a 64-bit intrinsic call.
