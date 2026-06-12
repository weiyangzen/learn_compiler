# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_qdisc.c

## Purpose

`spectrum_qdisc.c` implements Mellanox Spectrum traffic-control qdisc offload state for a port. It receives TC qdisc setup callbacks for RED, TBF, FIFO, PRIO, and ETS, models the offloaded qdisc hierarchy in driver-owned memory, validates supported topology combinations, programs Spectrum congestion-management and scheduling hardware, maintains deltas for TC-visible statistics, and exposes qevent block support for RED early-drop and ECN-mark events.

The file is also responsible for per-port qdisc lifetime. `mlxsw_sp_tc_qdisc_init()` allocates `mlxsw_sp_port->qdisc` and initializes its mutex, while `mlxsw_sp_tc_qdisc_fini()` destroys the mutex and frees the state.

## Important APIs and Data Structures

The central abstraction is `struct mlxsw_sp_qdisc_ops`. Each supported qdisc type supplies callbacks for parameter validation, replacement/programming, destroy, stats, extended stats, stats baseline cleanup, unoffload behavior, class lookup, class count, and optional priority/tclass mapping. Static ops instances bind this interface to RED, TBF, FIFO, PRIO, and ETS.

`struct mlxsw_sp_qdisc` is the node type for the offloaded tree. It stores the TC handle, per-qdisc base stats, RED xstats baselines, optional ETS metadata, ops pointer, parent pointer, child qdisc array, and class count. RED and TBF are represented as classful qdiscs with one child class; PRIO and ETS allocate `IEEE_8021QAZ_MAX_TCS` children.

`struct mlxsw_sp_qdisc_state` is per-port state. It owns the root qdisc, a mutex protecting qdisc state, and a "future FIFO" cache (`future_handle`, `future_fifos[]`) used to remember invisible FIFO notifications that can arrive before their classful PRIO/ETS/RED/TBF parent is known.

`struct mlxsw_sp_qdisc_ets_data` and `struct mlxsw_sp_qdisc_ets_band` map ETS/PRIO bands to priority bitmaps and hardware traffic-class numbers. `MLXSW_SP_PRIO_BAND_TO_TCLASS()` reverses Linux band order into Spectrum traffic-class numbering.

The qevent side uses `struct mlxsw_sp_qevent_block` to pair a flow block with a list of qevent bindings and one matchall action entry, and `struct mlxsw_sp_qevent_binding` to bind a qdisc handle/tclass to a Spectrum SPAN trigger and an allowed action mask.

Exported entry points from this file are:

- `mlxsw_sp_setup_tc_red()`, `mlxsw_sp_setup_tc_tbf()`, `mlxsw_sp_setup_tc_fifo()`, `mlxsw_sp_setup_tc_prio()`, and `mlxsw_sp_setup_tc_ets()`.
- `mlxsw_sp_setup_tc_block_qevent_early_drop()` and `mlxsw_sp_setup_tc_block_qevent_mark()`.
- `mlxsw_sp_tc_qdisc_init()` and `mlxsw_sp_tc_qdisc_fini()`.

## Control Flow

Every qdisc setup entry point locks `mlxsw_sp_port->qdisc->lock`, delegates to a private `__mlxsw_sp_setup_tc_*()` function, and unlocks before returning. The private handlers first locate the target qdisc node with `mlxsw_sp_qdisc_find()` using the TC parent handle. Replace commands call `mlxsw_sp_qdisc_replace()`. Non-replace commands require the found qdisc handle to match with `mlxsw_sp_qdisc_compare()`, then dispatch destroy, stats, xstats, or graft commands.

Creation and change flow is centralized. `mlxsw_sp_qdisc_replace()` destroys an existing node if its type differs, creates a new node if the slot is empty, or changes the existing node. `mlxsw_sp_qdisc_create()` validates parameters, allocates child nodes, switches root headroom to TC mode when creating the root, installs ops/handle, validates the whole qdisc tree, then calls the qdisc-specific `replace()` callback. On failure it clears state, restores headroom, and frees children. `mlxsw_sp_qdisc_change()` revalidates parameters and reprograms hardware; if programming fails it calls the optional unoffload callback and destroys the node.

Tree validation enforces the driver's supported qdisc shapes. FIFO is always allowed. RED forbids another RED below it and blocks root TBF and ETS beneath it. TBF is allowed either as a root shaper or as a traffic-class shaper, but multiple nested TC TBF nodes are rejected. PRIO/ETS are rejected once ETS-like scheduling is already forbidden by an ancestor.

