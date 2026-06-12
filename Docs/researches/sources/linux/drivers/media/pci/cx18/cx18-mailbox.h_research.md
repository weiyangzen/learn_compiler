# Research: sources/linux/drivers/media/pci/cx18/cx18-mailbox.h

## Purpose
This header defines mailbox data structures, processor IDs, argument limits, and public mailbox/API entry points for host-to-firmware and firmware-to-host communication.

## Important APIs/Data Structures
Constants include `MAX_MB_ARGUMENTS`, `CX2341X_MBOX_MAX_DATA`, reserved handles, and processor IDs `APU`, `CPU`, `EPU`, and `HPU`. `struct cx18_mdl_ack` describes firmware-completed MDLs. `struct cx18_mailbox` mirrors SCB mailbox layout with request/ack/cmd/args/error fields. Public functions include `cx18_api()`, `cx18_vapi_result()`, `cx18_vapi()`, `cx18_api_func()`, `cx18_api_epu_cmd_irq()`, and `cx18_in_work_handler()`.

## Control Flow
The header has no direct flow. Its structures dictate how mailbox implementation reads/writes shared memory, and the declared functions are invoked by firmware init, stream control, interrupt handling, and cx2341x control adaptation.

## Dependencies
It uses Linux integer types and workqueue types through including contexts, and forward-declares `struct cx18` and `struct cx18_stream`.

## Integration Points
`cx18-driver.h` includes this header because stream/work-order structures embed mailbox-related types. `cx18-mailbox.c` implements the declared API. `cx18-irq.c` calls the IRQ entry point when SW1 command bits arrive.

## Risks
The mailbox struct layout is firmware ABI and must match the SCB exactly. Changing field order, sizes, or argument limits would break firmware communication. `CX2341X_MBOX_MAX_DATA` compatibility is important for cx2341x control callbacks.

## Test/Build Signals
Build validates struct visibility across driver files. Runtime validation is mailbox command success, correct DMA ack parsing, and stable request/ack sequencing.
