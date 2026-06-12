# Research: sources/linux/arch/csky/include/uapi/asm/perf_regs.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through _ASM_CSKY_PERF_REGS_H. The header comment states: SPDX-License-Identifier: GPL-2.0 WITH Linux-syscall-note.

## Important APIs/Data Structures
Structures or typed state: pt_regs. Notable macros/constants: _ASM_CSKY_PERF_REGS_H.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
Integration happens when other translation units include the header for constants, inline helpers, or declarations.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
