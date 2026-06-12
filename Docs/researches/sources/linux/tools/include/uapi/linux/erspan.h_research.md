# Research: sources/linux/tools/include/uapi/linux/erspan.h

## Purpose

`erspan.h` defines userspace metadata structures for ERSPAN tunnel metadata mode. It represents version-specific tunnel metadata for ERSPAN type II and type III encapsulation.

## Important APIs and Data Structures

`struct erspan_md2` describes version 2 metadata with timestamp, security group tag, and byte-order-sensitive bitfields for hardware ID, direction, granularity, optional flag, platform flag, and frame type. `struct erspan_metadata` carries an integer `version` and a union of version 1 `index` or version 2 `md2`.

## Control Flow

There is no executable control flow. Consumers inspect `erspan_metadata.version`, then interpret the union as either a version 1 index or version 2 metadata.

## Dependencies

The file includes `<linux/types.h>` for fixed-width and big-endian integer types, and `<asm/byteorder.h>` for `__LITTLE_ENDIAN_BITFIELD` or `__BIG_ENDIAN_BITFIELD`. Compilation fails if byte-order bitfield macros are absent.

## Integration Points

Tunnel configuration tooling and netlink/tunnel metadata paths use this structure to exchange ERSPAN metadata between userspace and kernel tunnel devices.

## Risks

Bitfield layout is endian-dependent and must match the on-wire metadata interpretation. Consumers must not read the wrong union arm for a version. `version` is an `int`, so validation is required before using metadata values.

## Test and Build Signals

Signals include successful compilation on little- and big-endian targets, correct serialization for ERSPAN versions 1 and 2, and tunnel tests that preserve index, timestamp, SGT, direction, and hardware ID values.
