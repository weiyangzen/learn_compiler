# Research: sources/linux/drivers/gpu/drm/xe/xe_huc.h

## Purpose
`xe_huc.h` declares the HuC firmware management interface for initialization, upload, authentication, status checks, sanitization, and printing.

## Important APIs/Data Structures
- `enum xe_huc_auth_types` selects authentication through GuC or GSC and defines a count sentinel.
- Public APIs cover init, post-hwconfig init, upload, auth, auth-status query, sanitize, and info printing.
- Uses forward declarations for `struct xe_huc` and `struct drm_printer`.

## Control Flow
- GT/uC setup calls init and post-hwconfig setup before firmware upload.
- Firmware load sequence calls upload and then auth with the platform-selected auth type.
- Reset/sanitize paths call `xe_huc_sanitize`; debug paths call `xe_huc_print_info`.

## Dependencies
- Includes `<linux/types.h>` for boolean and integer types.
- The implementation depends on generic uC firmware state and MMIO/GSC/GuC helpers, but the header keeps dependencies minimal.

## Integration Points
- Included by uC initialization, firmware load/auth code, and debugfs.
- The auth enum must remain aligned with the implementation's `huc_auth_modes` table.

## Risks
- Passing an auth type outside the enum range is rejected by implementation, but callers should avoid platform/auth mismatch.
- Auth status depends on hardware register state, so callers must ensure appropriate force-wake/power context when required by implementation.

## Test/Build Signals
- Build validation is prototype consistency with `xe_huc.c`.
- Runtime validation includes HuC firmware load/auth success and accurate debug printing.
