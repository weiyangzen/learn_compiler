# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2-error.c

Source group: `group-005718-20aab3b53257`
Grouped report: `Docs/researches/groups/group-005718-20aab3b53257_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2-error.c`

- Purpose: negative `-verify` test for z14-era zvector overloads, confirming that invalid immediate arguments are rejected at semantic checking time with the expected diagnostics.
- Important symbols/configuration: built with `-fsyntax-only -verify` under `-target-cpu z14 -fzvector -flax-vector-conversions=none`; uses representative vector/scalar globals and three functions, `test_core`, `test_integer`, and `test_float`, each containing deliberately invalid calls annotated with `expected-error` and `expected-note`.
- Dependencies and diagnostic surface: relies on `<vecintrin.h>` overload resolution and builtin argument validation; checks failures for non-constant or out-of-range immediates in `vec_gather_element`, `vec_scatter_element`, `vec_splat`, `vec_sld`, `vec_msum`, `vec_msum_u128`, and `vec_fp_test_data_class`, with notes pointing back into `vecintrin.h`.
- Integration role: this guards the frontend contract of the header, ensuring compile-time range enforcement for builtin immediates before IR generation; it complements the positive codegen tests by locking down misuse diagnostics.
- Risks and study notes: these tests are sensitive to wording/count of diagnostics and to header overload reshaping; the key study pattern is the immediate domain each API requires, notably lane indices (`0..3`, `0..1`), byte shift counts (`0..15`), and FP class masks (`0..4095`).
