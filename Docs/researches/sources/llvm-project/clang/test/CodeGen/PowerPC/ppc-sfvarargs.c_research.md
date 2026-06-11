# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-sfvarargs.c

Source group: `group-005174-7b5d3f01ecf3`
Grouped report: `Docs/researches/groups/group-005174-7b5d3f01ecf3_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-sfvarargs.c`
This is a targeted varargs ABI test for `double` under soft-float and e500 hard-float modes, across both endiannesses. The source is tiny (`va_start`, `va_arg(ap, double)`, `va_end`), and the checks focus on register-count adjustment/alignment in emitted IR (`+1`, round to even, multiply by 4). Its integration role is guarding a narrow ABI path that historically breaks under special float ABIs.
