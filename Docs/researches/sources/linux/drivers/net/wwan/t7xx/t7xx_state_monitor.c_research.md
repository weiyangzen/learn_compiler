# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_state_monitor.c

## Purpose
This file implements the t7xx modem finite-state monitor. It serializes FSM commands on a kthread, stores asynchronous events, broadcasts modem state to ports/notifiers, drives boot/start/stop/exception routines, and coordinates fastboot/LK stage handling.

## Important APIs/data structures
Public APIs include notifier register/unregister, `t7xx_fsm_broadcast_state`, command/event append and clear helpers, state getters, interrupt-to-FSM translation, reset, init, and uninit. Important structures come from the header: `struct t7xx_fsm_ctl`, `struct t7xx_fsm_command`, `struct t7xx_fsm_event`, and `struct t7xx_fsm_notifier`.

## Control flow
The FSM thread waits for commands and dispatches start, exception, pre-stop, and stop handlers. Start moves through pre-start, waits for device stage registers to report LK or Linux, configures early or normal ports, initializes CLDMA hardware, and waits for MD/AP handshakes. Ready state updates mode, notifies modem ops, ports, and registered notifiers. Exception state broadcasts exception, updates PCI PM, performs modem exception handshake, and waits for MD exception recovery events. Stop disables CLDMA, sends DRM disable, waits, then resets modem state unless in fastboot modes.

## Dependencies
It depends on kthreads, waitqueues, completions/refcounting, list/spinlock APIs, MMIO polling, MHCCIF, modem ops, PCI/PCIe MAC, CLDMA, port proxy, and register definitions.

## Integration points
MHCCIF interrupts enter through `t7xx_fsm_recv_md_intr`. Control messages append HS2 and exception events. Netdev and port proxy register for state notification. PCI reset/reprobe paths append stop/start commands.

## Risks
Command completion uses krefs and timeouts; leaks or premature frees would be severe. Event queue matching is order-sensitive during handshakes and exception handling. Device-stage polling can loop start commands through BROM stages. State broadcast order differs between general and ready broadcasts, which matters for ports that must send HS2 messages.

## Test/build signals
Signals include boot reaching `MD_STATE_READY`, notifiers firing in expected order, timeout handling for missing HS2, fastboot port creation during LK events, exception recovery events completing, and clean `kthread_stop`/queue flush on uninit.
