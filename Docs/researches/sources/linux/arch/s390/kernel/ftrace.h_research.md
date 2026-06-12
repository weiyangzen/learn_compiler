# Research: sources/linux/arch/s390/kernel/ftrace.h

## Purpose
Defines the exact in-memory layout for legacy s390 ftrace hotpatch trampolines and exposes linker-provided boundaries and shared trampoline symbols used by `ftrace.c` and `mcount.S`.

## Important APIs/Data Structures
- `struct ftrace_hotpatch_trampoline`: packed instruction/data record containing a `brasl` to shared trampoline code plus two 64-bit payload slots for the intercepted function tail and interceptor address.
- `__ftrace_hotpatch_trampolines_start[]` and `__ftrace_hotpatch_trampolines_end[]`: linker-defined bounds for vmlinux trampoline storage.
- `ftrace_shared_hotpatch_trampoline_br[_end]` and `ftrace_shared_hotpatch_trampoline_exrl[_end]`: assembly-defined shared trampoline implementations.

## Control Flow
- The header has no executable logic.
- Its packed layout is consumed by `ftrace_init_nop()` when it materializes per-callsite trampolines and by module code that allocates matching executable pools.

## Dependencies
- Includes only `asm/types.h`.
- Depends conceptually on linker scripts and assembly symbols from `mcount.S`.

## Integration Points
- `ftrace.c` uses the structure size and boundaries to build and validate trampolines.
- `module.c` allocates module-private storage sized for arrays of this structure.
- `mcount.S` provides the shared trampoline bodies whose addresses are referenced here.

## Risks
- Layout drift is dangerous: `ftrace.c` uses `BUILD_BUG_ON` to enforce binary-size compatibility with assembly/linker expectations.
- The structure is marked `__packed`; any accidental change in field order or alignment would break live text patching.

## Test/Build Signals
- Build-time validation is the main protection, via size checks in `ftrace.c`.
- Runtime errors would appear as broken tracing on older CPUs or modules if the linker boundaries or shared trampoline symbols were wrong.
