# Research: sources/linux/sound/soc/qcom/qdsp6/q6dsp-errno.h

## Purpose
`q6dsp-errno.h` defines DSP-side ADSP error/status codes used by qdsp6 APR/GPR service drivers when interpreting firmware responses.

## Important APIs and Data Structures
The header contains only macros, including `ADSP_EOK`, `ADSP_EFAILED`, `ADSP_EBADPARAM`, `ADSP_EUNSUPPORTED`, `ADSP_EVERSION`, `ADSP_EUNEXPECTED`, `ADSP_EPANIC`, `ADSP_ENORESOURCE`, `ADSP_EHANDLE`, `ADSP_EALREADY`, `ADSP_ENOTREADY`, `ADSP_EPENDING`, `ADSP_EBUSY`, `ADSP_EABORTED`, `ADSP_EPREEMPTED`, `ADSP_ECONTINUE`, `ADSP_EIMMEDIATE`, `ADSP_ENOTIMPL`, `ADSP_ENEEDMORE`, `ADSP_ENOMEMORY`, and `ADSP_ENOTEXIST`.

## Control Flow
There is no control flow. Drivers compare DSP response status values against these constants and translate nonzero statuses to Linux errors or feature fallback.

## Dependencies
The header includes `<linux/kernel.h>`. It does not depend on other local qdsp6 files.

## Integration Points
`q6core.c` checks `ADSP_EUNSUPPORTED` to fall back between AVCS commands and readiness semantics. `q6afe.c` and `q6asm.c` include the header for response interpretation and diagnostics.

## Risks
These values are DSP ABI constants; incorrect values break error handling across all services. The header does not provide conversion to Linux `errno`, so each caller must decide how to map DSP errors.

## Test and Build Signals
Build validation is simple inclusion. Runtime validation is correct fallback and diagnostic behavior when firmware returns unsupported, bad parameter, busy, or other statuses.
