# Research: sources/linux/sound/firewire/dice/dice-transaction.c

## Purpose
This file implements DICE register transactions, notification ownership, clock/rate reads, global enable control, and bus-reset reinitialization.

## Important APIs/Data Structures
`get_subaddr()` maps logical DICE sections to FireWire addresses. Public read/write helpers choose quadlet or block transactions. `dice_notification()` handles device writes to the host notification address. `register_notification_address()` claims `GLOBAL_OWNER` by compare-swap.

## Control Flow
Initialization reads section offsets, validates minimum sizes and major version, installs a host address handler, and registers that address in the device owner register. Notifications OR event bits under a spinlock, complete clock-accepted waits, and wake hwdep readers. Destroy unregisters ownership and removes the handler. Reinit reclaims ownership after bus reset.

## Dependencies
The file depends on DICE interface constants, FireWire transactions/address handlers, completions, spinlocks, and ALSA FireWire helper transactions.

## Integration Points
`dice.c` initializes this before format detection. `dice-stream.c` uses clock/rate/enable helpers. `dice-hwdep.c` exposes accumulated notification bits to user space.

## Risks
Ownership registration can fail if another host owns the device. Bus reset clears the owner register, so reinit is mandatory. Clock selection relies on notification completion but includes timeout handling.

## Test/Build Signals
Runtime signals include successful owner compare-swap, notification handler registration, clock accepted completion during rate changes, and re-registration after bus reset.
