# Research: sources/linux/include/linux/can/rx-offload.h

## Purpose
Declares the CAN RX offload helper used by drivers to defer and order received frames from mailboxes or FIFOs through NAPI queues.

## Important APIs/Data Structures
`struct can_rx_offload` stores the netdevice, mailbox read callback, SKB queues, queue length limit, mailbox range, NAPI state, and direction flag. APIs add timestamp/FIFO/manual offload modes, queue SKBs, handle IRQ completion, retrieve echo SKBs, delete offload state, and enable/disable NAPI.

## Control Flow
Drivers initialize an offload mode, queue frames from IRQ or threaded contexts, finish IRQ processing to schedule NAPI, and let NAPI drain queues in timestamp or FIFO order.

## Dependencies
Includes netdevice and CAN headers.

## Integration Points
Used by CAN controller drivers with hardware receive mailboxes or FIFOs that need common NAPI-based delivery.

## Risks
Queue limit and timestamp ordering must match hardware behavior. Disabling only calls `napi_disable()`, so teardown must also call deletion helpers as appropriate.

## Test/Build Signals
Tests should cover IRQ queuing, FIFO and timestamp ordering, echo SKB accounting, queue overflow, NAPI enable/disable, and driver removal.
