# Research: sources/linux/include/net/netns/flow_table.h

## Purpose
Defines per-network-namespace flow-table statistics storage.

## Important APIs/Data Structures
`struct nf_flow_table_stat` tracks workqueue add, delete, and stats operations. `struct netns_ft` stores a per-CPU pointer to those stats.

## Control Flow
Flow-table code increments or decrements per-CPU counters through macros in `nf_flow_table.h` as offload work is queued or processed.

## Dependencies
Depends on per-CPU allocation and netfilter flow-table users.

## Integration Points
Embedded in `struct net` as `net->ft` and consumed by flow-table procfs/stat reporting.

## Risks
Stats pointer must be allocated before flow-table macros run. Per-CPU and atomic variants must be used in the right context.

## Test/Build Signals
Runtime signals include changing add/delete/stats counters under flow offload activity and clean allocation/free across namespace lifetime.
