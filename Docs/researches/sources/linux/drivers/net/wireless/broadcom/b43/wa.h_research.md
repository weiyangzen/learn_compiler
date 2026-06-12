# Research: sources/linux/drivers/net/wireless/broadcom/b43/wa.h

## Purpose

`wa.h` declares the public workaround entry points implemented by `wa.c` for b43 legacy PHY initialization. It is a small include guard and prototype header for gain initialization and the full workaround sequence.

## Important APIs/Data Structures

- `b43_wa_initgains(struct b43_wldev *dev)` initializes gain-related PHY/radio state.
- `b43_wa_all(struct b43_wldev *dev)` applies the revision- and board-specific workaround suite.
- The header intentionally exposes no workaround data structures; all detailed tables and helper routines remain private to `wa.c` or come from `tables.h`.

## Control Flow

The header has no executable logic. It exposes two call points used by higher-level b43 initialization code. The actual control flow is in `wa.c`, where `b43_wa_all` dispatches by PHY type and revision and `b43_wa_initgains` branches on PHY revision.

## Dependencies

- Relies on include-site visibility of `struct b43_wldev`; it does not forward-declare the structure itself.
- Implemented by `wa.c` and intended to be included by b43 initialization code that already has the core device type definitions.

## Integration Points

This header is the narrow interface between b43 PHY initialization and the G PHY workaround implementation. Callers include it when they need to run the initial gain setup or the full workaround package during device bring-up.

## Risks

- Because there is no local forward declaration, include order matters.
- The prototypes do not encode that `wa.c` only supports G PHY behavior for `b43_wa_all`; callers must know from implementation context or higher-level PHY dispatch.
- Both APIs mutate hardware state directly through the passed device, so call timing relative to PHY reset and table initialization is significant.

## Test/Build Signals

- Compile/link failures catch missing implementations or signature drift.
- Functional confidence comes from callers successfully building against the header and from runtime G PHY initialization completing without warnings from `wa.c`.
