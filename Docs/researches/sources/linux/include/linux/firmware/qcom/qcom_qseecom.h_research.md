# Research: sources/linux/include/linux/firmware/qcom/qcom_qseecom.h

## Purpose
This header defines the public client-side wrapper for Qualcomm QSEECOM devices, which represent applications loaded in the Qualcomm Secure Execution Environment. It is intentionally narrow: it exposes the client object and a convenience call for sending an app-specific request buffer and receiving a response buffer.

## Important APIs/Data Structures
- `struct qseecom_client` embeds an `auxiliary_device` and stores the secure app `app_id`.
- `qcom_qseecom_app_send()` is a static inline wrapper around `qcom_scm_qseecom_app_send()`, automatically passing the client's `app_id`.

## Control Flow
Consumers receive or manage a `qseecom_client`, prepare request and response buffers in TrustZone-capable DMA memory, then call `qcom_qseecom_app_send()`. The inline function performs no validation itself; it forwards the app id and buffer metadata into the Qualcomm SCM QSEECOM transport declared in `qcom_scm.h`.

## Dependencies
The header depends on the auxiliary bus for device representation, DMA mapping concepts for the request/response buffers, Linux integer types, and Qualcomm SCM declarations.

## Integration Points
It integrates QSEECOM client drivers with the lower-level SCM firmware API while hiding direct `app_id` handling from most consumers. The embedded `auxiliary_device` also ties QSEECOM apps into normal Linux auxiliary-driver matching.

## Risks
The wrapper assumes `client` is valid and that both buffers are secure-world accessible. Passing normal memory, incorrect sizes, or a stale app id can fail in firmware or corrupt the protocol exchange. When `CONFIG_QCOM_QSEECOM` is disabled, the underlying SCM helper returns `-EINVAL`.

## Test/Build Signals
Build coverage comes from consumers including this header under configurations with and without `CONFIG_QCOM_QSEECOM`. Runtime signals are return codes from `qcom_qseecom_app_send()` and successful app-specific response parsing.
