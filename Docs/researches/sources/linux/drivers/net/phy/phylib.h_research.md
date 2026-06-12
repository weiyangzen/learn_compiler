# Research: sources/linux/drivers/net/phy/phylib.h

## Purpose
`phylib.h` is a local phylib header that exposes package-management and raw MMD helper declarations across PHY implementation files and drivers in this directory. It is narrower than public PHY headers and focuses on shared PHY-package support plus bus-level MMD access.

## Important APIs/Data Structures
- Forward declarations for `struct device_node`, `struct phy_device`, and `struct mii_bus`.
- Package accessors: `phy_package_get_node()` and `phy_package_get_priv()`.
- Package-relative register helpers: `__phy_package_read()`, `__phy_package_write()`, `__phy_package_read_mmd()`, and `__phy_package_write_mmd()`.
- Package lifecycle helpers: `phy_package_init_once()`, `phy_package_probe_once()`, `phy_package_join()`, `of_phy_package_join()`, `phy_package_leave()`, `devm_phy_package_join()`, and `devm_of_phy_package_join()`.
- Bus-level MMD helpers: `mmd_phy_read()` and `mmd_phy_write()`.

## Control Flow
The header has no runtime control flow. It defines the local contract for callers that join PHY packages, access shared package state, perform package-relative register operations, or need raw MMD access independent of a fully wrapped `phy_read_mmd()` call.

## Dependencies
- Implementations are in `phy_package.c` and `phy-core.c`.
- Callers need complete definitions from Linux device, OF, PHY, and MDIO headers when using these APIs.
- Devres-managed helpers depend on normal Linux device-managed resource semantics.

## Integration Points
- `phy_package.c` includes this header for its own exported prototypes.
- `phy-core.c` provides `mmd_phy_read()` and `mmd_phy_write()` declared here.
- Multi-PHY package drivers can include this local header to coordinate shared package state and global register access.

## Risks
- The `__phy_package_*` helpers are unlocked-style helpers by convention; callers must understand MDIO locking expectations from the corresponding read/write APIs.
- Package helpers assume consistent package base address and private data size across all members.
- MMD helpers expose low-level access where incorrect C22/C45 mode, devad, or register values can produce bus errors.

## Test/Build Signals
- Compile and link of `phy-core.c`, `phy_package.c`, and package-aware PHY drivers verify declarations.
- Runtime coverage comes from package join/leave tests, package-relative register access, and MMD indirect/direct access tests.
- No standalone runtime behavior exists in the header itself.
