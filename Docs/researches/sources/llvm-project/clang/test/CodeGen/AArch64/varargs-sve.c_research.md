# Research: sources/llvm-project/clang/test/CodeGen/AArch64/varargs-sve.c

Source group: `group-005163-910c401a2c09`
Grouped report: `Docs/researches/groups/group-005163-910c401a2c09_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/varargs-sve.c`
- Purpose: negative test asserting that passing SVE types through variadic functions is rejected on AArch64 Linux and Darwin PCS targets.
- Important configuration: both `RUN:` lines use `not %clang_cc1 ... 2>&1 | FileCheck %s`, so success means compilation fails with the expected diagnostic.
- Important symbols: `foo(char *str, ...)` uses `va_arg(ap, svfloat64_t)` and then `svaddv(svptrue_b8(), v)`; the actual test oracle is the diagnostic text `Passing SVE types to variadic functions is currently not supported`.
- Dependencies: `<arm_sve.h>`, `<stdarg.h>`, SVE type `svfloat64_t`, and frontend diagnostic paths for unsupported ABI cases.
- Integration role: guards the frontend against silently accepting unsupported varargs/SVE ABI combinations that would be ill-defined at codegen time.
- Risks: diagnostic-string coupling is brittle if wording changes; coverage is intentionally narrow and does not test future supported behavior.
- Study notes: this is a frontend rejection test, not a CodeGen shape test, so its value is in documenting a deliberate current limitation.
