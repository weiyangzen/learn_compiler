# Research: sources/linux/net/802/Kconfig

## Purpose
This Kconfig fragment defines internal tristate switches for selected IEEE 802 support layers: STP, GARP, and MRP.

## Important APIs/data structures
- `config STP` selects `LLC`, making the LLC SAP layer available for STP-style protocols.
- `config GARP` selects `STP`, because GARP rides through the STP SAP demultiplexer.
- `config MRP` is a standalone tristate from this fragment's perspective.

## Control flow
There is no runtime control flow. Kconfig dependency resolution decides which objects from `net/802/Makefile` can be built. Selecting GARP automatically enables STP; selecting STP automatically enables LLC.

## Dependencies
The fragment depends on higher-level users, such as VLAN GVRP selecting GARP and VLAN MVRP selecting MRP. It also depends on the global Kconfig symbol namespace for `LLC`.

## Integration points
`sources/linux/net/8021q/Kconfig` selects these symbols for VLAN registration protocols. The corresponding Makefile consumes the symbols to include `stp.o`, `garp.o`, and `mrp.o`.

## Risks
Because these options have no prompt here, they are mostly selected by other subsystems. Missing selects can produce link failures where code references STP/GARP/MRP APIs but the object is not built.

## Test/build signals
Configuration tests should verify that `VLAN_8021Q_GVRP` pulls in GARP and STP, while `VLAN_8021Q_MVRP` pulls in MRP. Build output should show the expected objects in `net/802/`.
