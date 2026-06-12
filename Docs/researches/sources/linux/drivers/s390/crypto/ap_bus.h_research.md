# Research: sources/linux/drivers/s390/crypto/ap_bus.h

## Purpose
`ap_bus.h` is the shared contract for the s390 Adjunct Processor bus. It defines AP limits, response codes, device types, queue state machines, AP driver/device/card/queue/message structures, permissions, and exported AP bus helper APIs.

## Important APIs/Data Structures
Core structures include `struct ap_driver`, `struct ap_device`, `struct ap_card`, `struct ap_queue`, `struct ap_message`, `struct ap_response_type`, and `struct ap_perms`. It declares queue APIs such as `ap_queue_message()`, `ap_cancel_message()`, `ap_flush_queue()`, `ap_queue_usable()`, and lifecycle helpers for cards and queues. It also declares AP mask ownership helpers and configuration-domain tests.

## Control Flow
Drivers register an `ap_driver` with IDs and optional callbacks. The AP bus creates card and queue devices, probes matching drivers, and drivers submit `ap_message` objects to queue state machines. Queue polling or interrupts drive `ap_sm_event()` and `ap_sm_event_loop()`.

## Dependencies
The header depends on Linux device, hash table, and type definitions, plus s390 ISC and AP instruction definitions from `asm/ap.h`.

## Integration Points
`ap_bus.c` owns bus registration and scanning, `ap_card.c` and `ap_queue.c` instantiate device types, zcrypt drivers consume AP queues, and pkey CCA uses AP device IDs when modular.

## Risks
State enum values and response-code constants are shared across AP bus logic and drivers. `ap_message.receive` is called from tasklet context, so consumers must obey atomic-context constraints.

## Test/Build Signals
Build signals include all AP/zcrypt/pkey users compiling against the shared structs. Runtime signals include AP card/queue devices appearing with correct types, messages completing through callbacks, and mask ownership helpers returning consistent reservations.
