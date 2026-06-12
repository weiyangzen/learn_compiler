# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/cxgb4_tc_mqprio.c

## Purpose
This file implements TC MQPRIO channel-mode hardware offload for cxgb4. It creates scheduler classes for traffic classes, allocates Ethernet offload queues, maps netdev traffic classes to those queues, and binds offload flow contexts to hardware scheduler classes.

## Important APIs/Data Structures
- `cxgb4_setup_tc_mqprio()` is the main setup/clear entry point.
- `cxgb4_mqprio_validate()` enforces full TC hardware offload, channel mode, bandwidth-rate shaper, non-overlapping queue ranges, queue resource bounds, and link-rate bounds.
- `cxgb4_mqprio_alloc_tc()` and `cxgb4_mqprio_free_tc()` manage scheduler classes for each TC.
- `cxgb4_mqprio_alloc_hw_resources()` and `cxgb4_mqprio_free_hw_resources()` manage adapter-wide ETHOFLD RX/TX queue structures and IRQs.
- `cxgb4_init_eosw_txq()` and `cxgb4_free_eosw_txq()` manage software ETHOFLD TX queues backed by EOTIDs.
- `cxgb4_mqprio_class_bind()` and `_unbind()` bind flowc entries to scheduler classes and wait for completions.

## Control Flow
Setup validates the request, locks `mqprio_mutex`, stops netdev TX/carrier if the device is running, disables any previous offload, and exits early for a clear request. For a new configuration it allocates scheduler classes, allocates shared ETHOFLD hardware queues, allocates EOTIDs and software TX queues for configured queue ranges, binds each flow context to the TC scheduler class, updates netdev TC queue mappings, expands real TX queue count, and marks the port active.

Disable resets netdev TC state and TX queue count, unbinds each configured flowc, frees EOTIDs and software queues, releases shared ETHOFLD resources by refcount, frees scheduler classes, clears saved options, and marks the port disabled.

## Dependencies
The implementation depends on `cxgb4.h`, `cxgb4_tc_mqprio.h`, and `sched.h`, plus netdev TC APIs, IRQ/MSI-X helpers, SGE queue allocation/free helpers, ETHOFLD handlers, and TID/EOTID management.

## Integration Points
It is called from cxgb4 TC setup for MQPRIO. It integrates with scheduler class management, SGE hardware queues, EOTID tables in `tid_info`, netdev queue mapping, and adapter shutdown via `cxgb4_mqprio_stop_offload()`/cleanup.

## Risks
The setup path temporarily stops a running interface and must restore carrier/TX queues on all exits. Partial allocation rollback spans scheduler classes, EOTIDs, queue descriptors, IRQs, and netdev TC state. Shared ETHOFLD resource refcounting must stay balanced across ports. Completion waits are skipped during shutdown only in unbind, so normal paths depend on interrupts.

## Test/Build Signals
Signals include validation rejects for unsupported modes/shapers and overlapping queues, successful configure/clear cycles while interface is up and down, correct `netdev_set_tc_queue()` mappings, balanced IRQ/MSI-X allocation, no EOTID leaks, and traffic respecting configured rates.
