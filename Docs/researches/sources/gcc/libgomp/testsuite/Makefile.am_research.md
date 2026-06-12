# Research: sources/gcc/libgomp/testsuite/Makefile.am

## Purpose
Defines how the libgomp testsuite is configured and executed under Automake/DejaGNU. It is the authoring source for the generated `Makefile.in` and contains the real intent behind parallel test sharding, `site.exp` generation, and result merging.

## Important APIs / Data Structures
The important interfaces are make targets and variables rather than C APIs: `site.exp`, `%/site.exp`, `check-DEJAGNU`, `check-DEJAGNUlibgomp*`, `distclean-DEJAGNU`, `RUNTESTDEFAULTFLAGS`, `EXTRA_DEJAGNU_SITE_CONFIG`, and the computed `check_p_subdirs` / `gcc_test_parallel_slots`. It also injects offload variables into `libgomp-test-support.exp`.

## Control Flow
The file first synthesizes `site.exp` and `libgomp-test-support.exp`, then decides whether `make check` should run a single DejaGNU instance or spawn multiple sharded runs under `libgompNN` subdirectories. In parallel mode it later merges the shard `.sum` and `.log` files back into canonical results and caps `OMP_NUM_THREADS` to 8 on very large hosts.

## Dependencies
It depends on Automake, shell utilities, `expect`, `runtest`, the extracted GCC version helper, `dg-extract-results.sh`, and an optional `FLOCK` helper to serialize shared resources. It also assumes the surrounding GCC/DejaGNU tree layout for `../dejagnu` and `../../contrib`.

## Integration Points
Every listed testsuite source in this work item is scheduled through rules defined here or mirrored in `Makefile.in`. The `FLOCK`-gated sharding logic is directly tied to the `testsuite/flock` helper, and DejaGNU directives inside the C/C++ tests are consumed by the `runtest` invocation this file constructs.

## Risks
Parallel test execution is the main complexity: stale shard directories, missing file locking, or mismerged `.sum/.log` files can distort results. Environment rewriting, especially forced `OMP_NUM_THREADS=8`, can also mask scaling bugs or change the behavior of timing-sensitive tests.

## Test / Build Signals
The file itself is a build signal: it sets up the exact harness used for `dg-do run`, `dg-do compile`, dump scans, and environment-variable injection seen across this subset. Its presence also explains why some tests depend on `OMP_CANCELLATION`, `OMP_ALLOCATOR`, or additional compiler options.
