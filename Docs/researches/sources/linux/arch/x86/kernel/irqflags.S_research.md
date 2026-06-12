# Research: sources/linux/arch/x86/kernel/irqflags.S

## Purpose
Defines the minimal assembly helper for saving the native x86 flags register. It exists in `.noinstr.text` so callers that need a raw flags snapshot can do so without compiler instrumentation or higher-level side effects.

## Important APIs/Data Structures
- `native_save_fl` pushes the current flags register and pops it into the architecture return register, then returns the saved value.

## Control Flow
The function executes `pushf` followed by `pop` into `%eax`/`%rax` and returns immediately. There is no branching or additional policy; the whole point is to expose a tiny, instrumentation-free primitive.

## Dependencies
Depends only on x86 asm linkage macros and the export machinery.

## Integration Points
This helper underlies native irqflags save operations used by low-level interrupt and locking code. Keeping it in a dedicated assembly file avoids compiler-generated noise in a path that often appears in noinstr or tracing-sensitive contexts.

## Risks
The implementation is intentionally trivial, so the main risk is accidental instrumentation or calling-convention drift rather than logic bugs. If broken, many higher-level irqflags operations would misbehave in subtle ways.

## Test/Build Signals
Build signals are successful placement into `.noinstr.text` and symbol export. Runtime signal is indirect: callers observe stable, accurate saved flags values.
