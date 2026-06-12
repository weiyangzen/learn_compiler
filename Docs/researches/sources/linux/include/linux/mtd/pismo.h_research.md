# Research: sources/linux/include/linux/mtd/pismo.h

## Purpose
Defines minimal platform data for PISMO memory expansion modules.

## Important APIs/data structures
`struct pismo_pdata` exposes a single `cs_add` field used for chip-select address adjustment.

Local declaration scan: 1 macros, 1 struct declarations, 0 enum declarations. Notable declarations include structs `pismo_pdata`.

## Control flow
Platform or board code supplies chip-select adjustment data; the PISMO driver applies it when enumerating mapped devices.

## Dependencies
No include dependencies beyond the guard; consumers provide the platform-device context. Direct include scan: none.

## Integration points
Used by PISMO-related platform support before handing discovered flash regions to map/MTD drivers.

## Risks
The sole address-adjustment field is hardware-layout sensitive. Wrong chip-select offset can map the wrong region.

## Test/build signals
Build signal is PISMO platform support compilation. Runtime signal is successful discovery and mapping of attached MTD devices at expected chip-select offsets.
