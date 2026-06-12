# Research: sources/linux/drivers/net/wireless/broadcom/b43/bus.h

## Purpose
This header defines the B43 common bus-device abstraction used to hide BCMA and SSB differences from the rest of the driver.

## Important APIs and Data Structures
`enum b43_bus_type` names the compiled-in bus types. `struct b43_bus_dev` stores the selected bus type, native BCMA or SSB device pointer, power/control/MMIO/block-I/O callbacks, flush behavior, Linux device pointers, IRQ, board/chip/core metadata, and SPROM pointer. Inline helpers identify whether the host is PCMCIA, PCI, or SDIO. Constructors and driver-data helpers are declared at the end.

## Control Flow
At runtime, a bus-specific constructor fills `struct b43_bus_dev`; later code checks host type with inline helpers and performs all device access through callback fields. The inline host checks compile to only the branches supported by the current configuration.

## Dependencies
The header depends on BCMA and SSB types under their configuration guards, Linux device types, and shared SPROM definitions. It is consumed by `b43.h`, `bus.c`, and other B43 implementation files needing bus metadata.

## Integration Points
This is the contract between B43 core code and bus-specific subsystems. DMA, LED, PHY, and firmware paths all indirectly depend on the normalized device, DMA device, SPROM, core revision, and host-type information stored here.

## Risks
The union assumes `bus_type` is always valid before native-device access. Host-type helpers must remain synchronized with bus enum options. Consumers that dereference `bus_sprom`, `dma_dev`, or callbacks assume constructors completed successfully.

## Test and Build Signals
Compile matrix coverage should include `CONFIG_B43_BCMA`, `CONFIG_B43_SSB`, and both together. Runtime signals are correct host-type detection, successful MMIO/block access, and matching B43 state through `b43_bus_get_wldev`/`b43_bus_set_wldev`.
