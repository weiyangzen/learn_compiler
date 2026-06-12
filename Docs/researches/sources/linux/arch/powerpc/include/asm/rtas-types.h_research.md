# Research: sources/linux/arch/powerpc/include/asm/rtas-types.h

## Purpose
Core RTAS argument, firmware-handle, and error-log structure definitions shared by pSeries RTAS callers and decoders. The header comment frames it as Byte 0 Byte 1 XXXXXXXX.

## Important APIs/Data Structures
Important data structures or enums include `rtas_args`, `rtas_t`, `device_node`, `rtas_error_log`, `rtas_ext_event_log_v6`, `pseries_errorlog`, `pseries_hp_errorlog`. Important compile-time constants/macros include `_ASM_POWERPC_RTAS_TYPES_H`. Its direct include surface ties it to `linux/compiler_attributes.h`. The most consequential ABI surfaces are the big-endian RTAS argument blocks, firmware function-token naming, and error/event log layouts that must match PAPR expectations exactly.

## Control Flow
This header mostly drives control flow indirectly: callers assemble an `rtas_args` block, resolve or test a function token, optionally allocate an RTAS work area, and then pass firmware-owned status or event logs to decoders defined against these layouts. Configuration gates such as the surrounding pSeries options decide whether some helpers are real entry points or inert stubs.

## Dependencies
Direct include dependencies are `linux/compiler_attributes.h`. The RTAS headers also depend on pSeries firmware conventions, big-endian field encoding, and device-tree or firmware token discovery performed elsewhere.

## Integration Points
The integration points are the pSeries RTAS call sites, event-scan paths, firmware error logging, secure-boot or flash-management code, and tracing hooks that interpret `rtas_args` or RTAS error records.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. RTAS-specific risks are wrong token selection, endian mismatches in argument blocks or logs, and allocator misuse for firmware work areas, any of which can turn into firmware call failures or unrecoverable platform-management regressions.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. Useful runtime signals are successful pSeries firmware calls, sensible RTAS tracepoint payloads, and correct decoding of platform error logs or work-area-backed services. Because the file is macro-heavy, breakage often appears first as compile-time constant mismatches or preprocessor-driven build failures rather than linker errors.
