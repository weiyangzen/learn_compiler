# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/nic0_qpc0_regs.h

## Purpose
This header provides the register map for the `NIC0_QPC0` block, identified as `NIC_QPC`. The naming suggests it manages queue-pair context storage, gateway access to that state, error FIFOs, congestion-control tables, and doorbell FIFO overrides for NIC transport functionality.

## Important APIs/Data Structures
Key families include `REQ_*` and `RES_*` registers for request/response QPC cache invalidation and base-address programming; `ERR_FIFO_*` for error FIFO indices, masking, credit, configuration, and backing memory; `GW_*` arrays for gateway data and masks; `CC_*` arrays for congestion-control parameters such as timeout, rollback, max/min window size, linear/log alpha tables, thresholds, and window increment curves; and `DB_FIFO_*` registers for per-entry user overrides and FIFO configuration.

## Control Flow
The implied lifecycle is: provision request/response QPC backing memory, invalidate caches when reloading contexts, configure error FIFO routing, then use the gateway interface to inspect or modify QP state. Congestion-control programming is table driven: software loads alpha and threshold arrays, enables window increment behavior, and then lets the NIC datapath consume those settings. Doorbell FIFO override registers appear to tune how doorbell-originated transactions are tagged.

## Dependencies
This file sits in the NIC register family alongside queue-manager and UMR headers. It likely works with NIC firmware, transport code, and host queue setup logic, but the dependencies visible here are only sibling MMIO headers and the Gaudi2 include umbrella.

## Integration Points
Transport bring-up, QP state recovery, congestion-control tuning, gateway-based debug, and doorbell-path policy all integrate through this block. The `GW_BUSY`/`GW_CTRL` interface is an obvious handshake point for software tools that need serialized access to QPC state.

## Risks
This register map mixes tables, FIFOs, caches, and gateway state, so ordering mistakes are easy. Reprogramming QPC base addresses or invalidating caches while active traffic exists can corrupt live state. The wide `CC_*` tables are also error-prone because a single bad index can distort NIC congestion behavior in ways that are hard to attribute later.

## Test/Build Signals
Compile-time testing is limited to successful inclusion. Runtime confidence would come from successful cache invalidate/status transitions, stable gateway handshakes, sane error FIFO indices, and predictable congestion-control behavior when `CC_*` tables are programmed.
