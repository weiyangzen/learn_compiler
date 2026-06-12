# Research: sources/linux/drivers/pcmcia/o2micro.h

## Purpose
This header defines O2Micro-specific PCI configuration and ExCA register constants and includes helper routines for yenta_socket O2Micro bridge tuning. It centralizes the read-prefetch/write-burst override and restore behavior for O2 bridge variants.

## Important APIs/data structures
- Register constants include PCI config registers `O2_MUX_CONTROL`, `O2_RESERVED1`, and `O2_RESERVED2`, plus ExCA mode registers `O2_MODE_A` through `O2_MODE_E`.
- Bit fields cover mux routing, socket activity, voltage selection, suspend/quiet modes, DMA request routing, FIFO features, IRQ modes, and speedup flags.
- `o2micro_override(struct yenta_socket *socket)` applies speedup policy.
- `o2micro_restore_state(struct yenta_socket *socket)` reapplies the override after restore.

## Control flow
`o2micro_override()` only changes function 0. It reads the two reserved speedup registers, chooses a default policy based on device ID, lets the `o2_speedup` parameter force on/off/default, logs the decision, and sets or clears read-prefetch/write-burst bits in both possible reserved registers. `o2micro_restore_state()` calls the override again because the current override only manages the speedup state.

## Dependencies
The helper assumes the including file defines `struct yenta_socket`, `config_readb()`, `config_writeb()`, `o2_speedup`, PCI device IDs, and logging context. It depends on PCI device function and device ID fields.

## Integration points
This header is meant for yenta_socket bridge code. It is a chip-specific extension layered on top of generic yenta/ExCA handling and affects CardBus performance and compatibility on O2Micro controllers.

## Risks
The speedup feature can improve performance but is disabled by default for older bridges due to known compatibility problems. The user parameter parsing accepts only `on`, `off`, and `default`; unknown values warn and use default. Writing both `0x94` and `0xD4` is intentional for O2 variants but remains hardware-specific.

## Test/build signals
Build signals come from yenta_socket compilation with O2Micro support. Runtime signals include log messages indicating speedup enabled or disabled, stable CardBus behavior on older O2 bridges, and restored speedup bits after resume.
