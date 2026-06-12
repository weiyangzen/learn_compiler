# Research: sources/linux/drivers/infiniband/hw/hfi1/mad.c

## Purpose
`mad.c` is the HFI1 management datagram implementation for InfiniBand and Omni-Path management traffic. It processes SMA and PMA MADs, generates traps, validates management keys and P_Keys, exposes and updates port state/configuration, reports and clears counters, handles congestion-control management attributes, and returns the correct MAD result flags and response lengths to the RDMA MAD core.

## Important APIs and Data Structures
- `hfi1_process_mad()` is the main RDMA MAD callback. It dispatches by base version to OPA or IB handlers.
- `process_subn_opa()`, `subn_get_opa_sma()`, and `subn_set_opa_sma()` implement OPA subnet-management GET/SET dispatch.
- `process_perf_opa()` implements OPA PMA GET/SET dispatch for class port info, port status, data counters, error counters, error info, and counter clearing.
- `process_subn()` and `process_perf()` provide narrower IB management support.
- `struct trap_node` stores queued notice/trap data, TID, retry count, in-use state, and trap repress state.
- `struct cc_state` is the RCU-protected active congestion-control snapshot combining the CCT table and per-SL congestion settings.
- Helpers such as `tx_link_width()`, `get_xmit_wait_counters()`, `clear_linkup_counters()`, and `read_ltp_rtt()` are exported or used by other HFI1 paths.

## Control Flow
- OPA MAD processing sets a default limited-management P_Key response index, classifies subnet versus performance management classes, performs local MAD and P_Key validation, then calls the appropriate processor.
- Subnet OPA GET copies the incoming MAD to the output, clears response data for ordinary attributes, validates class version and M_Key, and dispatches attributes such as node description, node info, port info, P_Key table, SL/SC/VL maps, port state info, buffer control, cable info, VL arbitration, congestion info/settings/log/CCT, LED info, and aggregate requests.
- Subnet OPA SET dispatches writable attributes such as port info, P_Key table, SL/SC/VL maps, port state info, buffer control, VL arbitration, congestion settings/CCT, and LED state.
- Aggregate GET/SET walks multiple embedded `opa_aggregate` records, calls the normal per-attribute handlers, updates response length, and marks aggregate segment errors.
- Performance OPA GET reads hardware/software counters and error information into OPA PMA response structures; SET clears selected counters or error-info status bits.
- Trap generation allocates `trap_node` records, queues them on per-type trap lists, sends through QP0 address handles, retries via `hfi1_handle_trap_timer()`, and honors trap repress MADs.
- Congestion-control updates copy packet state into `ppd` shadow arrays under `cc_state_lock`, then publish a new RCU `cc_state`.

## Dependencies
- Includes RDMA OPA/IB management headers through `mad.h`, plus `hfi.h`, `trace.h`, and `qp.h`.
- Uses HFI1 port/device state, counters, link state helpers, LED helpers, P_Key helpers, RSM and VL mapping structures, and congestion-control state.
- Uses RDMA MAD result flags, AH modification/creation, send APIs, work completion metadata, and management class constants.
- Relies on endian conversion and packed OPA/IB wire structures from RDMA headers.

## Integration Points
- The RDMA MAD core calls `hfi1_process_mad()` and consumes its reply/failure/success flags, output MAD, response size, and output P_Key index.
- Link-state management in this file can call hardware transition helpers such as link disable/arm/active actions and updates port capability/state fields exposed to fabric managers.
- Trap functions are called by port event paths such as bad P_Key, capability mask change, system GUID change, node description change, and link events.
- Counter reads and clears integrate directly with HFI1 device and port counter registers; exported helper `clear_linkup_counters()` supports link-up state transitions.

## Risks
- This file performs many wire-format length and attribute-modifier checks; missing a size check can corrupt MAD responses or expose stale stack data.
- Management authorization is split across M_Key checks, local SMP checks, and PMA P_Key validation; regressions can either block legitimate fabric management or weaken management partition enforcement.
- Port-state SET handling touches link transition state and hardware actions, so invalid transitions must continue to be rejected.
- Counter conversion for transmit wait depends on previous sampled link width and per-VL state; clearing or sampling in the wrong order can report discontinuous values.
- RCU congestion state replacement must preserve readers and reject shutdown/null state without publishing partially initialized data.
- Trap list handling uses timers, retries, and repress state under locks; lifetime mistakes can double free or leak trap nodes.

## Test and Build Signals
- Build signals include RDMA OPA structure compatibility, management constants, HFI1 counter helper availability, and exported helper prototypes in `mad.h`.
- Runtime signals include successful `opaquery`/fabric-manager reads of PortInfo, P_Key table, SL/SC/VL tables, PMA counters, error info, congestion tables, and LED state.
- Negative tests should cover unsupported class versions, bad methods, invalid attribute modifiers, undersized aggregate segments, bad M_Key, invalid local SMP P_Key, and PMA management-partition failures.
- Stateful tests should include port state transitions, counter clear/read cycles, congestion setting/CCT updates with concurrent readers, and trap/repress retry behavior.
