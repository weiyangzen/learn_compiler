# Research: sources/linux/drivers/net/ethernet/asix/ax88796c_ioctl.h

## Purpose
This header declares the ioctl, ethtool, power, and MDIO interfaces shared between the AX88796C main driver and its ethtool/ioctl implementation.

## Important APIs/Data Structures
- `extern const struct ethtool_ops ax88796c_ethtool_ops` is installed by the netdev setup.
- `ax88796c_mdio_read()` and `ax88796c_mdio_write()` are used as `mii_bus` callbacks.
- `ax88796c_ioctl()` is used as the netdev Ethernet ioctl handler.
- Power helper declarations advertise `ax88796c_check_power()`, `ax88796c_check_power_and_wake()`, and `ax88796c_set_power_saving()`.

## Control Flow
The header itself has no runtime control flow. It provides declarations that let `ax88796c_main.c` bind ethtool operations, MDIO callbacks, and netdev ioctl handling implemented in `ax88796c_ioctl.c`.

## Dependencies
It includes Linux ethtool and netdevice declarations plus `ax88796c_main.h` for `struct ax88796c_device` and register definitions.

## Integration Points
This is the main contract between the AX88796C netdev lifecycle code and the support code that handles user-facing control paths. Any function signature change must be reflected in both the main file and ioctl implementation.

## Risks
The header declares power helpers that are not implemented in the listed source files, so consumers must verify whether those declarations are legacy, implemented elsewhere outside this subset, or currently unused. Include ordering matters because `ax88796c_main.h` also includes the SPI header.

## Test/Build Signals
Build warnings or unresolved symbols are the key signal. A successful AX88796C build confirms that all declarations used by `ax88796c_main.c` resolve from the composite object or are unused.
