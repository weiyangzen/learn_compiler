# Research: sources/linux/drivers/media/pci/cobalt/cobalt-cpld.h

## Purpose
Declares the Cobalt CPLD status and clock-programming functions.

## Important APIs/Data Structures
Exports `void cobalt_cpld_status(struct cobalt *cobalt);` and `bool cobalt_cpld_set_freq(struct cobalt *cobalt, unsigned freq);`. It includes `cobalt-driver.h` for `struct cobalt`.

## Control Flow
No runtime flow exists in the header. The prototypes are used by V4L2 logging and output setup paths.

## Dependencies
Depends on `cobalt-driver.h` and its hardware access/logging definitions.

## Integration Points
Bridges `cobalt-v4l2.c` to the CPLD implementation for HDMI output pixel-clock setup and diagnostic reporting.

## Risks
Including `cobalt-driver.h` pulls in a large set of media and Cobalt register-map dependencies for any user of this small API.

## Test/Build Signals
Compilation of `cobalt-v4l2.c` and link resolution against `cobalt-cpld.o` validate the interface.
