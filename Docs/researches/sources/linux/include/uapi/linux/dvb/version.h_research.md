# Research: sources/linux/include/uapi/linux/dvb/version.h

## Purpose
This header exposes the DVB userspace API version constants.

## Important APIs/data structures
It defines `DVB_API_VERSION` as `5` and `DVB_API_VERSION_MINOR` as `12`. There are no structures, enums, or ioctl commands in this file.

## Control flow
Userspace includes the header at compile time to test the DVB API level available in the installed kernel headers. Programs may use these constants for conditional compilation or diagnostics.

## Dependencies
The header has no include dependencies beyond its own include guard.

## Integration points
It integrates with DVB applications and libraries that need to report or gate behavior based on the DVB UAPI header version.

## Risks
Compile-time API version does not guarantee the running kernel or specific device supports every ioctl or feature. Feature probing through device ioctls is still required.

## Test/build signals
A build signal is simply successful inclusion and visibility of the two macros. Runtime tests should not rely on this header alone and should pair version reporting with actual DVB capability queries.
