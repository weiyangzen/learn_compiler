# Research: sources/linux/net/nfc/digital_core.c

## Purpose
`digital_core.c` implements the core NFC Digital stack glue: command queueing, CRC primitives, polling scheduler, NFC core operation callbacks, protocol activation/deactivation, data exchange dispatch, and digital device allocation/registration.

## Important APIs/data structures
- `struct digital_cmd` represents one queued asynchronous command with type, request/response skb, timeout, MDAA parameters, completion callback, and context.
- `digital_skb_alloc()`, `digital_skb_add_crc()`, and `digital_skb_check_crc()` provide buffer and CRC primitives shared by digital technology and DEP code.
- `digital_send_cmd()` queues command work; `digital_wq_cmd()` dispatches to driver ops; `digital_wq_cmd_complete()` invokes completion callbacks and advances the queue.
- `digital_poll_next_tech()`, `digital_wq_poll()`, and `digital_add_poll_tech()` implement randomized polling among configured technologies.
- `digital_target_found()` configures framing/CRC callbacks and reports a single target to the NFC core.
- `nfc_digital_allocate_device()`, `nfc_digital_register_device()`, `nfc_digital_unregister_device()`, and `nfc_digital_free_device()` are exported digital-stack lifecycle helpers.

## Control flow
Digital device allocation validates required low-level ops, initializes command and poll locks/work items, maps supported protocols to NFC core protocols, adds digital header/CRC headroom, allocates an NFC core device, and stores the digital device as driver data.

Polling starts from the NFC core `start_poll` op. Matching initiator and target-mode protocols are translated into poll technology entries, and delayed work invokes each technology-specific poll/listen function. Failed poll attempts call `digital_poll_next_tech()` until a target is found or polling is stopped. Target discovery selects RF framing and CRC handlers, configures hardware, suppresses further polling, and calls `nfc_targets_found()`.

Data exchange enters through `digital_in_send()` or target-mode `digital_tg_send()`. Non-DEP initiator sends may add ISO-DEP headers and CRC, queue a command, and complete through `digital_in_send_complete()`, which validates CRC/SOD and calls the upper callback. NFC-DEP requests are delegated to `digital_dep.c`.

## Dependencies
This file depends on the NFC core APIs from `core.c`, private digital declarations in `digital.h`, low-level `struct nfc_digital_ops` driver callbacks, workqueues, mutexes, skb utilities, randomness, and CRC helpers.

## Integration points
It exposes the digital stack as an `nfc_ops` provider to the NFC core. It delegates technology-specific discovery to `digital_technology.c` and NFC-DEP activation/exchange to `digital_dep.c`. Hardware drivers call the exported allocation/register helpers to plug into NFC Digital.

## Risks
The command queue permits one pending command and relies on workqueue ordering and driver callbacks to advance; missing callbacks can stall later commands. Unregister must cancel poll and command work and call queued callbacks with `-ENODEV` so owners can free resources. Poll state, current protocol, and CRC handler pointers must be kept coherent when targets are found, activated, deactivated, or link-down occurs.

## Test/build signals
Runtime signals include command queue serialization, driver op dispatch for initiator and target commands, CRC add/check success, polling across requested technologies, stop-poll aborting commands, target discovery reporting exactly one target, data exchange callback completion, and unregister draining queued commands. Build signals include exported digital symbols resolving for NFC digital drivers.
