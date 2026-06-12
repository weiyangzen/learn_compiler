# Research: sources/linux/drivers/input/mouse/cypress_ps2.h

## Purpose

This header defines the Cypress PS/2 trackpad protocol constants, command encoding helpers, packet bit definitions, device defaults, report/private data structures, and public function prototypes used by `cypress_ps2.c` and the `psmouse` integration layer.

## Important APIs and Data Structures

The command encoding API is macro-based. `ENCODE_CMD()` composes four two-bit command fields, while `DECODE_CMD_AA()`, `DECODE_CMD_BB()`, `DECODE_CMD_CC()`, and `DECODE_CMD_DD()` recover the fields for PS/2 extension command transmission. Named commands cover absolute modes, SMBus mode, Cypress ID reads, touchpad metrics reads, scroll-width configuration, palm settings, sensitivity, baseline status, and recalibration.

Mode flags include absolute pressure/no-pressure, Cypress relative, standard relative, high-rate, report/stream mode, and aggregate masks. Packet constants define button bits, relative sign bits, absolute scroll bits, multifinger tap bit, edge-motion mask, response-status bits, metrics capability bits, and report/status interpretation masks.

Core structures are `struct cytp_contact`, `struct cytp_report_data`, and `struct cytp_data`. `struct cytp_report_data` carries parsed contact count, up to two contacts, button states, and tap state. `struct cytp_data` stores firmware version, packet size, mode flags, pressure range, physical dimensions, absolute coordinate range, resolution, and whether metrics are supported. The exported functions are `cypress_detect()` and `cypress_init()`.

## Control Flow

The header itself has no executable control flow, but its definitions shape the implementation flow. `cypress_ps2.c` encodes commands with `ENCODE_CMD()`, decodes them into PS/2 nibble writes, uses response masks to validate command state, uses packet bits to parse incoming reports, and uses `CYTP_MAX_MT_SLOTS` to cap the number of coordinate slots that can be reported.

## Dependencies

The header includes `psmouse.h` so that public prototypes can use `struct psmouse`. It otherwise provides standalone constants and structures for the Cypress PS/2 implementation.

## Integration Points

The main integration points are the public prototypes consumed by the wider mouse driver and the shared structures used as `psmouse->private`. Command values and bit masks are protocol contracts between the Cypress implementation and firmware. Input setup in the C file also depends on header-provided defaults such as `CYTP_ABS_MAX_X`, `CYTP_ABS_MAX_Y`, pressure limits, and default physical size.

## Risks

Because many protocol values are macro-encoded, a small change to bit layout or masks can silently break command generation or packet parsing. The default geometry is based on a specific known device and is used when metrics are unavailable. The header fixes `CYTP_MAX_MT_SLOTS` at two, which encodes the semi-MT limitation even though finger count can report more fingers. Some command definitions are marked not implemented in the C file, so adding call sites without implementation support would be risky.

## Test and Build Signals

Build signals are mostly compile-time: consumers should see the correct prototypes, structure definitions, and constants. Runtime validation comes indirectly through `cypress_ps2.c`: ID read command encoding, packet bit interpretation, default coordinate/pressure ranges, and input slot count should match observed device behavior. Any command-encoding change should be tested with real PS/2 command round trips.
