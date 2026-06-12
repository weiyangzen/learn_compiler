# Research: sources/linux/include/linux/rio_regs.h

## Purpose
This header defines RapidIO configuration-space register offsets, bit masks, extended feature block IDs, physical LP-Serial register macros, error-management registers, and switch routing-table register fields. It is the low-level register contract for RapidIO core and hardware drivers.

## Important APIs/data structures
Important constants include `RIO_MAINT_SPACE_SZ`, standard CAR/CSR offsets, identity/assembly masks, processing-element feature bits, source/destination operation bits, mailbox and doorbell status bits, base device/component tag registers, extended-feature pointer parsing macros, EFB IDs, per-port LP-Serial register offset macros, device-based register offset helpers, error-management masks, and routing-table control/group-entry masks.

## Control flow
There is no executable flow. RapidIO code reads standard configuration registers, decodes feature bits, walks extended-feature blocks using pointer/ID macros, computes per-port register offsets based on port number and register-map type, and programs error-management or routing-table registers using the masks.

## Dependencies
The header is self-contained macro definitions and does not include other headers. Its macros assume callers provide RapidIO device structures when using `RIO_DEV_PORT_*` helpers.

## Integration points
It integrates RapidIO enumeration, feature discovery, switch routing, mailbox/doorbell status handling, port maintenance, error management, and hardware-specific mport operations with the RapidIO specification-defined register map.

## Risks
Register offsets and bit masks are hardware/specification ABI. Errors can break enumeration, route programming, link/error handling, or mailbox/doorbell status interpretation. Some macros differ by LP-Serial register-map type, so callers must use the correct `phys_rmap`.

## Test/build signals
Build signals include RapidIO core and drivers compiling against register symbols. Runtime signals include correct device identity decoding, feature discovery, link status handling, switch route programming, error-management interrupt processing, and mailbox/doorbell operation.
