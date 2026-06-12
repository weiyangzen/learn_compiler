# Research: sources/linux/arch/sh/include/asm/entry-macros.S

## Purpose
Collects reusable assembly macros for SH exception and interrupt entry paths, including IRQ state changes, prefetch hints, and unwinder setup.

## Important APIs/Data Structures
- Reusable assembly macro entry points include `cli`, `sti`, `get_current_thread_info`, `TRACE_IRQS_ON`, `TRACE_IRQS_OFF`, `setup_frame_reg`.

## Control Flow
- Runtime control flow is encoded as reusable assembly macros rather than C functions; callers splice these sequences directly into entry or trap code.
- The trace-enabled path saves volatile registers, invokes the trace hook, and restores state before returning to the surrounding entry sequence.

## Dependencies
- The file has no direct `#include` lines, so its dependencies are mostly implicit through assembler context, surrounding architecture headers, or external declarations.
- Compile-time behavior is gated by configuration symbols such as `CONFIG_CPU_HAS_SR_RB`, `CONFIG_CPU_SH2A`, `CONFIG_CPU_SH4`, `CONFIG_DWARF_UNWINDER`, `CONFIG_TRACE_IRQFLAGS`.

## Integration Points
- This header is part of the public SH architecture include surface that generic kernel subsystems reach once the SH port is enabled.

## Risks
- Small instruction-sequence changes can break entry invariants long before the kernel can log anything useful, so regressions tend to be severe and hard to localize.

## Test/Build Signals
- The main build signal is that architecture code including this header compiles without missing declarations or type mismatches.
- Useful functional signals come from successful SH boot and sane exception or interrupt handling, since assembler macros here execute very early.
- File shape signal: this header is 123 lines long, so unusually large diffs here are likely to affect multiple call sites or compile-time consumers.
