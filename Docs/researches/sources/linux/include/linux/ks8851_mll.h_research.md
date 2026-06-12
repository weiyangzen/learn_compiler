# Research: sources/linux/include/linux/ks8851_mll.h

## Purpose
This header defines platform data for the KS8851 MLL Ethernet driver.

## Important APIs/Data Structures
`struct ks8851_mll_platform_data` contains `mac_addr[ETH_ALEN]`, with all-zero address indicating that the driver should use the chip-provided MAC address.

## Control Flow
Board/platform code supplies the platform data during device registration. Driver probe reads `mac_addr` and configures the network device identity.

## Dependencies
It depends on `linux/if_ether.h` for Ethernet address length and integer types.

## Integration Points
It connects platform descriptions to the KS8851 MLL network device driver.

## Risks
The structure provides no validation; malformed MAC addresses must be caught by the driver. Platform data mismatch can lead to duplicate or invalid network identities.

## Test/Build Signals
Tests should cover explicit MAC assignment, chip MAC fallback, probe with missing platform data, and network device registration.
