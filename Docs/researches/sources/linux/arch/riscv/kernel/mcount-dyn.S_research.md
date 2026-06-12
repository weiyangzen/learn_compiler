# Research: sources/linux/arch/riscv/kernel/mcount-dyn.S

## Purpose
Implements the dynamic-ftrace assembly call trampoline for RISC-V, including optional call-ops and direct-call support.

## Important APIs/Data Structures
- Main entry `ftrace_caller`.
- Direct trampoline `ftrace_stub_direct_tramp`.
- Stack-layout macros `SAVE_ABI`, `RESTORE_ABI`, and the larger saved `ftrace_regs` frame description.
- Uses `ftrace_call_dest`, per-site literal slots, and `ftrace_ops` metadata conventions.

## Control Flow
The trampoline saves ABI registers and constructs the on-stack register layout expected by the ftrace core. It inspects literal data near the call site to determine whether the site is enabled, whether it has a direct trampoline target, and which `ftrace_ops` applies. It then either dispatches to the global function target or to the direct target before restoring the saved context and returning to the traced function.

## Dependencies
Depends on the C-side patching/orchestration in `ftrace.c`, generated offsets, and generic ftrace ABI expectations.

## Integration Points
This is the runtime execution target that `ftrace.c` patches call sites toward. Its literal layout is also manipulated by call-ops support in the C backend.

## Risks
- The assembly assumes exact call-site layout and literal placement; changes in patch encoding or compiler-generated call stubs can break it.
- Register-save layout must match the C-side `ftrace_regs` expectations.

## Test/Build Signals
- Used only when dynamic ftrace is enabled.
- The comments describing site-local metadata are effectively an ABI contract with `ftrace.c`.
