# Research: sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-varargs.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-varargs.c`
- Purpose/config: Tests WebAssembly varargs lowering with `va_start`, `va_arg`, and `va_end` for `int`, `long long`, a non-empty struct, and an empty struct followed by another aggregate. Includes `<stdarg.h>` and checks exact pointer arithmetic/alignment.
- Integration/risks/study notes: Important symbols are `struct S`, `struct Z`, and the generated `llvm.va_*`, `llvm.ptrmask`, and `llvm.memcpy` calls. Strong study value for wasm vararg layout rules, especially 8-byte alignment and zero-sized aggregate handling; risk is high sensitivity to ABI/layout implementation details.
