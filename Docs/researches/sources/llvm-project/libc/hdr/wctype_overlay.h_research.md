# Research: sources/llvm-project/libc/hdr/wctype_overlay.h

## Purpose
This overlay header imports the platform `wctype.h` declarations for llvm-libc overlay mode while preventing it from being used in full-build mode.

## Important APIs/Data Structures
It does not define new public APIs; it exposes whatever the included host header provides. Guard/macro names include `LLVM_LIBC_HDR_WCTYPE_OVERLAY_H`, `LIBC_OLD_FORTIFY_SOURCE`, `__NO_INLINE__`, `LIBC_SET_NO_INLINE`, `LIBC_OLD_USE_EXTERN_INLINES`, `LIBC_OLD_USE_FORTIFY_LEVEL`, `__USE_FORTIFY_LEVEL`, `_FORTIFY_SOURCE`, `__USE_EXTERN_INLINES`.

## Control Flow
Preprocessor control first checks `LIBC_FULL_BUILD`, applies compatibility macro adjustments, includes `wctype.h`, then restores any temporarily changed macros. This file specifically temporarily disables fortify wrappers; suppresses host extern-inline definitions; rejects accidental full-build inclusion.

## Dependencies
Direct includes are `wctype.h` and the active dependency is the platform C library header selected in overlay mode.

## Integration Points
Macro and type proxy headers depend on overlay headers when overlay builds need host declarations instead of llvm-libc generated declarations.

## Risks
Overlay behavior is host-libc-specific. Macro save/restore ordering must not leak altered feature macros to includers, and platform-specific undefines must stay aligned with host headers.

## Test/Build Signals
Successful overlay-mode compilation of headers that depend on this overlay is the main signal. Full-build inclusion should fail immediately when the file contains the explicit `#error` guard.
