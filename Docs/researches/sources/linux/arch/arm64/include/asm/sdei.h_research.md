# Research: sources/linux/arch/arm64/include/asm/sdei.h

## Purpose
This header defines the arm64 side of Software Delegated Exception Interface entry points, stack sizing, and event-dispatch plumbing between firmware entry trampolines and C handlers.

## Important APIs/data structures
Important exports are `SDEI_EXIT_HVC`, `SDEI_EXIT_SMC`, `SDEI_STACK_SIZE`, per-CPU pointers `sdei_active_normal_event` and `sdei_active_critical_event`, the global `sdei_exit_mode`, assembly entry declarations `__sdei_asm_handler()` and `__sdei_asm_entry_trampoline()`, abort helper `__sdei_handler_abort()`, the forward-declared `struct sdei_registered_event`, and the C dispatch functions `__sdei_handler()`, `do_sdei_event()`, and `sdei_arch_get_entry_point()`.

## Control flow
The control-flow contract is layered: firmware enters an assembly stub, the stub performs the minimum architectural setup, then `__sdei_handler()` performs higher-level C processing before invoking the driver/event logic. The file also distinguishes normal and critical events through separate per-CPU active-event pointers.

## Dependencies
It depends on Linux preemption/type/linkage headers and on `asm/virt.h` for conduit/virtualization context. Stack sizing reuses `IRQ_STACK_SIZE`.

## Integration points
The SDEI core code, firmware conduit selection, per-CPU event tracking, and stacktrace code all rely on these declarations. `asm/stacktrace.h` uses `SDEI_STACK_SIZE` and the per-CPU SDEI stack pointers when unwinding.

## Risks
This is another assembly/C ABI boundary. Entry trampoline signatures, exit mode, and per-CPU active-event tracking must remain synchronized with the implementation. Bugs can corrupt exception context or make nested/critical SDEI handling impossible to debug.

## Test/build signals
Validation is mostly runtime on platforms implementing SDEI: successful entry, nested-event behavior, and abort handling. Build-time signals are configuration-gated declaration coverage rather than explicit assertions.
