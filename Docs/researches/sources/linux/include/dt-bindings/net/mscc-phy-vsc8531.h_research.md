# Research: sources/linux/include/dt-bindings/net/mscc-phy-vsc8531.h

## Purpose
Defines PHY LED mode constants for Microsemi/Microchip VSC8531-family bindings.

## Important APIs/Data Structures
Definitions cover link/activity modes by speed, 100FX/1000X variants for VSC8584, collision, serial mode, autonegotiation fault, and forced LED states.

## Control Flow
DTS properties select a mode; the VSC PHY driver maps the integer to LED configuration register fields.

## Dependencies
Self-contained; depends on VSC8531/VSC8584 LED function encodings.

## Integration Points
Used by Ethernet PHY nodes that configure board-specific LED pins and by the MSCC PHY driver.

## Risks
Some constants are VSC8584-specific while the header name is VSC8531. Applying unsupported mode values to another PHY variant can fail or produce wrong LED behavior.

## Test/Build Signals
Signals include successful PHY probe, accepted LED mode properties, and correct physical LED response across link states.
