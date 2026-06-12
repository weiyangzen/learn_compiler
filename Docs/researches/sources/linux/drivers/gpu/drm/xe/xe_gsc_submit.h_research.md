# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_submit.h

## Purpose
`xe_gsc_submit.h` declares reusable GSC HECI header and packet submission helpers.

## Important APIs and Data Structures
It forward-declares `struct iosys_map`, `struct xe_device`, and `struct xe_gsc`. Public APIs cover header emission, header poisoning, pending-message retry handle updates, output header validation, kernel packet submission, and random host session id creation.

## Control Flow
Callers construct an input buffer with `xe_gsc_emit_header`, append protocol payload, optionally poison the output header, submit via `xe_gsc_pkt_submit_kernel`, and parse the reply with `xe_gsc_read_out_header`. Pending responses can update the input header with `xe_gsc_check_and_update_pending`.

## Dependencies
The header only includes integer types. The implementation owns all ABI and submission dependencies.

## Integration Points
The GSC firmware load/version path and proxy path both consume this interface. It is the narrow contract for non-userspace GSC packet submission.

## Risks
The API assumes buffers are already mapped and sized correctly. It also assumes `struct xe_gsc` contains a live GSCCS queue; callers outside the GSC lifecycle must not bypass initialization.

## Test and Build Signals
Compilation confirms callers need no private protocol structures. Runtime validation is observed through GSC version query and proxy request success.
