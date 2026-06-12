# Research: sources/linux/tools/testing/selftests/net/Makefile

## Purpose
This Makefile is the top-level build and run manifest for the networking selftests directory. Within this work item, it declares shell/Python test programs such as `altnames.sh`, `amt.sh`, `bareudp.sh`, `big_tcp.sh`, `bpf_offload.py`, bridge tests, broadcast tests, and `busy_poll_test.sh`, plus generated C binaries including `bind_bhash`, `bind_timewait`, and `bind_wildcard`.

## Important APIs/Data Structures
Important variables are `TEST_PROGS`, `TEST_PROGS_EXTENDED`, `TEST_GEN_FILES`, `TEST_GEN_PROGS`, `TEST_FILES`, `YNL_GEN_FILES`, `YNL_GEN_PROGS`, `TEST_INCLUDES`, and per-target `LDLIBS`/`CFLAGS`. It includes `../lib.mk`, `ynl.mk`, and `bpf.mk`.

## Control Flow
Make control flow is declarative. It aggregates executable scripts, compiled helper binaries, generated YNL tools, BPF objects, and per-target link requirements, then delegates build and install mechanics to included make fragments.

## Dependencies
It depends on kselftest infrastructure, kernel UAPI headers, optional libraries such as `libcap`, `libnuma`, `pthread`, and `crypto`, plus clang/libbpf for BPF object generation through `bpf.mk`.

## Integration Points
This is the integration point that makes the listed net tests visible to kselftest. The `$(OUTPUT)/bind_bhash: LDLIBS += -lpthread` rule is directly relevant to the `bind_bhash.c` benchmark.

## Risks
The file covers many tests outside this subset; changing shared variables can affect unrelated network selftests. BPF and YNL includes add build-time toolchain assumptions.

## Test/Build Signals
Successful `make -C tools/testing/selftests/net` should build declared generated programs and stage listed scripts. Failures usually identify missing headers, optional libraries, clang/libbpf tooling, or generated YNL prerequisites.
