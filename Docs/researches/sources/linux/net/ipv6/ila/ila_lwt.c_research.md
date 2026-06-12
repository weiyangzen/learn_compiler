# Research: sources/linux/net/ipv6/ila/ila_lwt.c

## Purpose
`ila_lwt.c` implements ILA as a lightweight tunnel encapsulation. It builds per-route ILA state from netlink attributes, translates destination locators on output or input routes, caches resolved destinations, and exposes route encap dump/compare operations.

## Important APIs/data structures
`struct ila_lwt` embeds `struct ila_params`, a `struct dst_cache`, and flags for connected route caching and output-versus-input hook mode. The registration table is `ila_encap_ops`, a `struct lwtunnel_encap_ops` with build, destroy, output, input, fill, size, and compare callbacks.

## Control flow
`ila_build_state()` validates AF_INET6, parses nested ILA attributes, infers or validates identifier type, selects hook type and checksum mode, allocates lwt state, initializes the dst cache, stores locator parameters, precomputes checksum diff, and marks the state as redirecting input/output. `ila_output()` optionally translates the destination locator, uses the original route for gateway/cache routes, otherwise gets or builds a cached route for the translated destination and forwards via `dst_output()`. `ila_input()` translates in the reverse direction when configured for input hooks and resumes original input.

## Dependencies
Dependencies include lwtunnel core, IPv6 route lookup, XFRM lookup, dst cache, netlink attribute parsing, ILA common checksum helpers, and UAPI ILA constants.

## Integration points
`ila_lwt_init()` registers `LWTUNNEL_ENCAP_ILA`, and `ila_lwt_fini()` unregisters it. IPv6 route configuration can attach this lwt state to routes, while `ila_common.c` performs the actual locator/checksum mutation.

## Risks
Route-output translation mutates the packet before route lookup, so cached destinations must not create lwtstate reference loops. Only LUID identifiers are accepted in this implementation. Attribute validation must reject incompatible checksum-neutral input and unsupported hook/identifier types.

## Test/build signals
Build signals are successful `lwtunnel_encap_add_ops()`. Tests should cover netlink state construction, invalid identifiers/hook/checksum modes, route-output and route-input translation, connected-route dst cache behavior, XFRM lookup failures, encap dump sizing/fill, compare semantics, and state destruction.
