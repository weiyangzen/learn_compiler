# Research: sources/linux/arch/x86/kernel/kprobes/common.h

## Purpose
This header centralizes x86 kprobes/optprobes shared declarations and register-save assembly templates. It abstracts architecture differences between x86_32 and x86_64 and exposes helper prototypes used across `core.c`, `opt.c`, and `ftrace.c`.

## Important APIs/data structures
- `SAVE_REGS_STRING` / `RESTORE_REGS_STRING`: architecture-specific inline assembly snippets that save and restore `pt_regs`-compatible register frames.
- Function declarations for core helpers:
  - `can_boost()`
  - `recover_probed_instruction()`
  - `__copy_instruction()`
  - `synthesize_reljump()`
  - `synthesize_relcall()`
- Optprobe-specific declarations:
  - `setup_detour_execution()`
  - `__recover_optprobed_insn()`
- Inline stubs for the optprobe helpers when `CONFIG_OPTPROBES` is disabled.

## Control flow
At compile time, the header selects different save/restore sequences for x86_64 versus x86_32, including stack layout adjustments and frame-pointer encoding. It also conditionally exposes real optprobe helpers or zero-cost fallback stubs, allowing `core.c` to compile against a uniform interface regardless of whether optprobes are enabled.

## Dependencies
- Low-level assembly support headers: `asm/asm.h`, `asm/frame.h`, `asm/insn.h`.
- Kernel config symbols `CONFIG_X86_64` and `CONFIG_OPTPROBES`.

## Integration points
- Used by all x86 kprobes implementation files.
- The assembly string macros are embedded in the optprobe out-of-line trampoline template.
- The optional stubs keep the core implementation decoupled from `opt.o` build presence.

## Risks
- The save/restore strings are tightly coupled to expected `pt_regs` layouts; any divergence would break probe trampolines.
- Stubbed optprobe helpers can hide missing optimization support at runtime, so higher layers must understand that “not supported” becomes “no detour path”.

## Test/build signals
- Successful compilation of `core.c`, `opt.c`, and `ftrace.c` across x86_32/x86_64 and optprobe-enabled/disabled configurations is the main signal.
- Runtime correctness shows up indirectly via valid register frames during optimized probe callbacks.
