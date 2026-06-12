# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_fw.h

## Purpose
`xe_uc_fw.h` declares the uC firmware API and inline helpers for status, type, upload size, RSA offset, and state predicates.

## Important APIs/Data Structures
It exposes `xe_uc_fw_init()`, `xe_uc_fw_copy_rsa()`, `xe_uc_fw_upload()`, `xe_uc_fw_check_version_requirements()`, and `xe_uc_fw_print()`. Inline helpers convert statuses and types to strings, map status to errors, update private status, compute RSA/upload sizes, test support/enabled/available/loadable/loaded/running/overridden/error state, and sanitize loadable firmware status.

## Control Flow
Inline control flow is mostly switch-based status/type decoding and predicate comparisons over `enum xe_uc_fw_status`. `xe_uc_fw_get_upload_size()` returns zero until firmware is available, then returns CSS header plus uCode size. `xe_uc_fw_sanitize()` rolls loadable-or-later non-preloaded firmware back to `LOADABLE`.

## Dependencies
The header includes `<linux/errno.h>`, `xe_macros.h`, `xe_uc_fw_abi.h`, and `xe_uc_fw_types.h`. The RSA offset helper depends on `struct uc_css_header` from the ABI header.

## Integration Points
Firmware component code uses these helpers to gate upload/auth/start behavior and to present status in debugfs/logging. Error conversion lets callers translate firmware state into standard negative errno values.

## Risks
The `__xe_uc_fw_status()` helper warns if queried while uninitialized; callers must not check state before hardware/blob availability decisions are made. Predicate ordering depends on enum numeric ordering, so adding statuses requires careful placement and helper review.

## Test/Build Signals
Build catches missing enum cases in switches only partially, so runtime/debug output should verify all statuses stringify correctly. Firmware init/upload tests validate predicate transitions and upload-size/RSA-offset calculations.
