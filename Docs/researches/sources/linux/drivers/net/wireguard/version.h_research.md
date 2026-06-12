# Research: sources/linux/drivers/net/wireguard/version.h

## Purpose
This header defines the WireGuard module version string.

## Important APIs/Data Structures
- `WIREGUARD_VERSION` is defined as `"1.0.0"`.

## Control Flow
There is no runtime control flow. The macro is consumed by module metadata and load-time logging.

## Dependencies
It has no includes or external dependencies.

## Integration Points
- `main.c` uses `WIREGUARD_VERSION` in `MODULE_VERSION()` and informational `pr_info()` output.

## Risks
- Version drift can mislead operators if the string is not updated with code changes.
- The macro is not a protocol version; netlink peer protocol version is handled separately.

## Test/Build Signals
- Compile coverage comes from `main.c`.
- Runtime signal is the version shown by module metadata and load logs.
