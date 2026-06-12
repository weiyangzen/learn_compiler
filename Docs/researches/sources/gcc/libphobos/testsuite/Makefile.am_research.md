# Research: sources/gcc/libphobos/testsuite/Makefile.am

## Purpose
This Automake source defines how the libphobos testsuite is executed under DejaGNU. Its main job is to generate `site.exp`, fan tests out into per-slot subdirectories for parallel execution, and merge the resulting `.sum` and `.log` files back into consolidated reports.

## Important APIs/data structures
- `EXPECT` and `_RUNTEST` resolve either in-tree builds of `expect`/`runtest` or fallback tools from `PATH`.
- `RUNTESTDEFAULTFLAGS = --tool $$tool --srcdir $$srcdir` establishes the baseline DejaGNU invocation.
- `check_p_numbers*` and `check_p_subdirs` build a deterministic pool of numeric suffixes used for parallel worker directories such as `libphobos1`, `libphobos2`, and so on.
- `check_DEJAGNU_libphobos_targets` materializes one synthetic make target per parallel slot.
- `CLEANFILES = *.exe *.log *.o *.sum site.exp` captures generated local test artifacts.

## Control flow
- `site.exp` is generated from the current build variables and optional `EXTRA_DEJAGNU_SITE_CONFIG` fragments.
- `%/site.exp` clones that root config into a slot-specific directory with a rewritten `objdir`.
- `check-DEJAGNU` runs in two modes:
  - Serial mode exports `AR`, `RANLIB`, `EXPECT`, `srcdir`, and invokes `runtest`.
  - Parallel mode detects `make -j`, creates `libphobos-parallel`, recursively launches per-slot `check-DEJAGNUlibphobos%` targets, then merges each slot's `.sum` and `.log` files with `dg-extract-results.sh`.
- `check-am` delegates to `check-DEJAGNU`.
- `clean-local` removes `libphobos*` directories, including the parallel slot trees.

## Dependencies
- Automake/Make infrastructure.
- DejaGNU's `runtest`, Expect, and the GCC helper script `../../contrib/dg-extract-results.sh`.
- Shell tools such as `pwd`, `sed`, `cat`, `mkdir`, `mv`, and `rm`.
- Configure-provided triplets and aliases that are embedded into `site.exp`.

## Integration points
- Serves as the source for the generated `testsuite/Makefile.in`.
- Integrates with DejaGNU via `site.exp` and the `libphobos` tool name.
- Uses top-level GCC test conventions, including `GCC_TEST_PARALLEL_SLOTS` and result extraction scripts shared across runtimes.

## Risks
- Parallel mode depends on directory naming conventions and the sentinel file `libphobos-parallel/finished`; races or stale directories can cause skipped or merged results to be misleading.
- `site.exp` generation concatenates external config fragments verbatim, so malformed `EXTRA_DEJAGNU_SITE_CONFIG` content can poison every test invocation.
- The logic assumes `runtest --version` is a sufficient availability probe; partial installations could still fail deeper in execution.
- Result merging happens after parallel runs complete, so interrupted jobs may leave partial `.sum.sep` and `.log.sep` files that look structurally valid.

## Test/build signals
- Main success artifacts are `libphobos.sum` and `libphobos.log`.
- Parallel runs additionally generate per-slot `libphobos*/site.exp`, `.sum.sep`, and `.log.sep` files before merging.
- The warning `could not find \`runtest'` is the explicit failure signal for missing DejaGNU tooling.
- Cleanup behavior is strong: `clean-local` removes the slot directories, while `CLEANFILES` removes local executable/object/log leftovers.
