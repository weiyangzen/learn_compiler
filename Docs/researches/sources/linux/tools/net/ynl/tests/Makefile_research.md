# Research: sources/linux/tools/net/ynl/tests/Makefile

## Purpose

This Makefile builds and installs the YNL selftests. It compiles C tests, lists shell wrappers for kselftest, and copies helper files into the install tree.

## Important APIs and Data Structures

Key variables are `TEST_PROGS`, `TEST_GEN_PROGS`, `TEST_GEN_FILES`, and `TEST_FILES`. `CFLAGS` include GNU11 warnings, generated headers, libynl headers, kselftest headers, and UAPI paths. `LDLIBS` links `../lib/ynl.a` and `../generated/protos.a`.

## Control Flow

The default `all` target builds generated programs and files. Static libraries are built by descending into `../lib` and `../generated`. Pattern rules compile `%.c` to an object and link the final test binary. `run_tests` executes shell tests. `install` rewrites wrapper paths for installed names, copies binaries and helpers, and writes `kselftest-list.txt`.

## Dependencies

The Makefile depends on `../Makefile.deps`, GCC, generated YNL protocol sources, libynl, kselftest harness headers, and UAPI headers. Some per-target CFLAGS alias generated family names, such as `CFLAGS_ovs := $(CFLAGS_ovs_datapath)`.

## Integration Points

It bridges generated YNL C bindings to runnable kselftests. The shell tests call binaries built here and use `ynl_nsim_lib.sh` or KTAP helpers.

## Risks

Address/leak sanitizers are enabled unless `NDEBUG=1`, which can affect static linking availability. Install-time path rewriting must stay aligned with wrapper variable names. Missing generated protocol objects break every C test.

## Test and Build Signals

Good signals are `make` producing all listed binaries, `make run_tests` invoking shell wrappers, and installed `ynl:*` entries appearing in `kselftest-list.txt`.
