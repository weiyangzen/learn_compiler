# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_cp_version.h

## Purpose

This header defines the compact numeric encoding for Octeon EP control-plane protocol versions.

## Important APIs and Data Structures

- `OCTEP_CP_VERSION(a, b, c)` packs three 8-bit major, minor, and patch components into a 24-bit integer layout: major in bits 23:16, minor in bits 15:8, and patch in bits 7:0.

## Control Flow

The header has no runtime control flow. The macro is used to define supported protocol versions and compare command introduction versions against firmware-supported ranges.

## Dependencies

There are no local include dependencies beyond C preprocessor support. It is included by `octep_ctrl_net.h`, and `octep_ctrl_net.c` uses the macro for current command-version constants.

## Integration Points

The control network layer uses this version encoding to publish host control-plane version to firmware and to reject commands whose version is outside the firmware min/max range. Firmware version values are read by the raw control mailbox code.

## Risks

The macro masks each component to 8 bits, so larger values silently wrap. Version comparisons rely on monotonic packed integer ordering; changing the bit layout would break compatibility with firmware.

## Test and Build Signals

Build signals are successful use in control network headers and source. Runtime signals include control mailbox initialization logs showing compatible host and firmware version ranges, and `-EOPNOTSUPP` only for genuinely unsupported commands.
