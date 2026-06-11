# Research: sources/llvm-project/clang/test/CodeGen/mips-unsigned-ext-var.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-unsigned-ext-var.c`
Purpose: checks how unsigned varargs arguments are passed into a variadic function on MIPS ABIs. Key symbols/config: `foo(int, ...)`, `va_arg(unsigned)`, caller `foo1`, and call checks showing sign-extended immediate `-32`; integration role is ABI varargs call-lowering coverage; study note is the surprising part is that the source value is unsigned but the call-side register extension still appears as sign extension.
