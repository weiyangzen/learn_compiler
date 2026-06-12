# Research: sources/linux/include/dt-bindings/phy/phy-pistachio-usb.h

## Purpose
Defines Pistachio USB PHY reference-clock source constants.

## Important APIs/Data Structures
The constants select XO crystal, external X0 clock, or core clock as the reference clock.

## Control Flow
DTS supplies the selected refclk source; the Pistachio USB PHY driver programs the PHY clock input path accordingly.

## Dependencies
Self-contained; values map to Pistachio USB PHY clock-source encodings.

## Integration Points
Used by Pistachio USB PHY nodes and clock topology descriptions.

## Risks
A mismatched clock source can prevent USB PHY lock or produce unstable USB operation while still compiling cleanly.

## Test/Build Signals
Signals include PHY probe, clock acquisition, USB device/host enumeration, and absence of PHY clock errors.
