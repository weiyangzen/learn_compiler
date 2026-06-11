# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_stnt1.c

Source group: `group-005142-87287cead2ad`
Grouped report: `Docs/researches/groups/group-005142-87287cead2ad_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_stnt1.c`
Purpose: CodeGen regression test for non-temporal single-vector stores `svstnt1` and `svstnt1_vnum`. Unlike `st2/st3/st4`, this file covers single-lane data vectors rather than tuple aggregates.

Important symbols/configuration:
- Same harness macros and `RUN:` coverage model as the tuple-store files.
- Plain forms check direct lowering to `llvm.aarch64.sve.stnt1.*`; `_vnum` forms add a scalable `getelementptr`.
- No `insertvalue`/`extractvalue` tuple marshalling is needed because arguments are scalar SVE vector types like `svint32_t`.
- Predicate conversion is present for 16/32/64-bit, FP, and `bf16` element sizes; 8-bit and `mfloat8` use the original predicate width.
- Includes integer, unsigned, FP, `mfloat8`, and `bfloat16` coverage, mirroring the type families used in the tuple-store tests.

Dependencies/integration role:
- Depends on `<arm_sve.h>` scalar vector ACLE types such as `svuint8_t`, `svfloat16_t`, `svbfloat16_t`, `svmfloat8_t`.
- Validates Clang’s mapping from ACLE non-temporal store builtins to LLVM non-temporal SVE intrinsics, including overloaded builtin spelling and C++ mangled entry points.
- Complements the tuple-store tests by covering the simpler single-vector store path.

Risks/study notes:
- The lack of tuple coercion makes this a cleaner reference for studying predicate conversion and `vnum` addressing in isolation.
- As with the other files, exact IR matching makes the test fragile but precise.
- The notable ABI/tooling detail is that `mfloat8` again lowers via `nxv16i8`, while `bfloat16` uses dedicated `nxv8bf16` intrinsics.
