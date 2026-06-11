# Research: sources/llvm-project/clang/test/CodeGen/mandel.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mandel.c`
Purpose: real-code CodeGen smoke test using C99 complex arithmetic, nested loops, macros, and libcalls. `mandel()` computes an ASCII Mandelbrot image using `double __complex__`, `hypot`, `putchar`, and constants like `IMAGE_WIDTH`, `MAX_ITER`, and `I`; the whole body is excluded on SPARC because of noted C99 non-compliance. Integration role: unlike micro-tests, this stresses multiple frontend features together. Study note: there are no FileCheck assertions, so success means “IR generation completes for a moderately rich C program.”
