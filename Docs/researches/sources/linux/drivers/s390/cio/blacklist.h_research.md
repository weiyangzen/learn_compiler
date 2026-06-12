# Research: sources/linux/drivers/s390/cio/blacklist.h

## Purpose
`blacklist.h` declares the public CIO blacklist query used by s390 device discovery code.

## Important APIs/Data Structures
The only API is `is_blacklisted(int ssid, int devno)`, which returns whether the given subchannel-set/device number is ignored. The underlying bitmap and parsing logic live in `blacklist.c`.

## Control Flow
The header has no runtime control flow. Callers include it to query the blacklist during discovery or validation.

## Dependencies
There are no includes beyond the include guard. Callers must supply integer SSID and device number values in the range understood by `blacklist.c`.

## Integration Points
`blacklist.c` implements the function. CIO subchannel validation code uses this declaration to skip devices that administrators ignored through `cio_ignore`.

## Risks
The header is intentionally minimal, so semantic changes to the return value or argument interpretation must be coordinated with all discovery callers. It exposes no locking because the implementation uses a static bitmap that callers read directly.

## Test/Build Signals
Build validation is successful linkage of callers against `blacklist.c`. Runtime validation is indirect through ignored devices not being used and freed devices becoming discoverable again.
