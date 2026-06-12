# Research: sources/linux/include/linux/seq_file_net.h

## Purpose
This header provides small helpers for retrieving the network namespace associated with a `seq_file`.

## Important APIs/Data Structures
`struct seq_net_private` stores a `struct net *net` and `netns_tracker` when `CONFIG_NET_NS` is enabled. `seq_file_net()` extracts the namespace from `seq->private` when namespaces are enabled or returns `&init_net` otherwise. `seq_file_single_net()` handles the single-open case where `seq->private` stores `struct net *` directly.

## Control Flow
Network procfs or seq_file code stores namespace context in `seq->private`. Show callbacks call `seq_file_net()` or `seq_file_single_net()` to select the correct namespace for lookup and rendering. Non-network-namespace builds always use `init_net`.

## Dependencies
The header includes `linux/seq_file.h` and `net/net_trackers.h`, and declares `struct net` plus `init_net`. It is gated by `CONFIG_NET_NS`.

## Integration Points
It integrates seq_file reporting with per-network-namespace proc files and namespace lifetime tracking.

## Risks
The two helpers expect different private-data layouts; using `seq_file_net()` for a single-open file that stores `struct net *` directly will misinterpret memory. Namespace lifetime tracking must be paired correctly in the code that allocates the private data.

## Test/Build Signals
Build signals include network namespace enabled and disabled configurations. Runtime signals include correct per-netns `/proc/net` output and no namespace refcount leaks.
