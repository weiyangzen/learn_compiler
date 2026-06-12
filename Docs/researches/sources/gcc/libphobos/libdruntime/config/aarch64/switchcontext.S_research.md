# Research: sources/gcc/libphobos/libdruntime/config/aarch64/switchcontext.S

## Purpose
This file implements AArch64 fiber context switching and a trampoline used to terminate unwinding cleanly at the base of a fiber stack.

## Important APIs/data structures
- Exported symbols: `fiber_switchContext`, `fiber_trampoline`, and external dependency `fiber_entryPoint`.
- Saved machine state: callee-saved GPRs `x19-x30` and FP registers `d8-d15`.
- Uses `CSYM` from `config/common/threadasm.S` for symbol prefix portability.

## Control flow
- `fiber_switchContext` pushes preserved FP and general registers, stores an adjusted old stack pointer through `x0`, then switches `sp` to the new stack from `x1`.
- Restore happens in reverse order from the new stack, ending with `ret` to resume execution in the new fiber.
- `fiber_trampoline` marks `x30` undefined for CFI/unwinding, then branches to `fiber_entryPoint`, which is expected not to return.

## Dependencies
- Includes `../common/threadasm.S`.
- Relies on AAPCS64 register preservation rules and unwinder consumers such as GDB/exception handling.

## Integration points
- Selected by `DRUNTIME_CPU_AARCH64` in druntime build rules.
- Supports D fibers in `core.thread` by providing the architecture-specific low-level stack swap primitive.

## Risks
- The saved stack pointer is intentionally adjusted so the GC does not scan hidden LR/FP register save slots; changing offsets incorrectly can corrupt GC roots or unwinding.
- Unwind behavior depends on the trampoline convention staying aligned with `fiber_entryPoint`.
- Apple and non-Apple assemblers diverge slightly in metadata directives.

## Test/build signals
- Built only on AArch64 targets.
- Contains `.cfi_*` annotations, showing backtrace/unwind compatibility is an explicit build concern.
- The presence of `fiber_trampoline` is a signal that plain context switching was insufficient for debugger/exception quality.
