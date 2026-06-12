# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.h

## Purpose
This header defines constants, state containers, and public entry points for cxgb4 TC MQPRIO offload.

## Important APIs/Data Structures
- `CXGB4_EOSW_TXQ_DEFAULT_DESC_NUM`, `CXGB4_EOHW_TXQ_DEFAULT_DESC_NUM`, RXQ/FLQ defaults, and interrupt moderation constants size ETHOFLD resources.
- `CXGB4_FLOWC_WAIT_TIMEOUT` controls flowc bind/unbind completion waits.
- `enum cxgb4_mqprio_state` tracks disabled versus active state.
- `struct cxgb4_tc_port_mqprio` stores saved MQPRIO options, software ETHOFLD TX queue array, TC-to-hardware-class map, and state for one port.
- `struct cxgb4_tc_mqprio` stores adapter-wide resource refcount, mutex, and per-port array.
- Prototypes expose setup, shutdown stop, init, and cleanup.

## Control Flow
The header has no direct control flow. Its structures are allocated at adapter TC initialization, populated by `cxgb4_setup_tc_mqprio()`, and released during clear, stop, or cleanup.

## Dependencies
It includes `<net/pkt_sched.h>` for `tc_mqprio_qopt_offload` and TC queue constants. It expects driver SGE queue types, `struct adapter`, and `struct net_device` from cxgb4 headers included by users.

## Integration Points
`cxgb4_tc_mqprio.c` consumes all state defined here. The adapter stores a pointer to `struct cxgb4_tc_mqprio`, and netdev TC setup calls `cxgb4_setup_tc_mqprio()`. Shutdown code can call `cxgb4_mqprio_stop_offload()` before queue resources disappear.

## Risks
The `tc_hwtc_map` array is sized by `TC_QOPT_MAX_QUEUE`; validation must ensure TC indices never exceed it. Descriptor defaults directly affect memory use and queue behavior. The shared refcount protects adapter-wide ETHOFLD queues, so every allocation path must have a matching free path.

## Test/Build Signals
Compilation validates availability of packet scheduler types and SGE queue forward declarations through includers. Runtime signals include initialized per-port `eosw_txq` arrays, correct active/disabled state transitions, and cleanup freeing all arrays without touching uninitialized resources.
