# Research: sources/linux/tools/testing/selftests/rdma/rxe_rping_between_netns.sh

## Purpose
This file sets up a host/namespace veth topology with two RXE links and verifies RDMA connectivity using rping.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `cleanup`, `check_port`.

## Control Flow
Runs as a linear shell test: clean old resources on EXIT, load required modules, create namespace or TUN/veth topology, add RXE links, verify UDP port 4791 or rping behavior, remove the tested object, and assert sockets/links are cleaned up.

## Dependencies
- external/helper commands `rdma`, `ip`, `ss`, `modprobe`, `rping`, `ping`.
- root-only networking/RDMA tools: iproute2 `ip`, `rdma`, `ss`, kernel modules, and optional `rping`.

## Integration Points
- kselftest shell TEST_PROGS plus kernel RXE, netns, TUN/veth, UDP port 4791, and rping/iproute2 tooling.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- requires root, module availability, iproute2 RDMA support, clean namespace/interface names, and may disturb host networking if cleanup fails.

## Test/Build Signals
- zero exit means namespace/RXE/socket checks passed; nonzero exits identify setup, port, link, or rping failure.
