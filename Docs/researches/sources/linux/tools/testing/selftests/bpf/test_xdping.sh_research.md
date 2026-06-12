# Research: sources/linux/tools/testing/selftests/bpf/test_xdping.sh

## Purpose
`test_xdping.sh` sets up a simple veth topology and exercises the `xdping` utility in skb and driver modes, with and without a peer server process.

## Important APIs/data structures
The script defines `TARGET_NS`, `TARGET_IP`, and `LOCAL_IP`. Functions are `setup()`, `cleanup()`, and `test()`. `server_pid` tracks the optional namespace-side server for each test. The `test()` helper accepts client and server argument strings, launches the server if requested, runs the root-namespace client, terminates the server, and prints a PASS line.

## Control flow
The script enables `set -e`, installs `cleanup` on `EXIT`, creates namespace `xdp_ns0` and a `veth0`/`veth1` pair, then runs two skb-mode client cases for each of no-server and server modes. It then runs driver-mode server/client cases with default and count-10 options. Final success prints `OK. All tests passed`.

## Dependencies
It depends on `ip`, network namespaces, veth, `xdping`, XDP skb/native support, and network administration privileges. Driver/native mode depends on veth support for native XDP in the running kernel.

## Integration points
This script is a kselftest wrapper around the compiled `xdping` binary. It validates option combinations such as interface selection, skb mode `-S`, native mode `-N`, server mode `-s`, and count `-c`.

## Risks
The server startup wait is a fixed `sleep 10`, which can be slow or still insufficient on stressed systems. `cleanup()` references `server_pid` and kills it without verifying it is still the expected process. Existing namespace/interface names are fixed and can collide with stale state if cleanup failed.

## Test/build signals
Any failed `xdping` command aborts through `set -e`. Success prints individual PASS lines and `OK. All tests passed`, then exits 0. Cleanup on exit removes the namespace/interface and terminates a live server.
