# Research: sources/linux/net/sched/sch_ingress.c

## Purpose

`sch_ingress.c` implements the `ingress` and `clsact` qdiscs. These are classifier/action attachment points rather than packet queues: `ingress` attaches an ingress filter block, while `clsact` attaches both ingress and egress filter blocks.

## Important APIs/Data Structures

- `struct ingress_sched_data` stores one `tcf_block`, block metadata, and a `mini_Qdisc_pair` tied to the device TCX ingress entry.
- `struct clsact_sched_data` stores separate ingress and egress blocks, block metadata, and mini qdisc pairs.
- `clsact_chain_head_change()` swaps mini qdisc program heads when classifier chains change.
- Qdisc callbacks include `ingress_init()`, `ingress_destroy()`, `clsact_init()`, `clsact_destroy()`, `ingress_dump()`, and block index get/set helpers.
- Class operations expose `tcf_block`, `find`, `bind_tcf`, and `unbind_tcf`; there is no real leaf queue.

## Control Flow

`ingress_init()` requires parent `TC_H_INGRESS`, increments the global ingress queue count, creates or fetches the device ingress TCX entry, initializes a mini qdisc pair, configures block binder metadata, obtains the filter block, and links the mini qdisc pair to the block.

`clsact_init()` requires parent `TC_H_CLSACT`, increments both ingress and egress queue counters, then performs analogous setup for ingress and egress TCX entries and filter blocks.

Destroy paths put the filter blocks, decrement mini qdisc references on TCX entries, remove inactive TCX entries from the device, free them, and decrement ingress or egress queue counters.

Class lookup is synthetic: `ingress` maps any minor to a single handle-like value, while `clsact` recognizes only ingress and egress minors.

## Dependencies

- TC classifier block APIs: `tcf_block_get_ext()`, `tcf_block_put_ext()`, and `struct tcf_block_ext_info`.
- TCX and mini qdisc APIs: `tcx_entry_fetch_or_create()`, `tcx_entry_update()`, `tcx_entry_free()`, `tcx_miniq_inc()`, `tcx_miniq_dec()`, and `mini_qdisc_pair_*`.
- Device queue counters through `net_inc_ingress_queue()`, `net_dec_ingress_queue()`, `net_inc_egress_queue()`, and `net_dec_egress_queue()`.

## Integration Points

- Registers two qdiscs from one module: `ingress` and `clsact`.
- Block binder types are `FLOW_BLOCK_BINDER_TYPE_CLSACT_INGRESS` and `FLOW_BLOCK_BINDER_TYPE_CLSACT_EGRESS`.
- The qdisc static flags include `TCQ_F_INGRESS` and `TCQ_F_CPUSTATS`.
- Block index setters/getters allow shared block management through rtnetlink.

## Risks

- Init error paths allocate TCX miniq state before all blocks are acquired; cleanup relies on later destroy only for fully installed qdiscs.
- `clsact` has two independent TCX entries, so partial failures after ingress setup can leave state that must be unwound by qdisc framework behavior.
- These qdiscs do not enqueue or dequeue packets, so treating them as normal queueing qdiscs would be incorrect.
- Class handles are synthetic and limited; callers must use the right ingress/egress minors for `clsact`.

## Test/Build Signals

- Build should include TCX and classifier headers and register both qdisc ids.
- Functional tests are `tc qdisc add dev DEV ingress` and `tc qdisc add dev DEV clsact`, followed by adding ingress and egress filters.
- Block sharing and block index dumps validate `*_block_set` and `*_block_get`.
- Removing qdiscs should drop TCX entries when no mini qdisc users remain.
