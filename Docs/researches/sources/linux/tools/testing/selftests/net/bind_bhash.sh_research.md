# Research: sources/linux/tools/testing/selftests/net/bind_bhash.sh

## Purpose
This shell wrapper runs the bind hash benchmark in an isolated network namespace with a high file descriptor limit. It selects IPv4 or IPv6 and passes the port/address options to `bind_bhash`.

## Important APIs/Data Structures
Key variables are `NR_FILES=32768`, `NETNS`, default port `443`, default IPv6 address `2001:0db8:0:f101::1`, default IPv4 address `10.8.8.8`, `use_v6`, and optional `addr`.

## Control Flow
Option parsing handles `-6`, `-4`, `-p`, `-a`, and `-h`. `setup()` creates a namespace, a veth pair, brings loopback/veths up, and assigns either the IPv6 address on `veth0` or IPv4 address on loopback. The script then runs `./bind_bhash` inside the namespace after setting `ulimit -n`, and finally deletes the namespace.

## Dependencies
It requires root, network namespaces, veth, the compiled `bind_bhash` binary, and a shell that supports the used syntax.

## Integration Points
The top-level net Makefile lists the script in `TEST_PROGS` and builds `bind_bhash` as a generated file.

## Risks
There is no trap around cleanup, so an early failure can leave a namespace behind. The benchmark's large fd requirement may exceed host limits despite the local ulimit.

## Test/Build Signals
Success is inherited from `bind_bhash`, typically printing elapsed bind time. Failures come from namespace setup, address assignment, or the benchmark process.
