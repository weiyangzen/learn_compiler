# Research: sources/linux/tools/testing/selftests/rdma/Makefile

## Purpose
This file registers RXE RDMA namespace and socket shell tests with the kselftest build/run framework.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `TEST_PROGS := rxe_rping_between_netns.sh \`, `include ../lib.mk`.

## Control Flow
Defines kselftest targets and compiler/linker flags, then delegates common build/run/install behavior to the nearest kselftest lib.mk.

## Dependencies
- kselftest `../lib.mk`/`../../lib.mk` include flow when present.
- root-only networking/RDMA tools: iproute2 `ip`, `rdma`, `ss`, kernel modules, and optional `rping`.

## Integration Points
- kselftest shell TEST_PROGS plus kernel RXE, netns, TUN/veth, UDP port 4791, and rping/iproute2 tooling.
- included by `make -C tools/testing/selftests` or subdirectory selftest builds through lib.mk.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- requires root, module availability, iproute2 RDMA support, clean namespace/interface names, and may disturb host networking if cleanup fails.

## Test/Build Signals
- TEST_PROGS := rxe_rping_between_netns.sh \.
- include ../lib.mk.
- zero exit means namespace/RXE/socket checks passed; nonzero exits identify setup, port, link, or rping failure.
