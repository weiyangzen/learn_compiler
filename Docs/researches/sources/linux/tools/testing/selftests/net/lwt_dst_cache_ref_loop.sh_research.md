# Research: sources/linux/tools/testing/selftests/net/lwt_dst_cache_ref_loop.sh

## Purpose
This shell test creates lightweight tunnel routing scenarios that can trigger destination-cache reference loops in affected encapsulation users. It is primarily a crash/leak detector and explicitly requires kmemleak or external observation to prove absence of leaks.

## Important APIs/Data Structures
- Namespaces `alpha`, `beta`, and `gamma` form a routed IPv6 topology.
- Compatibility flags `skip_ila`, `skip_ioam6`, `skip_rpl`, and `skip_seg6` record route-encap support.
- `run_ila`, `run_ioam6`, `run_rpl`, and `run_seg6` each install an encapsulating route and send pings.
- `ila_lsmod` tracks whether the script loaded the `ila` module.

## Control Flow
The script sources `lib.sh`, probes route-encap support in a temporary namespace, sets up a three-node veth topology, verifies baseline ping, runs each encapsulation case, and cleans up namespaces and the optional module.

## Dependencies
It depends on `iproute2`, IPv6, veth, network namespaces, `ping6`, route encap support for ILA/IOAM6/RPL/SRv6, optional `modprobe ila`, and external kmemleak checking for the intended signal.

## Integration Points
It uses `setup_ns` and `cleanup_ns` from `lib.sh`. The test belongs to net selftests but is intentionally not a conventional pass/fail functional assertion beyond setup viability.

## Risks
The script warns that affected kernels may crash. The test output can look successful even if the reference-loop bug exists unless kmemleak is consulted. Encapsulation support varies by kernel config and modules.

## Test/Build Signals
Runtime prints `TEST:` or `SKIP:` per encapsulation. Exit status mainly reflects setup compatibility; leak detection must be performed externally.
