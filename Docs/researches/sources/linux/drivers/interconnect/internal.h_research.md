# Research: sources/linux/drivers/interconnect/internal.h

## Purpose
`internal.h` exposes private interconnect core structures and functions to implementation files that need internals but should not be part of the public consumer/provider API. In this subset it is used by `core.c`, `debugfs-client.c`, and `icc-kunit.c`.

## Important APIs/Data Structures
`struct icc_req` represents one consumer constraint attached to one node. It carries an hlist link, target `icc_node`, requesting `device`, enabled flag, optional tag, and average/peak bandwidth. `struct icc_path` stores a path name, node count, and a flexible array of `icc_req` entries, one per hop. Private prototypes are `icc_get(struct device *dev, const char *src, const char *dst)` and `icc_debugfs_client_init(struct dentry *icc_dir)`.

## Control Flow
The header has no executable flow, but it defines the memory layout used by `path_init()` in `core.c`: request entries are allocated with the path and then inserted into each node's request list. `debugfs-client.c` uses `icc_get()` for name-based path acquisition, and KUnit tests allocate mock paths using the same flexible-array layout.

## Dependencies
It depends conceptually on `struct icc_node`, `struct device`, and `struct dentry` declarations supplied by included source files and interconnect headers. The flexible array uses `__counted_by(num_nodes)` for bounds annotation.

## Integration Points
This is the bridge between the public interconnect API and files that need to inspect or synthesize core path state. It intentionally keeps `struct icc_path` opaque to normal consumers while allowing core-adjacent code to manipulate request entries.

## Risks
Any layout change affects tests and debugfs code that allocate or traverse `struct icc_path`. Because `icc_req` entries are linked into node request lists, stale paths or incomplete cleanup can corrupt aggregation. The private `icc_get()` by node name is deliberately not a normal public interface.

## Test/Build Signals
Compilation of `core.c`, `debugfs-client.c`, and `icc-kunit.c` validates this header. KUnit mock path creation exercises the flexible-array contract and request-list expectations.
