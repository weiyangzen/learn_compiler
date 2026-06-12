# Research: sources/linux/net/ipv4/netfilter/iptable_raw.c

## Purpose
Provides the legacy IPv4 iptables `raw` table for early prerouting and local-output rules, including an option to place it before defragmentation.

## Important APIs/Data Structures
Defines two `xt_table` descriptors named `"raw"`: `packet_raw` at priority `NF_IP_PRI_RAW` and `packet_raw_before_defrag` at `NF_IP_PRI_RAW_BEFORE_DEFRAG`. Module parameter `raw_before_defrag` selects which descriptor is used. `rawtable_ops` holds generated hook ops.

## Control Flow
Module init chooses the table based on `raw_before_defrag`, allocates hook ops with `ipt_do_table`, registers per-net operations, and registers the table template. Per-net table init repeats the same descriptor selection, allocates an initial table, and registers it. Exit unregisters the template, per-net state, and hook ops.

## Dependencies
Depends on `ip_tables.c`, x_tables template/hook allocation, IPv4 netfilter priorities, module parameter handling, and per-net lifecycle.

## Integration Points
Used for early rules such as NOTRACK/TRACE and for `rpfilter` matches. Its priority relative to defrag affects what later conntrack and raw rules see.

## Risks
The selected table descriptor must be consistent between module init and per-net table init. Exit unregisters by `packet_raw`; when `raw_before_defrag` is enabled, behavior depends on name/template handling rather than pointer equality. Moving raw before defrag can expose fragmented packets to rules that normally expect defragmented data.

## Test/Build Signals
Tests should load with and without `raw_before_defrag`, confirm hook priority ordering, add prerouting/output raw rules, validate fragmented packet behavior, and verify module unload unregisters the raw table.
