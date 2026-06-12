# Research: sources/linux/net/bridge/netfilter/ebtable_filter.c

## Purpose
This file implements the legacy ebtables `filter` table for bridge frame filtering at local input, forwarding, and local output.

## Important APIs/data structures
It defines `FILTER_VALID_HOOKS`, three initial base chains (`INPUT`, `FORWARD`, `OUTPUT`), a `struct ebt_replace_kernel` table description, `struct ebt_table frame_filter`, and three `struct nf_hook_ops` entries that all dispatch to `ebt_do_table()`.

## Control flow
Module initialization registers per-net cleanup operations and an ebtables template. Instantiation registers the table and hooks for `NF_BR_LOCAL_IN`, `NF_BR_FORWARD`, and `NF_BR_LOCAL_OUT`. Each hook evaluates the current table with default accept policies. Pre-exit unregisters hooks and exit frees table state.

## Dependencies
It depends on legacy ebtables core APIs, bridge netfilter hook constants, module infrastructure, and per-net registration.

## Integration points
It is built by `CONFIG_BRIDGE_EBT_T_FILTER` and provides the standard legacy ebtables filtering table used by userspace `ebtables -t filter`.

## Risks
Hook priority differs for local output (`NF_BR_PRI_FILTER_OTHER`) versus bridged input/forward (`NF_BR_PRI_FILTER_BRIDGED`), so priority changes can alter interaction with other bridge netfilter modules. Per-net table lifecycle must keep hooks unregistered before private table memory is freed.

## Test/build signals
Build with `CONFIG_BRIDGE_EBT_T_FILTER` and legacy ebtables. Runtime checks should install INPUT/FORWARD/OUTPUT rules, verify default accept policy, confirm hook priorities relative to NAT/conntrack where relevant, and exercise namespace teardown.
