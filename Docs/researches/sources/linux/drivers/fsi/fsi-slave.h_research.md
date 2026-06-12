# Research: sources/linux/drivers/fsi/fsi-slave.h

## Purpose
- Defines the private FSI slave object shared by FSI implementation files.
- Captures per-slave identity, address-space, character-device, and bus-timing state that is not part of the public FSI API.

## Important APIs/Data Structures
- `struct fsi_slave` contains the embedded `struct device`, owning `struct fsi_master`, `struct cdev`, minor index, FSI address, link number, CFAM id, chip id, address-space size, and timing delay bytes.
- `to_fsi_slave(d)` converts an embedded `struct device` back to `struct fsi_slave`.
- The header forward-declares `struct fsi_master` and includes only the device/cdev dependencies needed by the layout.

## Control Flow
- This header has no executable control flow.
- Its layout is consumed by FSI core and FSI client code when navigating from client devices to the containing FSI slave and master.

## Dependencies
- Depends on Linux device and cdev definitions.
- Is a private driver header, so it assumes in-tree FSI code controls allocation, initialization, and lifetime.

## Integration Points
- `i2cr-scom.c` accesses `fsi_dev->slave->master` and relies on this structure to identify I2CR-backed slaves.
- FSI core code uses the embedded device and cdev fields to expose slave address spaces to userspace.
- Timing fields integrate slave discovery/configuration with master link behavior.

## Risks
- Because this is a shared private layout, field changes can silently break code that embeds or container-converts `struct fsi_slave`.
- Lifetime is tied to the embedded `device`; misuse of `to_fsi_slave()` after release would be unsafe.
- Public-looking includes can invite out-of-subsystem use even though the structure is internal.

## Test/Build Signals
- Compile coverage of FSI core and FSI client drivers is the main signal for layout compatibility.
- Runtime signals are correct FSI slave enumeration, stable minor assignment, and successful access from client drivers to `slave->master`.
