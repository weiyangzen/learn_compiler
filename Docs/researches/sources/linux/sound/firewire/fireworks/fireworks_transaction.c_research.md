# Research: sources/linux/sound/firewire/fireworks/fireworks_transaction.c

## Purpose

Implements Fireworks EFW command/response transport over FireWire asynchronous transactions, including kernel transaction wait queues and userspace response buffering.

## Important APIs and Data Structures

Exports `snd_efw_transaction_cmd()`, `snd_efw_transaction_run()`, register/unregister, bus-reset notification, and instance add/remove. Internal state includes global instance slots, pending `transaction_queue` list, and a response address handler for `MEMORY_SPACE_EFW_RESPONSE`.

## Control Flow

Kernel transactions add a queue entry keyed by expected response sequence, send the command, wait for completion/bus reset/timeout, retry as needed, and remove the entry. Incoming responses validate address/length, dispatch high sequence numbers to kernel waiters, and dispatch user sequence responses to the matched device's ring buffer.

## Dependencies

Depends on `snd_fw_transaction()`, FireWire core address handlers, `struct snd_efw_transaction`, per-device response buffers, and FireWire card/generation/node matching.

## Integration Points

Used by `fireworks_command.c` for synchronous kernel commands and by `fireworks_hwdep.c` for userspace command/response pass-through.

## Risks

Global instance matching by card/generation/node ID must stay synchronized with bus resets. Response ring capacity can reject responses with conflict rcode. Pending transactions must be empty on module unload.

## Test and Build Signals

Signals include response handler registration, successful kernel command completion, timeout diagnostics, bus-reset retry wakeups, user response queue delivery, and clean unregister warnings absent.
