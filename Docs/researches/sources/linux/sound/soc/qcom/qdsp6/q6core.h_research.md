# Research: sources/linux/sound/soc/qcom/qdsp6/q6core.h

## Purpose
`q6core.h` declares the small public interface for the q6core APR service: service API version lookup and ADSP readiness checking.

## Important APIs and Data Structures
`struct q6core_svc_api_info` carries `service_id`, `api_version`, and `api_branch_version`. The exported functions are `q6core_is_adsp_ready()` and `q6core_get_svc_api_info()`.

## Control Flow
The header has no runtime control flow. Callers pass a service ID and storage pointer to retrieve cached or freshly queried version info, or call the readiness helper before relying on ADSP services.

## Dependencies
The header requires fixed-width integer types to be visible from including context. Its implementation is in `q6core.c`, which depends on APR AVCS commands.

## Integration Points
AFE and ASM service drivers include this header during probe to record DSP service API information. Any qdsp6 service that needs a readiness check can use the same header.

## Risks
The struct is minimal and ABI-neutral, but callers need to handle unsupported service IDs and the implementation's unusual "missing core returns 0" behavior. The header does not include `<linux/types.h>` directly, so it relies on includers or prior headers for `uint32_t`.

## Test and Build Signals
Build signals are clean inclusion from qdsp6 service files. Runtime validation is visible through the implementation's successful AVCS queries and consumers tolerating unsupported services.
