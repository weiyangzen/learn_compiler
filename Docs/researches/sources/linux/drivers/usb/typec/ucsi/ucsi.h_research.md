# Research: sources/linux/drivers/usb/typec/ucsi/ucsi.h

## Purpose
This header defines the UCSI core interface, protocol constants, command encoders, response structures, version-aware bitfield helpers, core state structures, optional helper declarations, and exported APIs shared by the UCSI core and transport drivers.

## Important APIs and Data Structures
`struct ucsi_operations` is the transport contract, requiring version, CCI, message-in, sync control, and async control operations, with optional connector/altmode hooks. `struct ucsi` stores global UCSI state, transport ops, capability cache, connector array, work items, PPM lock, command completion, notification mask, and quirk flags. `struct ucsi_connector` stores per-port Type-C objects, altmode arrays, cached capability/status bitmaps, power-supply data, PDO/PD objects, role switch, and identities.

Protocol definitions include register offsets, UCSI versions, CCI bits, command opcodes and command argument macros, notification bits, error bits, capability structure, altmode structure, cable-property structure, connector capability fields, connector status fields, and connector status change bits.

The version-aware bitfield system is built around `struct ucsi_bitfield`, `UCSI_DECLARE_BITFIELD*()`, `ucsi_bitfield_read()`, `UCSI_CONCAP()`, and `UCSI_CONSTAT()`.

## Control Flow
The header has no runtime control flow, but it shapes core behavior. Command macros encode the 64-bit control values used by `ucsi.c` and transports. Bitfield declarations gate access to fields introduced in newer UCSI versions, returning zero with a warning when code tries to read unsupported fields.

## Dependencies
It includes Linux bitops/bitmap/completion/device/power-supply/types, Type-C, USB PD, USB role-switch, and unaligned-access headers. Optional declarations are controlled by `CONFIG_POWER_SUPPLY`, `CONFIG_TYPEC_DP_ALTMODE`, `CONFIG_TYPEC_TBT_ALTMODE`, and `CONFIG_DEBUG_FS`.

## Integration Points
Transport drivers include this header to create UCSI instances and implement operation tables. Optional helpers use the inline stubs here when their subsystems are absent. Trace code uses command, recipient, and connector status definitions from this header.

## Risks
Protocol constants must match the UCSI specification and firmware behavior. Bitfield offsets are versioned but removed fields are not fully modeled, as the comment notes. Structure packing must match hardware message layouts. Optional stubs need to preserve core semantics when features are compiled out.

## Test and Build Signals
Build signals include all UCSI source files compiling against this shared API under many config combinations. Runtime validation comes from correct command encoding, sane CCI length parsing, version-aware connector status interpretation, and successful operation across UCSI 1.0 through 3.0 devices.
