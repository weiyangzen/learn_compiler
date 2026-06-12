# Research: sources/linux/drivers/video/fbdev/via/via_modesetting.h

## Purpose
`via_modesetting.h` defines the small abstract timing representation and prototypes for basic VIA display-register programming.

## Important APIs/Data Structures
It defines pitch constants `VIA_PITCH_SIZE` and `VIA_PITCH_MAX`, `struct via_display_timing`, and prototypes for timing, address, pitch, and color-depth setters for primary and secondary display engines.

## Control Flow
The header has no executable flow. It formalizes the values that `var_to_timing()` and related callers pass into `via_modesetting.c`.

## Dependencies
It uses Linux integer types and is included by `hw.h`, `share.h`, and modesetting implementation files.

## Integration Points
This header is the interface between fbdev mode validation/state (`fb_var_screeninfo`) and low-level CRTC register writes. `viafb_update_fix()` also uses the pitch alignment constants.

## Risks
Changing field names or semantics would affect every timing conversion and register programming call. `VIA_PITCH_MAX` bounds are enforced in fbdev validation and must match hardware limits.

## Test/Build Signals
Build catches missing prototypes. Runtime tests should verify pitch alignment and maximum virtual resolution rejection through `fb_check_var`.
