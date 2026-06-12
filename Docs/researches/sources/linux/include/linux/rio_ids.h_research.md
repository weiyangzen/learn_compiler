# Research: sources/linux/include/linux/rio_ids.h

## Purpose
This header defines RapidIO vendor and device ID constants for known IDT RapidIO devices. It is used by drivers and device ID tables to match supported hardware.

## Important APIs/data structures
The file exports numeric macros such as `RIO_VID_IDT` and device IDs for IDT CPS, VPS, SPS, and RXS devices including `RIO_DID_IDT70K200`, `RIO_DID_IDTCPS8`, `RIO_DID_IDTCPS1848`, and `RIO_DID_IDTRXS2448`.

## Control flow
There is no control flow. Match tables and driver code compare discovered RapidIO vendor/device IDs with these constants.

## Dependencies
The header has no external includes beyond its guard.

## Integration points
It integrates RapidIO enumeration results, module device tables, and driver probe matching for supported IDT devices.

## Risks
Wrong numeric IDs cause drivers to bind to the wrong device or fail to bind supported hardware. The list is narrow and does not describe capabilities; drivers must still validate hardware features at probe time.

## Test/build signals
Build signals include RapidIO drivers compiling their ID tables. Runtime signals include correct matching of IDT RapidIO switches/endpoints during enumeration and expected module autoload behavior where device tables are exported.
