# Research: sources/linux/tools/testing/selftests/rseq/Makefile

## Purpose
This Makefile builds the restartable-sequences selftest suite, including the local `librseq.so`, direct test binaries, extended helper binaries, and shell-driven test programs.

## Important APIs/Data Structures
`TEST_GEN_PROGS` declares generated tests such as `basic_test`, `basic_percpu_ops_test`, `basic_percpu_ops_mm_cid_test`, and benchmark variants. `TEST_GEN_PROGS_EXTENDED` declares `librseq.so`, parameterized variants, `legacy_check`, `slice_test`, and `check_optimized`. `TEST_PROGS` lists shell wrappers. `OVERRIDE_TARGETS = 1` lets the file provide custom dependency rules.

## Control Flow
The build selects `-no-integrated-as` for clang, sets include/linker flags including `-I./`, `$(KHDR_INCLUDES)`, `-I$(top_srcdir)/tools/include`, `-L$(OUTPUT)`, and an rpath for the output directory. `librseq.so` is built from `rseq.c`, and most tests are linked against `-lrseq`. Several targets rebuild `param_test.c` with feature macros such as `BENCHMARK`, `RSEQ_COMPARE_TWICE`, and `BUILDOPT_RSEQ_PERCPU_MM_CID`.

## Dependencies
The Makefile depends on `../lib.mk`, `rseq.c`, `rseq.h`, all `rseq-*.h` headers, pthreads, and `dlopen` support through `-lpthread -ldl`. The listed source set includes many of those architecture headers but not every shell wrapper or C file referenced by the Makefile.

## Integration Points
This is the central build integration point for the rseq selftests. It wires the local shared library to test binaries and exposes both CPU-ID and MM-CID variants.

## Risks
The clang assembler workaround is toolchain-sensitive. The custom pattern rule depends on `TEST_GEN_PROGS_EXTENDED`, which includes shared objects and helper binaries; dependency cycles or missing unlisted files can affect partial builds. Runtime library lookup relies on `-Wl,-rpath=./` plus the output directory layout.

## Test/Build Signals
Successful build signals include `librseq.so` and generated binaries in `$(OUTPUT)`. The build matrix should include normal, benchmark, compare-twice, and MM-CID variants where supported.
