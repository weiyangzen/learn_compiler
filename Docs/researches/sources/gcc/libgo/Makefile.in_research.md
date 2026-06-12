# Research: sources/gcc/libgo/Makefile.in

## Purpose

This generated Automake makefile is the operational build script for the `libgo` runtime and standard-library subtree. It translates `configure` results into concrete targets for compiling `libgo`, building package archives and `.gox` export files, generating OS- and architecture-specific Go sources, installing artifacts into GCC's `toolexeclib` layout, and orchestrating package-level test runs.

## Important APIs/data structures

- Core substitution variables such as `GOC`, `CC`, `GOOS`, `GOARCH`, `LIBTOOL`, `LIBFFI`, `PTHREAD_CFLAGS`, `glibgo_toolexeclibdir`, and `libtool_VERSION` carry configuration results into every rule.
- The primary build inventories are `PACKAGES`, `GOTOOL_PACKAGES`, `TEST_PACKAGES`, `toolexeclibgo_DATA`, and the many per-subdirectory `*_DATA` install lists that map package names to emitted `.gox` files.
- Library/object aggregates like `libgo_la_OBJECTS`, `libgo_llgo_la_OBJECTS`, `libgobegin_a_OBJECTS`, `am__DEPENDENCIES_3`, and `am__objects_4` define the runtime/C object graph that becomes `libgo`.
- Rule templates `STATIC_template` and `PACKAGE_template` are the main metaprogramming interface. They stamp per-package `*_GOCFLAGS`, `.lo.dep`, `.lo`, `.gox`, and `/check` rules from package name lists instead of hand-writing hundreds of targets.
- Generated intermediates such as `gen-sysinfo.go`, `sysinfo.go`, `runtime.inc`, `libcalls.go`, `runtime_linknames.go`, `os_linknames.go`, `os_user_linknames.go`, `epoll.go`, `zdefaultcc.go`, and `zstdpkglist.go` are central data products used to bridge C/system metadata into Go code.

## Control flow

The file starts by materializing Automake and `configure` state, then selects platform/compiler variants with conditionals such as `LIBGO_IS_AIX`, `LIBGO_IS_LINUX`, `LIBGO_IS_X86`, `LIBGO_IS_SOLARIS`, and `GOC_IS_LLGO`. Those conditionals choose linker flags, extra assembly files, variant libraries, and optional package dependencies.

The main build graph is split into three layers. First, base runtime and support libraries are defined: shared/static `libgo`, startup archives like `libgobegin.a`, and `libgotool.a` for tool-internal packages. Second, package installation inventories enumerate which `.gox` exports should be installed under each Go import-path directory. Third, template expansion turns `PACKAGES` and `GOTOOL_PACKAGES` into concrete compile, dependency, archive-export, and package-test targets.

Before package compilation, a generation phase derives target-specific Go sources and headers. `match.sh` selects source file subsets for `os`, `os/user`, `runtime`, and `syscall`; `mklinknames.awk` emits linkname shims; `sysinfo.c`, `mksysinfo.sh`, `mkrsysinfo.sh`, and the `errno.i` preprocessor dump generate syscall and runtime metadata; `mkruntimeinc.sh` post-processes the runtime C header; and the `epoll.go` rule synthesizes a Go struct using offsets discovered during configuration.

Compilation then proceeds through per-package `.lo` rules plus explicit C companion objects for packages that need C implementations, such as `internal/bytealg`, `reflect`, `runtime/internal/atomic`, `sync/atomic`, `syscall`, `os`, and CPU feature packages. `runtime.inc` is forced as a prerequisite of all runtime/C object sets so the C side sees a synchronized exported runtime header.

Testing is driven by `TEST_PACKAGES = $(addsuffix /check,$(shell cat $(srcdir)/check-packages.txt))`. `check-am` runs package `/check` targets, gathers `*-testsum` and `*-testlog` fragments, and `check-tail` merges multilib results into `libgo.sum`/`libgo.log`, counting `PASS`, `FAIL`, and `UNTESTED` outcomes before returning nonzero on unexpected failures. Separate `all-multi`, `install-multi`, and clean targets delegate multilib fan-out through `MULTIDO`/`MULTICLEAN`.

## Dependencies

- Autotools outputs and helpers: `configure`, `config.status`, `config.h`, `aclocal.m4`, `multilib.am`, `depcomp`, `move-if-change`, and `libtool`.
- Build tools: `make`, `gccgo` via `GOC`, the C compiler via `CC`, assembler via `CCAS`, `awk`, `sed`, shell scripts, `ranlib`, and `ar`.
- Local generator scripts and inputs under `sources/gcc/libgo`, including `match.sh`, `mklinknames.awk`, `mksysinfo.sh`, `mkrsysinfo.sh`, `mkruntimeinc.sh`, `mksigtab.sh`, `goarch.sh`, `sysinfo.c`, `VERSION`, and `check-packages.txt`.
- External sibling library `../libbacktrace/libbacktrace.la` and optionally `libffi`/pthread flags from configuration.
- Platform facts discovered by `configure`, including split-stack support, epoll layout, Solaris stat tagging, AIX archive behavior, BSD/Solaris package enablement, and llgo vs gccgo mode.

## Integration points

- Consumes `aclocal.m4`/`configure` substitutions and conditionals, so changes in macro logic directly rewire targets, compiler flags, and generated sources here.
- Reads `check-packages.txt` to decide the package subset that participates in `make check` and `make bench`.
- Installs built `.gox` files and libraries into GCC's versioned `toolexeclib` tree so the wider GCC/gccgo toolchain can import them.
- Bridges C-runtime metadata into Go packages through generated files like `sysinfo.go`, `runtime_sysinfo.go`, and `runtime.inc`.
- Participates in top-level multilib orchestration through `MULTIDO`, `MULTICLEAN`, `MULTIDIRS`, and the imported `multilib.am` behavior.

## Risks

- This file is generated from `Makefile.am`; direct edits are brittle and will be overwritten by Automake regeneration.
- The build graph mixes generated Go, generated headers, handwritten Go, handwritten C, and platform conditionals, so dependency mistakes can surface as stale generated files or target-specific breakage.
- `TEST_PACKAGES` is shell-expanded from a text file at make time; malformed package names or a stale list can silently skip intended test coverage or fail with missing targets.
- The `epoll.go` rule hard-codes accepted struct layouts. Unsupported kernel/libc layouts fail the build explicitly.
- Multilib aggregation moves and concatenates result files across sibling build directories; partial or interrupted runs can leave confusing summary artifacts.

## Test/build signals

- Positive build signals include successful generation of `config.h`, `runtime.inc`, `gen-sysinfo.go`, `sysinfo.go`, package `.lo` files, `.gox` exports, and the selected `libgo`/`libgobegin` libraries.
- `make check` success is summarized in `libgo.sum` and `libgo.log`, with `check-tail` returning failure when any `FAIL` lines are counted.
- `check-packages.txt` directly controls which package `/check` targets must exist; missing generated test targets are a concrete build-graph regression signal.
- Repeated use of `mvifdiff.sh` and stamp files indicates the build expects stable generated output; unexpected rebuild churn is a sign of nondeterministic generators or mismatched configuration inputs.
