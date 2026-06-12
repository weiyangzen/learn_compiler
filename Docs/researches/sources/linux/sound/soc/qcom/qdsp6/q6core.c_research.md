# Research: sources/linux/sound/soc/qcom/qdsp6/q6core.c

## Purpose
`q6core.c` implements the APR core service client used to check ADSP readiness and query Q6 service API versions. It talks to AVCS commands, caches service-version responses, and exposes readiness/version helpers to other qdsp6 services.

## Important APIs and Data Structures
Exported APIs are `q6core_is_adsp_ready()` and `q6core_get_svc_api_info()`.

`struct q6core` stores the APR device, wait queue, AVCS state, lock, response flags, cached legacy and framework service-version payloads, and support flags for get-state/get-version commands. Payload structs represent `AVCS_GET_VERSIONS_RSP` and newer `AVCS_CMDRSP_GET_FWK_VERSION` formats.

## Control Flow
Probe allocates the singleton `g_core`, initializes the lock and wait queue, and stores driver data. `q6core_is_adsp_ready()` loops for up to `ADSP_STATE_READY_TIMEOUT_MS`, sending `AVCS_CMD_ADSP_EVENT_GET_STATE` through `__q6core_is_adsp_ready()` until the DSP reports ready or the timeout expires. If the DSP reports the get-state command unsupported, readiness is assumed.

`q6core_get_svc_api_info()` lazily requests framework versions first; if unsupported, it falls back to legacy service versions. It scans the cached service list for the requested service ID and returns API version/branch data. `q6core_callback()` handles basic unsupported responses, version responses, and state responses, caches payloads with `kmemdup()`, marks response flags, and wakes waiters.

## Dependencies
The file depends on APR transport, wait queues, jiffies timeouts, `q6dsp-errno.h` for `ADSP_EUNSUPPORTED`, and `q6core.h` for the public service API info type.

## Integration Points
`q6afe.c` and `q6asm.c` call `q6core_get_svc_api_info()` during probe. Other services can call `q6core_is_adsp_ready()` to gate startup on DSP readiness. The APR driver matches compatible `qcom,q6core`.

## Risks
`q6core_get_svc_api_info()` returns 0 if `g_core` or `ainfo` is missing, which can make absent core service look like success to callers. Readiness polling has no sleep between attempts beyond APR wait time, so unsupported/fast-failing responses can spin until timeout. Cached version payloads are allocated in callback context and freed only on driver removal.

## Test and Build Signals
Build signals include APR driver registration and exported symbol use by AFE/ASM. Runtime signals include successful AVCS state/version responses, no 100 ms command timeouts during version queries, and correct fallback from framework to legacy service versions when unsupported.
