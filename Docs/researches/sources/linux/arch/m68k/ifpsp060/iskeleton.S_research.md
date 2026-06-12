# Research: sources/linux/arch/m68k/ifpsp060/iskeleton.S

## Purpose
Provides sample operating-system call-outs and entry stubs for the Motorola 68060 Integer Software Package (ISP), including unimplemented-integer-instruction exits, `cas/cas2` integration, and Linux-specific page-lock helpers.

## Important APIs/Data Structures
- Exported handlers: `_060_isp_done`, `_060_real_chk`, `_060_real_divbyzero`, `_060_real_cas`, `_060_real_cas2`, `_060_real_lock_page`, `_060_real_unlock_page`.
- Exported package entries: `_060_isp_unimp`, `_060_isp_cas`, `_060_isp_cas2`, `_060_isp_cas_finish`, `_060_isp_cas2_finish`, `_060_isp_cas_inrange`, `_060_isp_cas_terminate`, `_060_isp_cas_restart`.
- Call-out table base: `_I_CALL_TOP`.
- Linux-specific use of exception tables and `.fixup` sections in `_060_real_lock_page`.

## Control Flow
- `_060_isp_done` returns directly with `rte` for kernel mode, but for user mode it saves the integer frame and branches to Linux `ret_from_exception`.
- `_060_real_chk` and `_060_real_divbyzero` are mostly sample trap handoffs.
- `_060_real_cas` and `_060_real_cas2` re-enter the package through table-based branch slots.
- `_060_real_lock_page` sets SFC/DFC for user or supervisor space, probes one or two pages with `plpaw`, and uses exception-table fixups to return encoded FSLW failure data in `%d0`.
- `_060_real_unlock_page` is a stub that just returns success.
- `_I_CALL_TOP` defines the 128-byte relative-offset table consumed by the integer package.

## Dependencies
- Includes `<linux/linkage.h>`, `<asm/entry.h>`, and `<asm/asm-offsets.h>`.
- Assumes `trap`, `ret_from_exception`, and the shared memory-access helpers from `os.S`.
- Depends on Linux exception-table infrastructure for the page-probe fixups.

## Integration Points
- Connects the 68060 integer emulation package to Linux exception return paths and memory-access primitives.
- The user-space branch in `_060_isp_done` makes this file the point where generic m68k signal/reschedule work re-enters after emulation.

## Risks
- The page-lock helper is Linux-specific and uses low-level control-register manipulation plus exception fixups; it is easy to break on refactor.
- Like the FPSP skeleton, the relative table layout is ABI-sensitive.
- Several handlers are explicitly sample behavior and may be insufficient for a production-quality kernel policy.

## Test/Build Signals
- No file-local tests.
- Build signals include successful assembly of the exception-table and fixup sections plus linkage to `ret_from_exception` and `trap`.
- Runtime validation should cover user-space versus kernel-space `_060_isp_done`, page-probe failures, and `cas/cas2` re-entry through the table offsets.
