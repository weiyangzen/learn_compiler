# Research: sources/linux/drivers/rapidio/switches/idtcps.c

## Purpose
`idtcps.c` supports older IDT CPS Serial RapidIO switches. It provides Gen.1-style route-table operations, switch domain accessors, basic enumeration-time setup, and RapidIO driver registration for CPS/70K200 device IDs.

## Important APIs/Data Structures
- Route encodings: `CPS_DEFAULT_ROUTE` and `CPS_NO_ROUTE`.
- Domain register `IDTCPS_RIO_DOMAIN`.
- `idtcps_switch_ops` implements `.add_entry`, `.get_entry`, `.clr_table`, `.set_domain`, and `.get_domain`; EM hooks are `NULL`.
- `idtcps_id_table` matches CPS6Q, CPS8, CPS10Q, CPS12, CPS16, and IDT70K200 devices.

## Control Flow
- Probe installs `idtcps_switch_ops` under the switch lock and, during enumeration, sets link timeout and disables default routing.
- Route add writes the route destID selector, reads the port selector, updates only the low byte, and writes it back.
- Route get reads the selected port and maps default/no-route encodings to `RIO_INVALID_ROUTE`.
- Route clear writes four default-route entries per operation across the extended 0x80000000..0x800000ff route selector range.
- Remove clears ops only when this driver owns the switch ops.

## Dependencies
- RapidIO core route wrappers and private `../rio.h`.
- Public RapidIO IDs and route-register definitions.
- Scanner-created switch objects and `rdev->phys_efptr` for link-timeout programming.

## Integration Points
- Provides route and domain callbacks used by generic `rio_route_*()` and domain consumers.
- Bound through the RapidIO bus as `idtcps` after device enumeration/discovery.
- Enumeration in `rio-scan.c` benefits from the driver by using hardware-specific route table semantics.

## Risks
- No error-management callbacks are provided, so switch-specific port-write recovery is absent for these devices.
- Route programming only handles the global table path.
- Route clear assumes the extended selector layout used by these devices.
- Probe assumes all matched devices have switch state allocated.

## Test/Build Signals
- Built when `CONFIG_RAPIDIO_CPS_XX` selects `idtcps.o`.
- Driver registers at `device_initcall`.
- Runtime validation should cover driver binding, route add/get/clear, domain set/get, and enumeration-time default route disablement.
