# Research: sources/llvm-project/compiler-rt/lib/xray/xray_riscv.cpp

## Purpose

`xray_riscv.cpp` implements RISC-V 32-bit and 64-bit XRay sled patching for function entry, exit, and tail-exit instrumentation.

## Important APIs and Data Structures

It defines opcode constants, register numbers, R/I/S/U/J instruction encoders, `hi20()` and `lo12()` helpers, shared `patchSled()`, platform entry/exit/tail patch functions, custom/typed event stubs, and an empty arg-logger trampoline.

## Control Flow

Enabling writes the call sequence after the first word: save registers, materialize trampoline address, materialize function id into `a0`, call via `jalr`, restore registers, and deallocate stack space. RV64 emits additional instructions for 64-bit trampoline addresses and saves `t1`. The first instruction is atomically replaced with stack allocation last. Disabling atomically restores a jump over the RV32 or RV64 sled.

## Dependencies

It depends on sanitizer common definitions, `xray_defs.h`, `xray_interface_internal.h`, and C++ atomics. Compile-time `__riscv_xlen` selects RV32 or RV64 paths.

## Integration Points

Generic patching code delegates RISC-V sled rewriting here. Trampolines come from object-specific `XRayTrampolines`, though arg logging is intentionally not supported and entry patching always uses the entry trampoline.

## Risks

Immediate encoding must match RISC-V instruction formats and signed-offset behavior. The RV32 code path contains a suspicious parenthesis in the `HiTracingHookAddr` initialization, making build coverage important. Custom and typed events are unsupported.

## Test and Build Signals

Signals include RV32 and RV64 compiler-rt builds, sled patch/unpatch byte checks, runtime tracing, branch distance checks for 44- and 68-byte sleds, and unsupported custom/typed event tests.
