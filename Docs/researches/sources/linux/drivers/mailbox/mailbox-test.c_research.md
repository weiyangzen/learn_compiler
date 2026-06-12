# Research: sources/linux/drivers/mailbox/mailbox-test.c

## Purpose
`mailbox-test.c` is a generic mailbox client and debugfs test facility. It lets developers send messages through named `tx` and `rx` mailbox channels, optionally stage payloads through MMIO windows, and read received data as a formatted hexdump from debugfs.

## Important APIs/data structures
`struct mbox_test_device` stores the device, optional TX/RX MMIO mappings, requested mailbox channels, transmit signal/message buffers, RX buffer, waitqueue, async notification state, locks, and debugfs root. It creates `message` and `signal` debugfs files. The mailbox client callbacks are `mbox_test_receive_message`, `mbox_test_prepare_message`, and `mbox_test_message_sent`.

## Control flow
Probe allocates state, maps optional first and second memory resources, requests `tx` and `rx` channels by mailbox name, allocates an RX buffer when needed, and creates debugfs files. Writing `signal` stores a short signal payload. Writing `message` copies a user buffer, optionally writes the real message through TX MMIO in `tx_prepare`, and sends either the signal or message with `mbox_send_message()`. The client is blocking with a 500 ms timeout. RX callback copies from RX MMIO if present or from the callback message pointer, marks data ready, wakes readers, and sends SIGIO. Reading `message` blocks unless data is ready, then returns a fixed hexdump and clears the buffer.

## Dependencies
The file depends on debugfs, userspace copy helpers, waitqueues, fasync, spinlocks/mutexes, optional MMIO resources, and the mailbox client API. It is DT matched with compatible `mailbox-test`.

## Integration points
It uses `mbox_request_channel_byname()` for `tx` and `rx`, `mbox_send_message()` for TX, and `mbox_free_channel()` on failure or removal. It is useful with any mailbox controller that exposes compatible channels and optional shared memory resources.

## Risks
The read path always formats `MBOX_MAX_MSG_LEN` bytes, even when the actual payload is shorter. Test messages are copied into fixed-size buffers and sent as pointers that must remain valid until completion; the driver relies on blocking sends to make later frees safe. The plain `devm_ioremap()` fallback after `-EBUSY` is explicitly a workaround and may bypass resource exclusivity expectations.

## Test/build signals
Build should include debugfs and mailbox client support. Runtime signals are creation of `/sys/kernel/debug/<dev>/message` and `signal`, successful channel request logs, hexdump output after RX, `poll()` or SIGIO notification, and warning-free teardown that frees both channels.
