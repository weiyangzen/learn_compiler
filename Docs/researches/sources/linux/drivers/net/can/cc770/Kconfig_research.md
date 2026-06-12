# Research: sources/linux/drivers/net/can/cc770/Kconfig

## Purpose
This file defines Kconfig symbols for Bosch CC770 and Intel AN82527 CAN controller support and its bus-specific wrappers.

## Important APIs/data structures
`CAN_CC770` is the family menu symbol and depends on `HAS_IOMEM`. Under it, `CAN_CC770_ISA` enables legacy ISA support and depends on `HAS_IOPORT`; `CAN_CC770_PLATFORM` enables platform-bus support.

## Control flow
If `CAN_CC770` is disabled, neither frontend is visible. If enabled, users can select ISA and/or platform wrappers. The actual object selection is performed in the matching Makefile.

## Dependencies
The family requires memory-mapped I/O support. ISA support additionally requires I/O port support. Common CAN framework dependencies come from the parent top-level CAN Kconfig, which sources this file under `CAN_NETLINK`.

## Integration points
`drivers/net/can/Kconfig` sources this file, and `drivers/net/can/Makefile` descends into `cc770/` when `CONFIG_CAN_CC770` is enabled. `cc770/Makefile` maps these symbols to core, ISA, and platform objects.

## Risks
ISA and platform wrappers likely rely on a shared CC770 core; symbols must stay aligned with Makefile object dependencies. Missing `HAS_IOPORT` or `HAS_IOMEM` restrictions would break compile coverage on architectures without those APIs.

## Test/build signals
Build signals include configs with only the core, with ISA, with platform, and with both wrappers as modules or built-in. Kconfig checks should confirm ISA is hidden without `HAS_IOPORT`.
