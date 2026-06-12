# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_devids.h

## Purpose

`ice_devids.h` centralizes PCI device and subdevice ID constants for Intel ICE-supported Ethernet controllers and connections. It is used by PCI ID tables and hardware detection code to map devices such as E810, E822, E823, E825, E830, and E835 variants to the ICE driver.

## Important APIs and Data Structures

- The file contains only preprocessor constants and an include guard.
- Device IDs include E810, E822, E823, E825, E830, and E835 families across backplane, QSFP/QSFP56, SFP/SFP-DD, SGMII, 1GbE, and 10GBASE-T variants.
- Subdevice IDs are defined for E810T variants `ICE_SUBDEV_ID_E810T` through `ICE_SUBDEV_ID_E810T7`.

## Control Flow

There is no runtime control flow in this header. Consumers use these constants in compile-time PCI device tables or switch/conditional logic elsewhere in the driver.

## Dependencies

- No external includes are required.
- Depends only on C preprocessor behavior and stable PCI ID assignments.

## Integration Points

- PCI probe tables in the ICE driver use these constants to bind supported devices.
- Device-family detection can use IDs to select MAC type, media behavior, firmware/package requirements, or feature capability handling in other files.
- Subdevice constants support special handling for E810T board variants.

## Risks

- Incorrect IDs can bind unsupported hardware or fail to bind supported hardware.
- Adding new hardware support requires synchronized updates to this file and the PCI device table/feature detection logic.
- Numeric constants are not self-validating; review against official PCI ID assignments is required when changed.

## Test and Build Signals

- Build signal is straightforward: consumers compile when constants are present.
- Runtime signal is successful PCI driver binding for listed devices.
- Hardware enablement tests should verify each added ID appears in the PCI table and maps to the expected feature set.
