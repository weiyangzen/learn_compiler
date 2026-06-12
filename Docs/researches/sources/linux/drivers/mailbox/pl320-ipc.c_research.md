# Research: sources/linux/drivers/mailbox/pl320-ipc.c

## Purpose
`pl320-ipc.c` implements legacy ARM PL320 IPC support as exported blocking transmit and notifier APIs rather than the generic mailbox controller framework. It configures one TX mailbox and one RX mailbox between A9 and M3 endpoints.

## Important APIs/data structures
Global state includes `ipc_base`, `ipc_irq`, `ipc_m1_lock`, `ipc_completion`, and an atomic notifier head. Exported APIs are `pl320_ipc_transmit()`, `pl320_ipc_register_notifier()`, and `pl320_ipc_unregister_notifier()`. Internal helpers `__ipc_send()` and `__ipc_rcv()` write/read seven data registers.

## Control flow
The AMBA probe maps the PL320 resource, clears the TX send register, requests the IRQ, and initializes TX and RX mailbox source/destination/mask registers. `pl320_ipc_transmit()` serializes callers with a mutex, sends seven words on the TX mailbox, waits up to one second for completion from the IRQ handler, then reads the reply and returns `data[1]`. The IRQ handler completes TX when the TX mailbox bit is set. For RX, it reads seven words, calls the atomic notifier chain with `data[0]` as action and `data + 1` as payload, and writes an acknowledgment value.

## Dependencies
The file depends on AMBA bus probing, raw MMIO access, IRQ handling, completions, mutexes, and atomic notifier chains. It exports symbols for non-mailbox-framework clients.

## Integration points
Clients call the exported PL320 APIs directly. The driver is registered via `subsys_initcall()` with AMBA ID `0x00041320`.

## Risks
The blocking transmit API is explicitly not usable from interrupt context. The implementation uses global singleton state, so it does not support multiple PL320 instances. There is no remove path in this file. Payloads are fixed to seven `u32` words.

## Test/build signals
Signals include AMBA ID match, successful ioremap and IRQ request, TX completion before one second, notifier callbacks for RX messages, and correct source/destination register setup for A9/M3 endpoints.