Destroy flow is recursive. `mlxsw_sp_qdisc_destroy()` optionally returns root headroom to DCB mode, destroys children, subtracts child backlog from ancestors, invokes the qdisc-specific hardware teardown, cleans stats baselines, clears handle/ops/class count, and frees the child array.

Stats flow converts hardware counters into TC deltas. `mlxsw_sp_qdisc_collect_tc_stats()` derives priority bitmap and tclass from the tree, accumulates per-priority byte/packet counters, adds WRED and tail-drop counts, and reads UC plus MC backlog for the tclass. `mlxsw_sp_qdisc_update_stats()` subtracts the stored baseline, updates TC bstats/qstats, converts cell backlog to bytes, and advances the baseline. RED has additional xstats and overlimits accounting for WRED drops and ECN marks.

RED replace validates nonzero min/max thresholds, checks max against `GUARANTEED_SHARED_BUFFER`, converts byte thresholds to hardware cells, converts probability to a percentage, and programs CWTP/CWTPM congestion profiles. Destroy resets the CWTPM profile. TBF replace validates hardware shaper rate and burst-size encoding, then programs `mlxsw_sp_port_ets_maxrate_set()` at port level for root TBF or subgroup level for class TBF. FIFO is a lightweight stats-only placeholder.

PRIO and ETS share `__mlxsw_sp_qdisc_ets_replace()`. It allocates ETS band metadata, assigns Spectrum tclasses, configures ETS weights/strict mode with `mlxsw_sp_port_ets_set()`, updates Linux priority to Spectrum tclass mapping via `mlxsw_sp_port_prio_tc_set()`, cleans subtree stats when the priority map changes, retroactively installs cached invisible FIFOs, and destroys/configures-off bands above `nbands`.

Graft handling intentionally rejects ambiguous TC qdisc links. If a grafted child handle does not match the expected offloaded class, `mlxsw_sp_qdisc_graft()` destroys any existing offload for that child handle, destroys the child slot at the target band, and returns `-EOPNOTSUPP`.

Qevent flow starts from `mlxsw_sp_setup_tc_block_qevent_*()`, which binds or unbinds a flow block for either early-drop or ECN-mark SPAN triggers. Bind looks up the offloaded qdisc by `f->sch->handle`, stores its current tclass in a qevent binding, and registers a matchall callback if this is a new block. Matchall replace accepts only one rule, one action, chain 0, protocol `ETH_P_ALL`, disabled hardware stats, and either mirror or trap actions. The action is then configured against all qevent bindings through Spectrum SPAN agent allocation, analyzed-port reference acquisition, span-agent binding, and trigger enable. Unbind and destroy reverse those steps.

## Dependencies

The file depends on Linux TC offload data structures from `<net/pkt_cls.h>` and RED stats from `<net/red.h>`, plus standard kernel memory, errno, netdevice, list, mutex, and bit helpers.

It depends on mlxsw Spectrum internals through `spectrum.h`, `spectrum_span.h`, and `reg.h`. Important driver-side dependencies include:

- Port and core state: `struct mlxsw_sp_port`, `struct mlxsw_sp`, `mlxsw_sp_port->qdisc`, `mlxsw_sp_port->periodic_hw_stats`, `mlxsw_sp_port->hdroom`, and `mlxsw_sp_port->local_port`.
- Buffer/headroom helpers: `mlxsw_sp_hdroom_configure()`, `mlxsw_sp_hdroom_prios_reset_buf_idx()`, `mlxsw_sp_hdroom_bufs_reset_lossiness()`, `mlxsw_sp_hdroom_bufs_reset_sizes()`, `mlxsw_sp_bytes_cells()`, and `mlxsw_sp_cells_bytes()`.
- Hardware register helpers: `mlxsw_reg_cwtp_pack()`, `mlxsw_reg_cwtp_profile_pack()`, `mlxsw_reg_cwtpm_pack()`, `mlxsw_reg_write()`, `MLXSW_REG(cwtp)`, and `MLXSW_REG(cwtpm)`.
- ETS/shaper programming: `mlxsw_sp_port_ets_set()`, `mlxsw_sp_port_ets_maxrate_set()`, and `mlxsw_sp_port_prio_tc_set()`.
- SPAN/qevent integration: `mlxsw_sp_span_agent_get()`, `mlxsw_sp_span_agent_put()`, `mlxsw_sp_span_analyzed_port_get()`, `mlxsw_sp_span_analyzed_port_put()`, `mlxsw_sp_span_agent_bind()`, `mlxsw_sp_span_agent_unbind()`, `mlxsw_sp_span_trigger_enable()`, `mlxsw_sp_span_trigger_disable()`, `mlxsw_sp_span_trigger_is_ingress()`, and trap policer lookup.
- Flow block and matchall APIs: `flow_block_cb_lookup()`, `flow_block_cb_alloc()`, `flow_block_cb_add()`, `flow_block_cb_remove()`, `flow_block_cb_incref()`, `flow_block_cb_decref()`, `flow_block_cb_free()`, and `tc_cls_matchall_offload`.

