# Research: sources/linux/include/net/ethoc.h

## Purpose
`ethoc.h` defines platform data for the OpenCores Ethernet MAC driver.

## Important APIs/data structures
The single structure is `struct ethoc_platform_data`, containing hardware address, PHY ID, Ethernet clock frequency, and endianness flag.

## Control flow
Board/platform code supplies `ethoc_platform_data` to the driver at probe time. The driver uses it to initialize MAC address, select PHY, configure clock assumptions, and handle register endianness.

## Dependencies
It depends on interface address length and fixed-width Linux types.

## Integration points
It integrates platform device data with the ethoc network driver.

## Risks
Incorrect platform data can select the wrong PHY, configure the wrong MAC address, or access registers with the wrong endianness.

## Test/build signals
Build coverage comes from ethoc driver/platform users. Runtime signals include successful probe, link via configured PHY, correct MAC address, and transmit/receive on big- and little-endian register configurations.
