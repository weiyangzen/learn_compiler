# Research: sources/linux/arch/powerpc/include/asm/rtas.h

## Purpose
Primary PowerPC RTAS interface header covering function tokens, return codes, event formats, and callable RTAS helpers. The header comment frames it as Definitions for talking to the RTAS on CHRP machines.

## Important APIs/Data Structures
Key callable entry points include `rtas_call`, `rtas_error_disposition`, `rtas_set_disposition_recovered`, `rtas_error_extended`, `rtas_error_initiator`, `rtas_error_extended_log_length`, `be32_to_cpu`, `rtas_ext_event_log_format`. Important data structures or enums include `pseries_errorlog`, `rtc_time`, `rtas_function_index`. Important compile-time constants/macros include `_POWERPC_RTAS_H`, `rtas_fn_handle`, `RTAS_FN_CHECK_EXCEPTION`, `RTAS_FN_DISPLAY_CHARACTER`, `RTAS_FN_EVENT_SCAN`, `RTAS_FN_FREEZE_TIME_BASE`, `RTAS_FN_GET_POWER_LEVEL`, `RTAS_FN_GET_SENSOR_STATE`. Its direct include surface ties it to `linux/mutex.h`, `linux/spinlock.h`, `asm/page.h`, `asm/rtas-types.h`, `linux/time.h`, `linux/cpumask.h`. The most consequential ABI surfaces are the big-endian RTAS argument blocks, firmware function-token naming, and error/event log layouts that must match PAPR expectations exactly.

## Control Flow
This header mostly drives control flow indirectly: callers assemble an `rtas_args` block, resolve or test a function token, optionally allocate an RTAS work area, and then pass firmware-owned status or event logs to decoders defined against these layouts. Configuration gates such as `CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS_DAEMON`, `CONFIG_PPC_RTAS`, `CONFIG_HV_PERF_CTRS` decide whether some helpers are real entry points or inert stubs.

## Dependencies
Direct include dependencies are `linux/mutex.h`, `linux/spinlock.h`, `asm/page.h`, `asm/rtas-types.h`, `linux/time.h`, `linux/cpumask.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS_DAEMON`, `CONFIG_PPC_RTAS`, `CONFIG_HV_PERF_CTRS`. The RTAS headers also depend on pSeries firmware conventions, big-endian field encoding, and device-tree or firmware token discovery performed elsewhere.

## Integration Points
The integration points are the pSeries RTAS call sites, event-scan paths, firmware error logging, secure-boot or flash-management code, and tracing hooks that interpret `rtas_args` or RTAS error records.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. RTAS-specific risks are wrong token selection, endian mismatches in argument blocks or logs, and allocator misuse for firmware work areas, any of which can turn into firmware call failures or unrecoverable platform-management regressions.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_PSERIES`, `CONFIG_PPC_RTAS_DAEMON`, `CONFIG_PPC_RTAS`, `CONFIG_HV_PERF_CTRS`. Useful runtime signals are successful pSeries firmware calls, sensible RTAS tracepoint payloads, and correct decoding of platform error logs or work-area-backed services. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `rtas_call`, `rtas_error_disposition`, `rtas_set_disposition_recovered`, `rtas_error_extended`.
