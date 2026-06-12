# Research: sources/linux/drivers/media/tuners/xc2028-types.h

## Purpose
Defines internal firmware type bits and extended V4L2 standard masks used by the XC2028/XC3028 firmware selection logic.

## Important APIs/Data Structures
Bit masks include `BASE`, `F8MHZ`, `MTS`, `D2620`, `D2633`, `DTV6`, `QAM`, `DTV7`, `DTV78`, `DTV8`, `FM`, `INPUT1`, `INPUT2`, `LCD`, `NOGD`, `SCODE`, `HAS_IF`, and demod-specific SCODE flags. Composite masks such as `BASE_TYPES`, `DTV_TYPES`, `STD_SPECIFIC_TYPES`, and `SCODE_TYPES` drive matching. It also defines private audio-standard extensions like `V4L2_STD_A2`, `V4L2_STD_NICAM`, and combinations with PAL/SECAM.

## Control Flow
There is no executable code. `xc2028.c` uses these masks to parse firmware descriptors, seek matching firmware images, describe debug output, select SCODE tables, and augment analog standards with audio information.

## Dependencies
The constants assume V4L2 standard bit masks are available to including code. The header is intended only for XC2028 internals.

## Integration Points
Firmware blobs encode type fields using these masks. Analog and digital tuning paths translate frontend parameters into these firmware type bits before loading base firmware, standard-specific firmware, and SCODE entries.

## Risks
The file warns that it should not be included outside XC2028. Adding or changing bit values would break firmware matching because the values are part of the firmware metadata contract. Private audio standard bits live beyond common V4L2 masks and must not leak as public ABI.

## Test/Build Signals
Compile validation is by inclusion in XC2028-family code. Runtime signals are firmware matching logs, successful SCODE load, and correct analog audio behavior for A2/NICAM/BTSC/EIAJ combinations.
