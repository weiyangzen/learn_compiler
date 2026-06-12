# Research: sources/linux/net/mctp/test/route-test.c

## Purpose
`route-test.c` provides the KUnit test suite for MCTP route, input, output, fragmentation, reassembly, tag, bind-lookup, gateway, flow-extension, and edge-case behavior.

## Important APIs/Data Structures
- KUnit suite name: `mctp-route`.
- Parameterized test structs cover fragmentation sizes, RX headers, route input delivery, reassembly sequences, key matching, gateway MTU paths, and bind lookup cases.
- Test helpers from `utils.h` create synthetic MCTP netdevs, routes, destinations, and skbs.
- Tests directly call internal static functions because the file is included by `route.c` under `CONFIG_MCTP_TEST`.

## Control Flow
- Fragment tests call `mctp_do_fragment_route()` and inspect transmitted skb count, SOM/EOM flags, sequence numbers, lengths, and single-skb preservation.
- Input tests call `mctp_pkttype_receive()` or `mctp_dst_input()` and validate socket delivery, drops, reassembly, clone handling, refcounts, and null-EID handling.
- Key tests pre-create `mctp_sk_key` objects and validate exact, wildcard, broadcast, and tag-owner matching.
- Output tests call `mctp_local_output()` and route lookup paths to validate tag creation, flow extension propagation, gateway loops, gateway MTU clamping, neighbour-based output headers, and no-source-EID behavior.
- Bind lookup tests install multiple sockets with distinct bind/connect scopes and assert delivery to the expected socket.

## Dependencies
- Includes KUnit, MCTP core headers, MCTP device headers, and `utils.h`.
- Depends on internals from `route.c` via textual inclusion, including static functions and static globals.
- Some tests require `CONFIG_MCTP_FLOWS`; otherwise they skip.

## Integration Points
- Compiled only when `CONFIG_MCTP_TEST` is enabled through `route.c`.
- Exercises behavior used by `af_mctp.c`, `device.c`, and `neigh.c`.

## Risks
- Tests manipulate internal lists and keys directly; cleanup must be exact to avoid cross-test contamination.
- Some tests assume the default MCTP network and an initially empty key list.
- Direct inclusion means changes to static names or helper signatures in `route.c` can break tests.

## Test/Build Signals
- Provides broad route-path regression coverage through KUnit.
- Passing suite indicates route fragmentation/reassembly/key/bind/gateway behavior remains aligned with current expectations.
