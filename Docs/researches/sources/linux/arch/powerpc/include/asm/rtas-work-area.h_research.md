# Research: sources/linux/arch/powerpc/include/asm/rtas-work-area.h

## Purpose
Allocator contract for RTAS work areas that must satisfy PAPR/RTAS physical-addressing requirements. The header comment frames it as struct rtas_work_area - RTAS work area descriptor Descriptor for a "work area" in PAPR terminology that satisfies RTAS addressing requirements.

## Important APIs/Data Structures
Key callable entry points include `static_assert`, `__rtas_work_area_alloc`, `rtas_work_area_free`, `rtas_work_area_size`, `rtas_work_area_phys`, `__pa`, `rtas_initialize`, `rtas_work_area_reserve_arena`. Important data structures or enums include `rtas_work_area`. Important compile-time constants/macros include `_ASM_POWERPC_RTAS_WORK_AREA_H`, `rtas_work_area_alloc`. Its direct include surface ties it to `linux/build_bug.h`, `linux/sizes.h`, `linux/types.h`, `asm/page.h`. The most consequential ABI surfaces are the big-endian RTAS argument blocks, firmware function-token naming, and error/event log layouts that must match PAPR expectations exactly.

## Control Flow
This header mostly drives control flow indirectly: callers assemble an `rtas_args` block, resolve or test a function token, optionally allocate an RTAS work area, and then pass firmware-owned status or event logs to decoders defined against these layouts. Configuration gates such as `CONFIG_PPC_PSERIES` decide whether some helpers are real entry points or inert stubs.

## Dependencies
Direct include dependencies are `linux/build_bug.h`, `linux/sizes.h`, `linux/types.h`, `asm/page.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_PSERIES`. The RTAS headers also depend on pSeries firmware conventions, big-endian field encoding, and device-tree or firmware token discovery performed elsewhere.

## Integration Points
The integration points are the pSeries RTAS call sites, event-scan paths, firmware error logging, secure-boot or flash-management code, and tracing hooks that interpret `rtas_args` or RTAS error records.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. RTAS-specific risks are wrong token selection, endian mismatches in argument blocks or logs, and allocator misuse for firmware work areas, any of which can turn into firmware call failures or unrecoverable platform-management regressions.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_PSERIES`. Useful runtime signals are successful pSeries firmware calls, sensible RTAS tracepoint payloads, and correct decoding of platform error logs or work-area-backed services. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `static_assert`, `__rtas_work_area_alloc`, `rtas_work_area_free`, `rtas_work_area_size`.
