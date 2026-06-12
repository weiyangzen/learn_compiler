# Research: sources/linux/tools/testing/selftests/firmware/fw_upload.sh

## Purpose
Validates firmware upload device registration, data transfer, cancellation, injected errors, oversized firmware handling, and multi-device upload isolation.

## Important APIs/Data Structures
Uses upload controls under `$DIR`, including `upload_register`, per-device `loading`, `data`, `status`, `error`, `cancel`, `upload_read`, and `upload_unregister`.

## Control Flow
Registers three upload devices, tests cancellation/error/oversized paths on one, creates random firmware blobs, uploads them to all devices, verifies uploaded data by comparison, and unregisters devices through a trap.

## Dependencies
Requires `CONFIG_FW_UPLOAD`, test firmware module upload support, root, `/dev/urandom`, and sourced `fw_lib.sh`.

## Integration Points
Run by `fw_run_tests.sh` as part of each firmware loader configuration scenario when upload is enabled.

## Risks
Random temp files under `/tmp` are not all removed after successful verification. Status polling uses short sleeps and bounded iterations.

## Test/Build Signals
Pass messages cover cancellation, error handling, oversized firmware, and per-device upload success; mismatched status/error/data exits nonzero.