## Integration Points

The exported qdisc setup functions are the integration surface for the driver's TC setup dispatch for RED, PRIO, ETS, TBF, and FIFO qdisc offloads. The qevent helpers form the corresponding integration surface for early-drop and ECN-mark qevent flow blocks. `mlxsw_sp_tc_qdisc_init()` and `mlxsw_sp_tc_qdisc_fini()` are the per-port lifecycle hooks that allocate and release the qdisc state consumed by all setup paths in this file.

The file integrates TC qdisc semantics with hardware resource programming. RED maps to CWTP/CWTPM congestion profiles and WRED/ECN counters. TBF maps to ETS max-rate shapers. PRIO/ETS map Linux priorities and bands to Spectrum tclasses and ETS scheduling weights. FIFO mostly anchors invisible or default qdisc state so stats and graft semantics remain consistent.

The qevent block integration couples TC matchall filters attached to qevents with the Spectrum SPAN subsystem. Early-drop qevents allow mirror or trap actions, while ECN mark qevents allow mirror only.

## Risks

The supported topology is intentionally narrow. Changes to Linux TC qdisc behavior, especially graft/link notification order or parent-handle semantics, can cause offload rejection or silent unoffload through `mlxsw_sp_qdisc_graft()`.

The future FIFO cache is order-sensitive. It assumes invisible FIFO notifications can be cached by future parent major handle and band until the real parent arrives. Incorrect cache invalidation or unexpected notification ordering can leave invisible FIFOs unoffloaded or attached to the wrong child slot.

Stats accounting relies on monotonic hardware counters and baseline subtraction. Counter resets, priority-map changes, or qdisc replacement paths must clean baselines correctly to avoid negative unsigned deltas, duplicated drops, or stale backlog. Backlog is tracked in cells internally and converted to bytes at TC boundaries, so conversion consistency matters.

Root qdisc creation and destruction reconfigure port headroom between TC and DCB modes. Partial failures must restore the original headroom and free child arrays, and teardown must tolerate errors while still clearing software state.

ETS/PRIO replacement can partially program hardware before a later priority or ETS call fails. The code returns the first error but does not roll back every prior band update inside `__mlxsw_sp_qdisc_ets_replace()`, so callers and tests should consider partial hardware state on failure paths.

Qevent bind stores the qdisc tclass at bind time. If the qdisc's priority-to-tclass mapping changes later, existing qevent bindings may need careful review because this file does not visibly refresh binding tclasses during PRIO/ETS replacement.

## Test and Build Signals

Build signals are successful compilation of this translation unit and successful resolution of the Linux TC, flow-block, RED, Spectrum register, Spectrum span, and Spectrum port helper APIs it directly includes or calls. The file depends on kernel TC offload structures for RED, TBF, FIFO, PRIO, ETS, flow block, and matchall qevents, so API drift in those structures should fail compilation quickly.

Functional test signals include successful `tc qdisc ... offload` flows for:

- RED replace/destroy/stats/xstats/graft, including min/max validation, ECN and WRED programming, and overlimit accounting.
- TBF replace/destroy/stats/graft, including rejection of unsupported rates and non-power-of-two burst sizes.
- PRIO and ETS replace/destroy/stats/graft, including `nbands <= IEEE_8021QAZ_MAX_TCS`, priority-to-tclass mapping, strict versus weighted ETS behavior, and invisible FIFO ordering.
- FIFO replace/destroy/stats, especially invisible FIFO notifications that precede classful qdisc setup.

Negative tests should cover unsupported topologies rejected by `mlxsw_sp_qdisc_tree_validate()`, mismatched grafts rejected by `mlxsw_sp_qdisc_graft()`, missing offloaded qdiscs for qevent binding, unsupported qevent actions, nonzero matchall chains, non-`ETH_P_ALL` protocols, multiple matchall filters, and hardware-stats-enabled qevent actions.

Runtime health signals are absence of WARNs in qdisc class lookup/graft paths, balanced SPAN agent/analyzed-port get/put sequences on qevent bind failures, no leaks of qdisc child arrays or ETS metadata across replace/destroy cycles, and TC-visible stats that advance by deltas rather than resetting or double-counting after qdisc changes.
