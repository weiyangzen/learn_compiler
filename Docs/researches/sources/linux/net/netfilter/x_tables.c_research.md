# Research: sources/linux/net/netfilter/x_tables.c

## Purpose
`x_tables.c` is the shared backend for iptables, ip6tables, arptables, and ebtables-style x_tables. It manages match/target registration, rule/table validation, table lookup/replacement, per-network namespace table state, procfs listings, compatibility offsets, and hook allocation.

## Important APIs/Data Structures
Core state is split across global `struct xt_af` arrays per NFPROTO family and per-net `struct xt_pernet` table lists. Important exported APIs include `xt_register_{match,target}{,es}()`, request/find helpers, `xt_check_match()`, `xt_check_target()`, table allocation/free/replace/register/unregister helpers, `xt_hook_ops_alloc()`, template registration, procfs init/fini, and legacy percpu counter helpers. `struct xt_template` supports lazy table creation per net namespace.

## Control Flow
Module init allocates per-family state, initializes match/target/template lists and mutexes, then registers pernet state. Extension modules register matches and targets into family lists. Rule load paths find extensions, validate size, table, family, hook, protocol, entry offsets, verdicts, and optional extension-specific callbacks. Table registration duplicates metadata, swaps bootstrap/new table info, registers net hooks, audits the operation, and adds the table to the namespace list. Replacement allocates jump stacks, swaps `table->private` under bottom-half exclusion, then waits for in-flight legacy readers. Unregister is staged through pre-exit hook removal and final dead-table cleanup.

## Dependencies
The file depends on net namespaces, procfs/seq_file, audit, netfilter core, ip/ip6/arp table headers, optional legacy x_tables, and optional 32-bit compat support.

## Integration Points
Every xtables match/target in this group registers through this backend. Family table modules depend on the table lookup, template, hook allocation, and replacement APIs. `xt_tee_enabled` is exported for TEE-related recursion handling.

## Risks
This file is concurrency-heavy: module references, mutex ordering, RCU/hook publication, bottom-half replacement, and netns teardown must remain coordinated. Compat offset arithmetic and entry boundary validation protect user-supplied rulesets. Table size limits and jump stack allocation guard memory abuse.

## Test/Build Signals
Build with legacy, nft compat, procfs, compat, IPv6, ARP, and bridge combinations. Exercise extension registration/unregistration, table autoloading, procfs listings, invalid rule offsets/verdicts, concurrent table replacement, namespace teardown, and TEE reentry paths.
