# Research: sources/linux/include/dt-bindings/net/microchip-lan78xx.h

## Purpose
Defines LED mode constants for Microchip LAN7800/LAN7850 embedded PHY bindings.

## Important APIs/Data Structures
The constants enumerate LED functions such as link/activity by speed, duplex/collision, activity, autonegotiation fault, and forced LED on/off.

## Control Flow
DTS LED mode cells expand to these values; the LAN78xx PHY or USB Ethernet driver writes the selected mode into PHY LED configuration registers.

## Dependencies
Self-contained; values reflect LAN78xx embedded PHY LED mode encodings.

## Integration Points
Integrated by LAN78xx device-tree descriptions and board LED wiring configuration.

## Risks
The numeric values are sparse and hardware-specific. Assuming sequential modes would skip reserved encodings and may program an unsupported LED function.

## Test/Build Signals
Signals include DT validation, driver parsing of LED mode properties, and visible LED behavior matching link speed/activity/fault states.
