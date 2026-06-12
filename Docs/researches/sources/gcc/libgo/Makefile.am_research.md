# Research: sources/gcc/libgo/Makefile.am

## Purpose
This automake source file defines how the GCC Go runtime and standard-library artifacts are generated, linked, installed, tested, and cleaned. It is the central build description for `libgo`, associated startup archives, and the installed `.gox` package metadata tree.

## Important APIs/Data Structures
The main build variables are `SUFFIXES`, `SUBDIRS`, `gcc_version`, `toolexecdir`, `toolexeclibdir`, and `toolexeclibgodir`, which establish the build and install layout. Library selection pivots on `toolexeclib_LTLIBRARIES`, which chooses `libgo.la` or `libgo-llgo.la`, while `toolexeclib_LIBRARIES` adds startup archives such as `libgobegin.a` and `libgolibbegin.a`. `runtime_files` is the core source inventory for the runtime C/asm objects. `libgo_ldflags`, `libgo_libadd`, `GOTOOL_PACKAGES`, and `TEST_PACKAGES` define the main link composition and the package/test sets. The file also declares large installation lists such as `toolexeclibgo_DATA` and its many subdirectory variants for `.gox` artifacts.

## Control Flow
Autoreconf processes this file into `Makefile.in`, then the normal build selects library variants based on configuration such as `GOC_IS_LLGO`, `LIBGO_IS_DARWIN`, `LIBGO_IS_AIX`, and `USING_SPLIT_STACK`. Generated source steps create files like `version.go`, `zgoarch.go`, and `zgoos.go` from shell scripts and make variables. `runtime_files` compile into `libgo.la`/`libgo-llgo.la`, while `runtime/go-main.c` and `runtime/go-libmain.c` form startup archives with `-fPIC`. The check flow is custom: `check-head` writes a header, `check-am` runs per-package checks, `check-multi` fans out multilib testing, and `check-tail` merges logs and produces final `libgo.sum`/`libgo.log` summaries. Cleanup is likewise layered through `mostlyclean-local`, `clean-local`, and `distclean-local` using `find`/`xargs`.

## Dependencies
The file depends on the configured Go compiler driver `GOC`, libtool, automake, `../multilib.am`, helper scripts such as `goarch.sh` and `mvifdiff.sh`, package lists like `gotool-packages.txt` and `check-packages.txt`, and external libraries including `../libbacktrace/libbacktrace.la`, `LIBATOMIC`, `LIBFFI`, pthreads, math, and networking libs. Platform conditionals also pull in Darwin section naming, AIX import handling, RTEMS subdirs, and split-stack flags.

## Integration Points
This file integrates the Go runtime sources, startup shims, installed package descriptors, and tests into the larger GCC build. It is also the handoff point between generated Go metadata (`version.go`, `zgoarch.go`, `zgoos.go`), runtime C support, and downstream installed package trees under `$(toolexeclibgodir)`. The custom `check-tail` logic aggregates multilib test outputs into the standard GCC summary format, tying libgo into the broader testsuite/reporting conventions.

## Risks
The file is large and configuration-dense, so small changes can have target-specific consequences that only appear on uncommon hosts. Generated file steps and huge `.gox` install lists are easy to desynchronize from the actual package set. The custom test aggregation logic shells out heavily and depends on directory naming and intermediate files being present; failures there can corrupt summaries even if individual tests ran. Cleanup rules using `find ... | xargs` are also sensitive to path contents and assume conventional build-tree shapes.

## Test/Build Signals
This file provides stronger built-in validation than the libm2pim makefile. Successful generation of `version.go` and architecture/OS descriptor files, successful linking of `libgo.la` plus startup archives, and installation of the `.gox` tree are primary build signals. For testing, `check-head`, `check-am`, `check-multi`, and `check-tail` generate and merge `libgo.sum` and `libgo.log`, explicitly counting `PASS`, `FAIL`, and `UNTESTED` markers across multilib variants; those summaries are the key correctness signal encoded in the file.
