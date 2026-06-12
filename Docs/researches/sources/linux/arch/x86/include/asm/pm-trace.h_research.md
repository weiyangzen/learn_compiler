# Research: sources/linux/arch/x86/include/asm/pm-trace.h

## Purpose
Defines the x86 suspend/resume trace macros that embed source-location metadata into a dedicated section and hand it to PM tracing code.

## Important APIs/Data Structures
- `TRACE_RESUME(user)` is the real implementation: it emits a small `.tracedata` section entry containing `__LINE__` and `__FILE__`, captures its address, and passes that pointer to `generate_pm_trace()` when PM tracing is enabled.
- `TRACE_SUSPEND(user)` is simply aliased to the same mechanism.

## Control Flow
At runtime the macros first check `pm_trace_enabled`. If tracing is off, they compile to nothing. If it is on, inline asm materializes a label-backed metadata record and the resulting pointer is forwarded to PM trace generation.

## Dependencies
- Includes: `<asm/asm.h>`.

## Integration Points
- Consumed by suspend/resume code that wants architecture-specific source-location tagging for PM diagnostics.

## Risks
- The macro relies on exact section and pointer emission syntax; casual refactoring can break the tracing metadata format without a type error.

## Test/Build Signals
- Coverage should include suspend/resume builds with PM tracing enabled.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
