# Research: sources/gcc/libgo/testsuite/gotest

## Purpose
This shell script is libgo’s custom Go test driver. It assembles test source files, filters them by build tags and naming conventions, compiles package and external test objects with `gccgo`, generates `_testmain.go`, links the resulting binary, and either runs it directly or hands control to DejaGnu.

## Important APIs/data structures
- Command-line options: `--srcdir`, `--basedir`, `--goarch`, `--goos`, `--pkgpath`, `--prefix`, `--pkgfiles`, `--dejagnu`, `--timeout`, `--testname`, `--bench`, `--trace`, `--keep`.
- Environment variables: `GC`, `GL`, `GOLIBS`, `NM`, `SRCDIR`, optional `GOTESTNAME`.
- Helper functions: `gobuild`, `testname`, `localname`, `symtogo`, `findfuncs`, `exampleoutput`.
- Generated artifacts: temporary directory `gotest$$`, `_gotest_.o`, optional `_xtest_.o`, `_testmain.go`, `a.out`.

## Control flow
The script parses options, creates an isolated temp tree, symlinks/copies source and test files, and determines which `_test.go` files match the requested `goos/goarch` and build tags. It separates internal tests from external `package xxx_test` tests, compiles package objects with `gccgo`, optionally builds an external test archive, then uses `nm` symbol inspection plus filename/source checks to discover tests, benchmarks, fuzz targets, and examples.

It generates `_testmain.go` containing `testing.InternalTest`, `InternalBenchmark`, `InternalFuzzTarget`, and `InternalExample` tables plus a `main` function that calls `testing.MainStart`. In non-DejaGnu mode it compiles `_testmain.go`, links all objects, and runs `./a.out` with timeout enforcement. In DejaGNu mode it copies/symlinks artifacts back into the testsuite directory and invokes `make check` with `RUNTESTFLAGS`.

## Dependencies
- POSIX shell utilities: `sed`, `grep`, `fgrep`, `egrep`, `expr`, `cp`, `ln`, `ps`, `kill`, `tr`, `basename`, `dirname`.
- `gccgo`/linker via `GC` and `GL`.
- `nm` symbol output conventions, including special handling for AIX and PPC64 descriptors.
- Go `testing` package and `testing/internal/testdeps`.

## Integration points
- Central execution driver for libgo package tests.
- Consumed by the testsuite makefiles/DejaGnu harness.
- Encodes gccgo-specific package path handling and object layout assumptions.

## Risks
- Symbol parsing via `nm` and shell text processing is inherently brittle across platforms and tool variants.
- Build-tag parsing is only a shell approximation of Go’s selection logic and may lag language changes.
- Timeout cleanup logic relies on `ps` output shape and background process management.
- Because it copies and symlinks many artifacts, path assumptions can fail in unusual build environments.

## Test/build signals
- The script itself is a major test harness signal: it knows about `goexperiment.fieldtrack`, fuzz targets, benchmarks, examples, and `TestMain`.
- `--trace` support indicates intended debugging of compile/link/run steps.
- Successful operation is validated by broader `make check` behavior rather than unit tests for the script itself.
