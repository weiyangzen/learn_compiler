# Research: sources/linux/net/netfilter/xt_CT.c

## Purpose
`xt_CT.c` implements the `CT` target, allowing rules to mark packets untracked or attach a conntrack template with zone, helper, event mask, and timeout settings.

## Important APIs/Data Structures
It supports `struct xt_ct_target_info` and `struct xt_ct_target_info_v1` across target revisions. It allocates templates with `nf_ct_tmpl_alloc()`, sets zones via `struct nf_conntrack_zone`, adds helper state with `nf_ct_helper_ext_add()`, event cache state with `nf_ct_ecache_ext_add()`, and optional timeout state through conntrack timeout APIs.

## Control Flow
Runtime skips packets that already have `_nfct`; otherwise it increments and attaches the prepared template as `IP_CT_NEW`, or attaches `IP_CT_UNTRACKED` for notrack. Checkentry validates flags per revision, acquires conntrack unless notrack is requested, allocates a template, adds optional event/helper/timeout extensions, marks the template confirmed, and stores it in userspace-hidden target data. Destroy drops queued hook packets when helper or timeout state was used, releases helper references, conntrack namespace references, timeout state, and the template.

## Dependencies
The file depends on x_tables, IPv4/IPv6 entry parsing, nf_conntrack core, helpers, event cache, timeout support, zones, and `nf_queue_nf_hook_drop()`.

## Integration Points
It registers CT target revisions for IPv4 and IPv6 raw table use. It is a key bridge between xtables rule evaluation and conntrack template behavior.

## Risks
Helper and timeout names must be nul-terminated and protocol-specific. Zone flags depend on `CONFIG_NF_CONNTRACK_ZONES`. Destroy must unwind helper references and netns references exactly once. Attaching templates to already tracked packets is intentionally skipped.

## Test/Build Signals
Build with and without conntrack zones/timeouts. Test notrack, zone direction, zone mark, helper assignment with protocol constraints, timeout assignment, event masks, destroy/unload, and packets already carrying conntrack state.
