# Research: sources/linux/include/linux/of_graph.h

## Purpose
Declares OF graph helpers for traversing `ports`, `port`, and `endpoint` nodes used to describe media/display/data-flow topology.

## Important APIs/data structures
APIs include endpoint/port iterators, `of_graph_get_next_endpoint`, `of_graph_get_endpoint_by_regs`, remote endpoint/port/parent lookup, port lookup by ID, endpoint counting, and `of_graph_parse_endpoint` into `struct of_endpoint` with port, endpoint, bus type, and bus-specific data.

## Control flow
Consumers iterate local endpoints, parse their reg/bus metadata, follow remote-endpoint phandles to the peer endpoint, and derive the remote port or device parent for graph binding.

## Dependencies
Depends on core OF node traversal/reference helpers, phandle parsing, and optional `CONFIG_OF` stubs.

## Integration points
Integrates DT topology descriptions with DRM, V4L2, media, display bridge, and interconnect-style drivers.

## Risks
Every returned node reference needs balanced put handling. Missing `remote-endpoint`, duplicate reg values, or malformed nested port layouts can prevent graph links from binding.

## Test/build signals
Build signals are graph users compiling with stubs. Runtime signals include endpoint counts matching DT, parsed bus metadata, and successful local-to-remote device binding.
