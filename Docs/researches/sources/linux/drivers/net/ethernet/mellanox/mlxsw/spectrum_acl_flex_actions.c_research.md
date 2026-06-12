# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_acl_flex_actions.c

## Purpose
This file adapts the core ACL flexible-action encoder to Spectrum hardware resources. It allocates and frees KVDL action sets and port-based forwarding entries, manages counters, mirror/span state, policers, and sampling, and exposes generation-specific `mlxsw_afa_ops` tables for Spectrum-1 and Spectrum-2+ devices.

## Important APIs/Data Structures
The public lifecycle functions are `mlxsw_sp_afa_init` and `mlxsw_sp_afa_fini`. Exported operation tables are `mlxsw_sp1_act_afa_ops` and `mlxsw_sp2_act_afa_ops`.

Important callbacks include KVDL action-set add/delete/activity-get, forwarding-entry add/delete, counter index get/put, mirror add/delete, policer add/delete, and sampler add/delete. Spectrum-2 ops set `dummy_first_set = true` and support action-set activity queries and sampling, while Spectrum-1 rejects sampling and does not support activity queries.

## Control Flow
`mlxsw_sp_afa_init` creates a core AFA object using the hardware `ACL_ACTIONS_PER_SET` resource and the generation-specific ops already selected in `mlxsw_sp`. When the core AFA needs to store a non-first action set, this adapter allocates a KVDL ACTSET entry, writes `PEFA`, and returns the index; the first set remains stored in the TCAM entry. Forwarding entries allocate KVDL PBS entries and write `PPBS`.

Mirror and sampler add paths acquire a SPAN agent and mark the analyzed ingress or egress port; rollback releases the SPAN agent if port acquisition fails. Spectrum-2 sampling also configures policy-engine sample trigger parameters and rolls them back on failure. Policers are added as single-rate byte policers.

## Dependencies
The file depends on `core_acl_flex_actions.h`, `spectrum_acl_flex_actions.h`, `spectrum_span.h`, KVDL allocation/free helpers, `PEFA` and `PPBS` register packers, flow counters, policers, SPAN, psample, and sample-trigger infrastructure.

## Integration Points
`mlxsw_sp_acl_init` creates rule-info action blocks through the AFA object initialized here. ACL action helper functions in `spectrum_acl.c` append high-level actions that eventually allocate resources through these callbacks. TCAM entry writers consume the first action set directly and KVDL indices for chained action sets.

## Risks
Resource rollback is critical: failed `PEFA`/`PPBS` writes must free KVDL entries, and failed SPAN port acquisition must release agents. Spectrum-1 sampling delete is a `WARN_ON_ONCE` path because sampling should never have been added. Activity polling behavior differs by generation. Spectrum-2 sampling shares the policy-engine sample trigger, so add/delete must remain balanced.

## Test/Build Signals
Build signals include successful linkage with AFA core, KVDL, SPAN, sample, policer, and counter APIs. Runtime signals include successful ACL rule action commits, KVDL entries released on rule deletion, mirror and sample offloads acquiring/releasing SPAN state, Spectrum-1 sampling returning `-EOPNOTSUPP`, and Spectrum-2 activity queries through `PEFA`.
