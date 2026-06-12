# Research: sources/linux/arch/riscv/include/asm/perf_event.h

## Purpose
Provides RISC-V architecture-specific definitions for `perf_event.h`.

## Important APIs/Data Structures
- Key types or ABI containers include `struct user_regs_struct`.
- Notable constants or macros include `_ASM_RISCV_PERF_EVENT_H`, `perf_arch_bpf_user_pt_regs`, `perf_arch_fetch_caller_regs`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `linux/perf_event.h`.
- Compile-time behavior is gated by `CONFIG_PERF_EVENTS`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `perf_event.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `perf_event.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_PERF_EVENTS` is enabled and the corresponding RISC-V code paths are compiled or exercised.
