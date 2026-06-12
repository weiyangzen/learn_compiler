# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi_port.h

## Purpose
`mcdi_port.h` declares the Siena MCDI port entry points used by NIC type setup code and other driver subsystems. It is a small boundary between hardware-specific port operations and the rest of the driver.

## Important APIs/Data Structures
- `efx_siena_mcdi_mac_check_fault(struct efx_nic *efx)` reports whether firmware sees a MAC fault.
- `efx_siena_mcdi_port_probe(struct efx_nic *efx)` initializes MCDI-backed PHY/MDIO state and MAC stats resources.
- `efx_siena_mcdi_port_remove(struct efx_nic *efx)` tears down those resources.
- `struct efx_nic` is pulled in through `net_driver.h`.

## Control Flow
The header itself has no executable control flow. Its role is to let NIC type tables and port lifecycle code invoke the implementation in `mcdi_port.c`.

## Dependencies
- Includes `net_driver.h` for the `struct efx_nic` definition and common driver state.
- The declarations are implemented by `mcdi_port.c` and rely indirectly on `mcdi_port_common.c`.

## Integration Points
- Used by Siena NIC type definitions for port lifecycle hooks.
- Bridges common driver code to MCDI PHY/MAC support without exposing the lower-level MDIO helper functions.

## Risks
- Because this header exposes only high-level lifecycle calls, implementation details such as stats initialization order are hidden; callers must follow the intended probe/remove pairing.
- Any signature change impacts NIC type tables and possibly reset/reprobe paths.

## Test/Build Signals
- Build success validates that all call sites include a consistent prototype.
- Link-time success confirms the declarations match `mcdi_port.c`.
