# Research: sources/linux/include/linux/drbd_config.h

## Purpose
This header contains DRBD compile-time version configuration.

## Important APIs/data structures
- `drbd_buildtag()` returns the build tag string.
- `REL_VERSION` declares DRBD release version `8.4.11`.
- `PRO_VERSION_MIN` and `PRO_VERSION_MAX` define supported protocol version bounds.

## Control flow
DRBD code includes this header when reporting version/build information or negotiating protocol compatibility. The implementation of `drbd_buildtag()` is external.

## Dependencies
There are no external includes; it is a simple configuration header.

## Integration points
It integrates version reporting, module metadata, and protocol negotiation with the rest of DRBD.

## Risks
Incorrect version bounds can allow unsupported peers or reject compatible ones. `REL_VERSION` must remain consistent with the actual DRBD implementation and generated/user-facing metadata.

## Test/build signals
Build coverage verifies `drbd_buildtag()` is provided. Runtime signals include expected version strings and successful negotiation only within protocol versions 86 through 101.
