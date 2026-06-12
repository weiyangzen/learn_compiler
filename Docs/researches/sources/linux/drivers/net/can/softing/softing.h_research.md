# Research: sources/linux/drivers/net/can/softing/softing.h

## Purpose
This header defines the common state, function contracts, and DPRAM protocol constants for the Softing CAN driver.

## Important APIs/data structures
`struct softing_priv` is per-netdevice state with embedded `can_priv`, card pointer, TX echo ring counters, bittiming constants, bus index, output control, and chip id. `struct softing` is card-wide state: platform data, two netdevices, locks, timestamp reference, firmware status, IRQ counters, TX state, DPRAM mapping, physical resource size, and firmware-reported IDs. It declares firmware, power, IRQ, start/stop, timestamp, and RX delivery helpers.

## Control flow
The header itself has no executable flow, but it defines the shared protocol between `softing_main.c` and `softing_fw.c`. Main code initializes a card and netdevices, while firmware code boots the card and programs it through DPRAM function commands using the offsets and command constants defined here.

## Dependencies
It depends on Linux atomic/netdevice/ktime/mutex/spinlock and SocketCAN headers, plus `softing_platform.h` for platform data. The DPRAM offsets are hardware/firmware ABI constants.

## Integration points
All Softing source files use this header to share card state and the DPRAM ABI. Bus-specific wrappers pass `struct softing_platform_data` to the platform driver, which then fills `struct softing`.

## Risks
The DPRAM constants are a firmware ABI; changing offsets, queue counts, or command bits would break hardware communication. `card->net` is fixed at two entries, so platform data with more buses is rejected by probe. Locking comments matter: IRQ enable is documented as called with `fw.lock` held.

## Test/build signals
Compilation across `softing_main.o` and `softing_fw.o` validates the declarations. Runtime signals include successful firmware boot, correct ID fields, queue pointer movement, timestamp conversion, and netdev RX/TX on each bus.
