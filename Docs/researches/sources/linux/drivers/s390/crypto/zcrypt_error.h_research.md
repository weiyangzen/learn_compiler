# Research: sources/linux/drivers/s390/crypto/zcrypt_error.h

## Purpose
This header defines common zcrypt adapter error reply codes and provides `convert_error()`, an inline mapper from AP reply error messages to Linux errno values with debug logging.

## Important APIs/Data Structures
`struct error_hdr` represents type 82 and type 88 error reply headers. Constants define type codes `TYPE82_RSP_CODE` and `TYPE88_RSP_CODE` plus many REP82 and REP88 reply codes. `convert_error()` accepts a `zcrypt_queue` and `ap_message`, extracts card/queue IDs, inspects reply code, and returns `-EINVAL` for malformed or invalid requests and `-EAGAIN` for retryable infrastructure/card-message failures or unknown errors.

## Control Flow
`convert_error()` switches on `ehdr->reply_code`. Malformed message, operand, key-type, domain-pending, hypervisor-filter, and truncation cases log warnings and return `-EINVAL`. Machine failure, wrong message type, and transport failure log a bus-rescan hint and return `-EAGAIN`. For type 86 transport/filter errors it also reads the format-2 APFS field for diagnostics.

## Dependencies
The header includes `linux/atomic.h`, `zcrypt_debug.h`, `zcrypt_api.h`, and `zcrypt_msgtype6.h`. It depends on AP queue ID macros, `struct zcrypt_queue`, `struct ap_message`, and type 86 format structures.

## Integration Points
Both message type 50 and message type 6 handlers call `convert_error()` when replies are type 82, type 87/88 where applicable, or type 86 with nonzero reply codes. It standardizes retry versus invalid-request behavior across adapters.

## Risks
The mapping is policy-heavy: returning `-EAGAIN` can trigger retries, while `-EINVAL` stops malformed requests. Misclassification may cause needless retries or suppress useful retry attempts. The inline function reads type 86 extended fields based on reply type assumptions, so callers must pass a sufficiently sized reply buffer.

## Test/Build Signals
Compile coverage comes from every user of `convert_error()`. Runtime tests should inject or observe adapter error replies for malformed input, transport failure, hypervisor filtering, and unknown reply codes to verify errno and logging behavior.
