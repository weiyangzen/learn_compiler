# Research: sources/linux/include/uapi/linux/pps_gen.h

## Purpose
Defines the PPS generator character-device ioctl ABI for enabling generation, checking clock source use, and fetching generator events.

## Important APIs/Data Structures
`struct pps_gen_event` carries a timestamp and sequence number. `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, and `PPS_GEN_FETCHEVENT` are the exported ioctls.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 3 ioctl-style command encodings. Representative structs: `pps_gen_event`. Representative enums: none found in this header. Representative macros: `_PPS_GEN_H_`, `PPS_GEN_EVENT_MISSEDPULSE`, `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`.

## Control Flow
Userspace enables or disables PPS generation, queries whether the system clock is used, and fetches generated event information for diagnostics or synchronization tests.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`, `linux/ioctl.h`. Include guard: `_PPS_GEN_H_`. Representative ioctl commands: `PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`.

## Integration Points
Used with PPS generator drivers and test tooling that pairs PPS generation with PPS capture.

## Risks
Timestamp units and sequence increments must stay consistent. The ioctl argument types are pointer-encoded, so compat handling should be checked.

## Test/Build Signals
Signals include PPS generator driver build coverage, ioctl compile tests, enable/fetch smoke tests, and monotonic sequence validation.
