# Research: sources/libunwind/src/arm/Gstep.c

## Purpose
This file is the core ARM frame-stepper. It layers three unwind strategies in priority order: ARM EXIDX decoding, optional DWARF stepping, and an APCS-style frame-chain fallback.

## Important APIs/Data Structures
- `unw_step(unw_cursor_t *)` is the public stepping API.
- `arm_exidx_step()` loads and decodes compact EXIDX unwind information.
- `dwarf_step()` is the optional second-stage backend when debug-frame support is enabled.
- The fallback frame-chain parser walks R11-based APCS layouts when metadata-based methods fail.

## Control Flow
The stepper first checks for signal frames and hands those to the OS-specific signal handler. It then tries EXIDX unwinding, returning immediately on success or stop-unwind conditions. With debug-frame support enabled it next tries DWARF. If both metadata strategies fail and frame fallback is allowed, it interprets an APCS-style frame chain by reading frame-pointer-linked save slots and updating the cursor manually.

## Dependencies
- Depends on `unwind_i.h`, generated offsets, and `ex_tables.h` for EXIDX extraction.
- Depends on OS-specific `unw_is_signal_frame()` and `arm_handle_signal_frame()` implementations for signal handling.
- Direct includes in the file: `"unwind_i.h"`, `"offsets.h"`, `"ex_tables.h"`, `<signal.h>`.
- Locally defined functions or helpers include: `files`, `unw_step`.

## Integration Points
- `Gex_tables.c` supplies the compact-table decode path that this file prefers.
- Fallback frame parsing makes this stepper the meeting point of metadata-based and heuristic unwinding.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Multiple fallback layers make behavior sensitive to policy flags, so regressions can shift from clean failures to misleading partial stacks.
- APCS frame parsing is explicitly noted as unsuitable for ARM EABI in some cases, so the fallback can mislead on optimized or non-APCS code.
- Stop-unwind handling must propagate correctly or the caller can step beyond intended boundaries.
- The listed source is 212 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. This file is a primary integration point and is usually exercised by broad unwind regression suites rather than file-local tests.
