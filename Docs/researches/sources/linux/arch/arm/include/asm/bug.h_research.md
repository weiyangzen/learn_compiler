# Research: sources/linux/arch/arm/include/asm/bug.h

## Purpose
Defines ARM32 architecture-specific bug trap encoding, fault-code constants, and debugging/prototype hooks for fatal exception handling and register dumps.

## Important APIs/data structures
- `BUG_INSTR_VALUE`, `BUG_INSTR()`, `BUG()`, `_BUG()`, `__BUG()`: architecture trap encoding for ARM and Thumb.
- `HAVE_ARCH_BUG` marker.
- Fault-code constants `FAULT_CODE_ALIGNMENT` and `FAULT_CODE_DEBUG`.
- Prototypes: `die()`, `arm_notify_die()`, `hook_fault_code()`, `hook_ifault_code()`, `c_backtrace()`, `show_pte()`, `__show_regs()`, `__show_regs_alloc_free()`.

## Control flow
The macro expansion for `BUG()` emits an architecture-specific undefined instruction and, depending on config, associated metadata for file/line tracking. The rest of the header declares the handlers and hooks used when those traps or other fatal faults occur.

## Dependencies
Depends on `asm/opcodes.h` for instruction encoding helpers, generic bug infrastructure from `asm-generic/bug.h`, and architecture trap/register types.

## Integration points
Used throughout ARM code whenever `BUG()` is invoked, and by fault/exception handling code that maps trap numbers to handler functions or emits register/PTE diagnostics.

## Risks
Architecture trap encoding must stay synchronized with the fault handlers; otherwise `BUG()` could become unrecognized or ambiguous. Because this is fatal-path infrastructure, mistakes are hard to recover from and often only visible under fault injection.

## Test/build signals
Build signal is successful expansion of `BUG()` and linkage of the declared fault/debug helpers. Runtime validation occurs only when fatal bugs or debug/alignment faults are exercised.
