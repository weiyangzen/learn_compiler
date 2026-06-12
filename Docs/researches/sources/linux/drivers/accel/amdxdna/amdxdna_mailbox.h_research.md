# Research: sources/linux/drivers/accel/amdxdna/amdxdna_mailbox.h

## Purpose
- Declares the mailbox transport resource structures and channel API used by AMD XDNA firmware messaging.

## Important APIs/Data Structures
- Message contracts: `struct xdna_mailbox_msg`, `struct xdna_mailbox_res`, `struct xdna_mailbox_chann_res`.
- Lifecycle APIs: `xdnam_mailbox_create()`, `xdna_mailbox_alloc_channel()`, `xdna_mailbox_start_channel()`, `xdna_mailbox_stop_channel()`, `xdna_mailbox_free_channel()`.
- TX API: `xdna_mailbox_send_msg()`.

## Control Flow
- The header provides the resource and callback contract only; callers populate `xdna_mailbox_res` with BAR and ring-buffer bases, then per-channel code fills `xdna_mailbox_chann_res` with firmware-provided head or tail registers and ring-buffer offsets.

## Dependencies
- Consumed by `amdxdna_mailbox.c`, `amdxdna_mailbox_helper.c`, `aie2_pci.c`, and the AIE2 messaging layer.

## Integration Points
- Bridges the firmware-discovered mailbox layout in SRAM to the generic transport implementation.
- The callback signature lets higher layers implement either asynchronous notifications or synchronous wait wrappers.

## Risks
- Resource fields are raw MMIO offsets and buffer sizes; callers must supply coherent values or the transport will corrupt memory.
- Callback-based completion means ownership and lifetime of `handle` data must remain valid across IRQ completion.

## Test/Build Signals
- Build signals: consistent use of the resource structs and send API across mailbox callers.
- Runtime signals: correct channel startup with valid ring-buffer sizes and stable response callbacks.
