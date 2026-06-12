# Research: sources/linux/sound/firewire/motu/motu-transaction.c

## Purpose
This file centralizes MOTU asynchronous FireWire register transactions and registers a host-side address handler for device notifications.

## Important APIs/Data Structures
It exports `snd_motu_transaction_read()`, `snd_motu_transaction_write()`, `snd_motu_transaction_register()`, `snd_motu_transaction_reregister()`, and `snd_motu_transaction_unregister()`. It uses `struct fw_address_handler` embedded in `struct snd_motu`, `motu->msg`, and `motu->hwdep_wait`.

## Control Flow
Read/write helpers validate size alignment to quadlets, choose quadlet or block transaction tcodes, and access `SND_MOTU_ADDR_BASE + offset`. Registration installs a four-byte address handler in a high-memory FireWire region, then writes that handler address into MOTU async-address registers. The handler accepts only write-quadlet requests at the registered offset, stores the big-endian message into `motu->msg` under spinlock, responds to the FireWire request, and wakes waiters. Unregistration removes the handler and writes zeroes to the device address registers.

## Dependencies
The file depends on Linux FireWire core address handlers, ALSA FireWire transaction helper `snd_fw_transaction()`, endian conversion helpers, and synchronization primitives from `motu.h`.

## Integration Points
Protocol files use the read/write wrappers for device registers. `motu.c` registers/unregisters the notification path during card lifetime and reregisters it after bus updates. `motu-protocol-v3.c` waits on `motu->msg` for clock-change completion.

## Risks
Unexpected transaction sizes are rejected, but callers must still supply valid buffers and offsets. Notification handling stores only the latest message, so rapid notifications can coalesce. Unregistration writes are best-effort and ignore errors.

## Test/Build Signals
There are no unit tests. Build coverage is through the MOTU module. Runtime signals include successful proc/PCM register access, v3 clock-change notification wakeups, and async address restoration after FireWire bus reset.
