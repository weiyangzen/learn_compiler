# Research: sources/linux/drivers/net/can/softing/Kconfig

## Purpose
This Kconfig file defines configuration entries for Softing DPRAM CAN support and the PCMCIA card wrapper.

## Important APIs/data structures
`config CAN_SOFTING` enables the generic platform driver for Softing and compatible Vector CAN cards that communicate through dual-port RAM. `config CAN_SOFTING_CS` enables PCMCIA card discovery and depends on both `PCMCIA` and `CAN_SOFTING`.

## Control flow
There is no runtime flow, but the dependency graph controls which source files are built. Selecting `CAN_SOFTING_CS` requires the generic Softing driver because the PCMCIA layer only creates platform devices consumed by the generic driver.

## Dependencies
`CAN_SOFTING` depends on `HAS_IOMEM`. `CAN_SOFTING_CS` depends on PCMCIA core support and the generic Softing option. The help text documents external firmware requirements for firmware version 4.6.

## Integration points
The Kconfig symbols feed `softing/Makefile`: `CAN_SOFTING` builds `softing.o`, and `CAN_SOFTING_CS` builds `softing_cs.o`. The warning in help text explains a key integration property: the card API controls two buses together, so per-bus operations can affect both interfaces.

## Risks
Users can enable generic support without a bus-specific creator such as PCMCIA or PCI, resulting in no devices unless platform devices exist. Firmware availability is a runtime dependency not enforced by Kconfig.

## Test/build signals
Build tests should cover `CAN_SOFTING=m/y` and `CAN_SOFTING_CS=m/y` with PCMCIA enabled. Runtime probe depends on matching platform data, DPRAM mapping, firmware request success, and netdevice registration.
