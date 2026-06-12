# Research: sources/linux/drivers/pcmcia/bcm63xx_pcmcia.h

## Purpose
This header defines the private state and constants for the BCM63xx PCMCIA socket driver. It is intentionally local to the driver and describes card-type bits, polling cadence, and the per-socket data layout used by `bcm63xx_pcmcia.c`.

## Important APIs/data structures
- `BCM63XX_PCMCIA_POLL_RATE` sets the status polling interval to 500 ms.
- The `CARD_*` enum models detected card bus type and voltage support: CardBus, PCCard, 5 V, 3.3 V, X.V, and Y.V.
- `struct bcm63xx_pcmcia_socket` embeds `struct pcmcia_socket` and tracks platform data, spinlock, MMIO resources, mapped register bases, card-detection state, last status, requested socket state, timer, and static attribute/common/I/O resources.

## Control flow
The header has no executable flow. The C file initializes `struct bcm63xx_pcmcia_socket` during probe, mutates `card_detected`, `card_type`, `old_status`, and `requested_state` from status and set-socket callbacks, and uses the resource pointers to program static maps.

## Dependencies
It includes Linux types, timers, PCMCIA socket-service definitions, and BCM63xx platform-data definitions from `bcm63xx_dev_pcmcia.h`.

## Integration points
The structure bridges platform-resource discovery and the PCMCIA core socket object. `socket.driver_data` points back to this object in the driver, allowing PCMCIA callbacks to recover hardware-specific state.

## Risks
Because this is private shared state, field consistency depends on locking discipline in the C file. Register access and status polling are protected by `lock`; resource lifetime is handled in probe/remove. `io_res` is present but not used in the listed implementation, which may indicate historical or future extension state.

## Test/build signals
This header is built when `bcm63xx_pcmcia.c` is compiled. Compile-time signals include availability of `struct bcm63xx_pcmcia_platform_data`, `struct pcmcia_socket`, and timer types. Runtime behavior is validated through the C file's socket registration and card-detection paths.
