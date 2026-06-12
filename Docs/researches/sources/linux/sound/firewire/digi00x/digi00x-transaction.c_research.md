# Research: sources/linux/sound/firewire/digi00x/digi00x-transaction.c

## Purpose

Registers a local FireWire address window for asynchronous Digi00x messages and publishes the host address back to the device.

## Important APIs and Data Structures

Key APIs are `snd_dg00x_transaction_register()`, `snd_dg00x_transaction_reregister()`, and `snd_dg00x_transaction_unregister()`. The `fw_address_handler` in `struct snd_dg00x` receives quadlet writes, and `dg00x->msg` stores the last unknown message for hwdep consumers.

## Control Flow

Registration installs a four-byte address handler in the Digi00x response region, then writes the node ID and handler offset to `DG00X_OFFSET_MESSAGE_ADDR`. Incoming requests are acknowledged, matched against the handler offset, copied under spinlock, and wake `hwdep_wait`.

## Dependencies

Depends on FireWire core address handlers, `snd_fw_transaction()`, Digi00x register offsets, and ALSA FireWire event consumers in other Digi00x files.

## Integration Points

Integrates bus-reset handling through `snd_dg00x_transaction_reregister()` from the driver's update callback, since node IDs and generations can change.

## Risks

The message is named unknown, so semantic decoding is absent. Reregistration failures can leave the device unaware of the host listener. The callback stores only one 32-bit message, so bursts can overwrite previous values before userspace reads them.

## Test and Build Signals

Signals include successful address-handler allocation, successful reregister after bus reset, hwdep wakeups on device messages, and clean handler removal during card free.
