# Research: sources/linux/tools/testing/selftests/net/netfilter/Makefile

## Purpose
The Makefile defines the netfilter kselftest build and installation set. It lists shell tests, generated helper binaries, extended tests, support files, and per-target libmnl linkage.

## Important APIs/Data Structures
`TEST_PROGS` enumerates runnable shell tests, including bridge, conntrack, IPVS, nfqueue, nftables, NAT, tproxy, routing, and VXLAN tests. `TEST_GEN_FILES` names compiled helpers such as `audit_logread`, `connect_close`, `conntrack_dump_flush`, `conntrack_reverse_clash`, `nf_queue`, `sctp_collision`, and `udpclash`. `TEST_FILES` and `TEST_INCLUDES` preserve helper scripts and packetdrill assets.

## Control Flow
The file computes libmnl flags through `pkg-config`, includes the common `../../lib.mk`, and then appends libmnl CFLAGS/LDLIBS to `nf_queue` and `conntrack_dump_flush`. It also adds `-lpthread` for `udpclash`.

## Dependencies
Build dependencies include the kselftest make infrastructure, a C compiler, libmnl headers/library for selected helpers, pthreads for `udpclash`, and shell/runtime tools for the listed scripts.

## Integration Points
The Makefile is the bridge between source files and kselftest execution. Scripts in this directory assume generated binaries are available in the run directory and helper files such as `lib.sh` and `packetdrill` are installed with them.

## Risks
Missing libmnl can break helper builds even when unrelated shell tests would run. The `TEST_PROGS` list includes files outside this research subset, so changes here affect broader netfilter selftest selection.

## Test/Build Signals
Successful build produces all `TEST_GEN_FILES`. Runtime harnesses use `TEST_PROGS` and `TEST_PROGS_EXTENDED`; `nft_concat_range_perf.sh` is extended and skipped from normal fast runs.
