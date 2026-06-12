# Research: sources/linux/tools/testing/selftests/net/tcp_ao/Makefile

## Purpose

`tcp_ao/Makefile` builds the TCP Authentication Option selftest suite. It generates IPv4 and IPv6 variants for each listed test program and builds a shared static helper library used by those binaries.

## Important APIs and Data Structures

The central build variables are `TEST_BOTH_AF`, `TEST_IPV4_PROGS`, `TEST_IPV6_PROGS`, `TEST_GEN_PROGS`, `LIBDIR`, `LIB`, `LIBSRC`, `LIBOBJ`, `LIBDEPS`, `CFLAGS`, `LDLIBS`, and `EXTRA_CLEAN`. `TEST_BOTH_AF` includes `bench-lookups`, `connect`, `connect-deny`, `icmps-accept`, `icmps-discard`, `key-management`, and additional TCP-AO tests outside this work item.

Pattern rules build `$(OUTPUT)/%_ipv4` directly from `%.c` and `$(OUTPUT)/%_ipv6` with `-DIPV6_TEST`. Library objects are compiled from `./lib/*.c`, archived with `$(HOSTAR)`, and linked into every test with `-pthread`.

## Control Flow

Make expands the common test list into IPv4 and IPv6 binaries, includes `../../lib.mk`, builds `$(OUTPUT)/lib/libaotst.a` from the helper sources, then links each generated program against that archive. Per-target flags add `-DTEST_ICMPS_ACCEPT` for the ICMP-accept variant and `-lm` for `bench-lookups`.

## Dependencies

The Makefile depends on the kselftest `lib.mk` infrastructure, kernel headers via `$(KHDR_INCLUDES)`, the TCP-AO library sources under `lib/`, pthreads, libm for the benchmark, and host `ar` through `HOSTAR`.

## Integration Points

It is the build integration point between the top-level kselftest runner and the TCP-AO C tests. The generated binary naming convention lets the same source run against IPv4 and IPv6 by compiling with or without `IPV6_TEST`.

## Risks

Adding a new helper source requires updating `LIBSRC`; adding a new dual-stack test requires updating `TEST_BOTH_AF`. Header or UAPI drift can break all tests through the shared library. Per-target flags are easy to miss because the same source may have behavior selected by compile-time defines.

## Test and Build Signals

Build signals are successful creation of `libaotst.a` and all `*_ipv4`/`*_ipv6` binaries. Runtime signals are produced by each generated kselftest binary when invoked by the selftest framework.
