# Research: sources/linux/sound/usb/mixer_scarlett2.h

## Purpose

`mixer_scarlett2.h` is the public local header for the Scarlett2 ALSA USB mixer implementation. It exposes the initialization hook used by the surrounding USB audio mixer code while hiding all implementation details in `mixer_scarlett2.c`.

## Important APIs and Data Structures

- The only declared API is `int snd_scarlett2_init(struct usb_mixer_interface *mixer);`.
- `struct usb_mixer_interface` is referenced as an incomplete type from the caller's compilation context; this header does not define or include it.
- There are no public data structures, constants, enums, or inline helpers in this header.
- The include guard is `__USB_MIXER_SCARLETT2_H`.

## Control Flow

The header does not implement control flow. Its role is to let another translation unit call `snd_scarlett2_init()` during USB mixer initialization. Actual branching, device matching, ALSA control creation, hwdep setup, and optional FCP delegation are implemented in `mixer_scarlett2.c`.

## Dependencies

The declaration depends on the caller having visibility of `struct usb_mixer_interface`, normally from the ALSA USB mixer internals before or alongside this header. The header itself has no include dependencies beyond its guard and SPDX marker.

## Integration Points

- Included by `mixer_scarlett2.c` to keep the definition consistent with the local public declaration.
- Intended for inclusion by the ALSA USB mixer dispatch code that decides when to initialize Focusrite Scarlett2-family support.
- Keeps the module boundary narrow: external code can start the Scarlett2 mixer path but cannot directly manipulate the private device tables, USB protocol helpers, runtime state, controls, notification handlers, or hwdep implementation.

## Risks

- Because the header forward-references `struct usb_mixer_interface` without declaring it, include ordering matters for any caller that has not already seen the struct declaration.
- Any signature change to `snd_scarlett2_init()` must be coordinated with both this header and all callers; otherwise the build will fail or, if prototypes are bypassed, ABI expectations could diverge.
- The minimal header is intentional, but it means tests or callers cannot access internal helpers directly without including the C file or adding new declarations.

## Test/Build Signals

- Build success confirms that all users include appropriate ALSA USB mixer definitions before this header and call `snd_scarlett2_init()` with the expected pointer type.
- There are no standalone runtime tests for this header. Its validation is through compilation and successful linkage against the implementation in `mixer_scarlett2.c`.
