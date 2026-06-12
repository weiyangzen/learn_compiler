# Research: sources/linux/drivers/media/pci/mgb4/mgb4_sysfs_in.c

## Purpose
`mgb4_sysfs_in.c` implements sysfs attributes for MGB4 video input channels.

## Important APIs/Data Structures
It defines show/store handlers and attribute arrays for FPDL3, GMSL3, and GMSL1 inputs. Attributes include input ID, OLDI lane width, color mapping, link/stream status, video dimensions, sync status, porch/width timing, frequency range, FPDL3 input width, GMSL mode, stream ID, and FEC.

## Control Flow
Show handlers read FPGA registers or serializer/deserializer registers and format values. Store handlers parse user input, check busy/valid state where needed, update driver state, program registers or I2C clients, and may reconfigure CMT frequency ranges.

## Dependencies
It depends on VIN structures, MGB4 register helpers, I2C helpers, CMT programming, Linux device attributes, and V4L2/video-device state.

## Integration Points
VIN creation attaches one of the exported arrays according to module type. The attributes provide user-space control/diagnostics outside standard V4L2 ioctls.

## Risks
Stores that change link format while streaming can corrupt capture, so busy checks are important. Input parsing and hardware range validation must remain aligned with FPGA/deserializer expectations.

## Test/Build Signals
Runtime signals include readable status/timing files, successful writes for supported controls while idle, rejected invalid values, and unchanged streaming stability.
