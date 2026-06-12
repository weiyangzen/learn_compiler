# Research: sources/linux/fs/dlm/config.c

## Purpose
Implements DLM configfs configuration under `/config/dlm`, including cluster-wide tunables, communication endpoints, lockspace membership, node removal state, local node identity, and defaults for DLM runtime configuration.

## Important APIs/Data Structures
Exports `dlm_config_init`, `dlm_config_exit`, `dlm_config_nodes`, `dlm_comm_seq`, `dlm_our_nodeid`, `dlm_our_addr`, `dlm_rhash_rsb_params`, and global `dlm_config`. Internal configfs objects include `dlm_clusters`, `dlm_cluster`, `dlm_spaces`, `dlm_space`, `dlm_comms`, `dlm_comm`, `dlm_nodes`, `dlm_node`, and `dlm_member_gone`.

Cluster attributes update fields in `struct dlm_config_info`: TCP port, buffer size, rsb table size, recovery timer, toss/scan seconds, logging, protocol, mark, new RSB count, recover callbacks, and cluster name. Comm attributes expose node ID, local flag, socket addresses, address list, and packet mark. Node attributes expose node ID, weight, and release-recover value.

## Control Flow
`dlm_config_init` registers the root configfs subsystem named `dlm`. Creating a cluster allocates default `spaces` and `comms` groups and stores global pointers used for later lookups. Creating a space allocates a `nodes` subgroup and initializes member lists. Creating a comm item parses its name as node ID, assigns a nonzero sequence number, and starts with no addresses. Creating a node item parses node ID, captures the current comm sequence, sets default weight/new flags, and adds the node to the space membership list.

Attribute stores validate capabilities and values, then update global config or per-item state. TCP port and protocol changes are rejected once lowcomms is running. Comm address writes require a full `sockaddr_storage`, pass the address to midcomms, and retain it for display and local address queries. Dropping a node moves its node ID and release-recover flag to `members_gone`; `dlm_config_nodes` later returns both active and gone entries to DLM and frees gone records.

## Dependencies
Depends on configfs, kernel capability checks, socket address types, IPv4/IPv6 formatting, DLM constants, `midcomms` for address registration/connection close, `lowcomms` for runtime state and mark updates, DLM internal resource structure offsets for `rhashtable_params`, and global configfs subsystem locking.

## Integration Points
Userspace cluster managers populate `/config/dlm/...` before starting lockspaces. DLM lockspace membership code calls `dlm_config_nodes` to discover active/new/gone members. Communications code calls `dlm_our_nodeid`, `dlm_our_addr`, and reads `dlm_config` defaults/tunables. Resource table creation uses `dlm_rhash_rsb_params`.

## Risks
Global `space_list`, `comm_list`, and `local_comm` assume the single active cluster layout described in the file. Some setters are live-sensitive: changing protocol or TCP port while lowcomms runs is blocked, but other tunables update directly. `dlm_our_nodeid` dereferences `local_comm` without a NULL check, so callers must only use it after local comm setup. Dropping a node can fail to allocate `dlm_member_gone`, losing release-recover notification. Address writes trust binary configfs input size and family.

## Test/Build Signals
Build signal is configfs attributes and subsystem registration resolving in `dlm.o`. Runtime signals include creating `/config/dlm/<cluster>/spaces/<space>/nodes/<node>` and `/comms/<node>`, reading `dlm_config_nodes` with active and gone entries, rejecting invalid protocols/buffer sizes/zero-only fields, blocking port/protocol changes while lowcomms runs, and returning local addresses after comm address setup.
