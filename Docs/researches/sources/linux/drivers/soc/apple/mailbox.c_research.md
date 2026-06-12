# Research: sources/linux/drivers/soc/apple/mailbox.c

## Purpose
Implements Apple SoC mailbox hardware support for ASC/T8015/M3 variants. It moves 96-bit messages between the application processor and coprocessors over A2I/I2A FIFOs.

## Important APIs/data structures
Exports `apple_mbox_send()`, `apple_mbox_poll()`, `apple_mbox_start()`, `apple_mbox_stop()`, `apple_mbox_get()`, and `apple_mbox_get_byname()`. `struct apple_mbox_hw` captures per-variant register offsets, FIFO status bits, and optional mailbox-level IRQ controls. `struct apple_mbox` stores callbacks, locks, IRQs, completion, and runtime PM state.

## Control flow
Probe maps registers, obtains named IRQs, initializes locks/completion, requests disabled IRQs, enables runtime PM, and stores driver data. Start resumes the device, enables mailbox-level interrupts when present, enables receive IRQ, and marks active. Send serializes on `tx_lock`, waits or polls until A2I is not full, writes `msg0` and endpoint/message bits, and returns. Receive IRQ drains I2A messages under `rx_lock` and calls the registered RX callback. Stop disables receive IRQ and autosuspends.

## Dependencies
Depends on platform/OF APIs, runtime PM, IRQ handling, MMIO accessors, spinlocks, completions, and the local `mailbox.h` contract.

## Integration points
RTKit and other Apple coprocessor clients obtain a mailbox through DT `mboxes` phandles or `mbox-names`, install an RX callback, and use send/poll/start/stop APIs. The driver binds to `apple,asc-mailbox-v4`, `apple,t8015-asc-mailbox`, and `apple,m3-mailbox-v2`.

## Risks
The `struct apple_mbox` has one callback/cookie pair, so sharing one mailbox among multiple independent clients would conflict. Non-atomic send sleeps with a timeout and can return `-ETIMEDOUT`; atomic send busy-polls. Interrupt level semantics require careful ack ordering on M3 hardware.

## Test/build signals
Build requires Apple mailbox config and PM support. Runtime signals include successful phandle lookup, IRQ delivery, RTKit boot messages, and mailbox timeout/error behavior under FIFO-full tests.
