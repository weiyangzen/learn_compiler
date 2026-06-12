# Research: sources/linux/fs/ocfs2/cluster/nodemanager.c

## Purpose
This file implements the OCFS2 cluster nodemanager module. It exposes cluster and node configuration through configfs, maintains the single active cluster, maps node numbers and IP addresses to node objects, starts/stops local network listening, installs heartbeat configfs groups, manages sysfs/logmask setup, and coordinates module initialization/exit.

## Important APIs and Data Structures
Exported APIs include `o2nm_get_node_by_num()`, `o2nm_configured_node_map()`, `o2nm_get_node_by_ip()`, `o2nm_node_get()`, `o2nm_node_put()`, `o2nm_this_node()`, `o2nm_depend_item()`, `o2nm_undepend_item()`, `o2nm_depend_this_node()`, and `o2nm_undepend_this_node()`. The global `o2nm_single_cluster` represents the sole configured cluster.

Configfs state is held in `struct o2nm_cluster`, `struct o2nm_node`, private node/cluster group wrappers, and the static `o2nm_cluster_group` configfs subsystem. Node attributes include number, IPv4 address, IPv4 port, and local flag. Cluster attributes include idle timeout, keepalive delay, reconnect delay, and fence method.

## Control Flow
Module init initializes heartbeat, o2net, heartbeat callbacks, configfs subsystem, and o2cb sysfs. Creating a cluster under configfs allocates the cluster, node group, and heartbeat group, initializes locks, default network timeouts, fence method, and sets `o2nm_single_cluster`. Creating a node allocates a node item; setting address inserts it into the cluster IP rbtree, setting port records the network port, setting number installs it into the node-number array and bitmap, and setting local starts o2net listening if needed.

Node deletion disconnects o2net from that node, stops listening if deleting the local node, removes the IP rbtree entry and node-number bitmap entry, and drops the config item. Cluster deletion removes default groups and clears `o2nm_single_cluster`. Module exit unregisters o2net heartbeat callbacks, configfs, o2cb sysfs, o2net, and heartbeat.

## Dependencies
The file depends on Linux configfs, slab/string/kernel/module APIs, rbtree and locking primitives. OCFS2 cluster dependencies include `tcp.h` for network start/stop and connection counts, `heartbeat.h` for heartbeat group allocation, `sys.h` for o2cb sysfs, and `masklog.h` for cluster logging.

## Integration Points
Heartbeat uses nodemanager lookups to resolve live node numbers and to pin configfs items. O2net uses node address/port/local state to connect peers and receive messages. Quorum reads the configured fence method through `o2nm_single_cluster`. User space configures `/sys/kernel/config/cluster/...` entries to establish the cluster layout.

## Risks
Only one cluster is supported, enforced by `o2nm_single_cluster`. Attribute order matters: address and port must be set before node number, and all three before local can be enabled. Network timeout values cannot change after peers are connected. Node deletion races with heartbeat/network users are mediated by configfs references and dependencies; incorrect dependency pairing can block removal or allow use-after-free.

## Test and Build Signals
Build signals include successful module init/exit linkage with heartbeat, o2net, configfs, sysfs, and masklog. Runtime signals include configfs cluster creation, node attribute validation, duplicate node/IP rejection, local listener start/stop, configured-node bitmap correctness, and cleanup on module unload.
