# Research: sources/llvm-project/lldb/tools/debugserver/source/MacOSX/x86_64/DNBArchImplX86_64.cpp

## Purpose

This file implements the x86_64 `DNBArchProtocol` backend used by debugserver on Intel macOS hosts. It reads and writes Mach thread register states, exposes LLDB/debugserver register metadata, handles software and hardware breakpoints/watchpoints, manages single-step state, and adjusts x86 breakpoint exceptions so higher layers see the expected program counter and watchpoint address.

## Important APIs and Data Structures

- `DNBArchImplX86_64::Initialize()` registers the architecture plugin for `CPU_TYPE_X86_64`, binding creation, register-set discovery, and software breakpoint opcode callbacks.
- `CPUHasAVX()` and `CPUHasAVX512f()` cache host feature detection using `sysctl`/`sysctlbyname`; `CPUHasAVX()` also guards against old OS X kernels with truncated AVX `thread_get_state` results.
- Register accessors include `GetGPRState`, `GetFPUState`, `GetEXCState`, `GetDBGState` plus matching setters. These wrap `thread_get_state`, `thread_set_state`, `thread_abort_safely`, and, for debug registers, optional `task_set_state`.
- Register tables (`g_gpr_registers`, `g_fpu_registers_no_avx`, `g_fpu_registers_avx`, `g_fpu_registers_avx512f`, `g_exc_registers`) describe names, aliases, sizes, offsets, encodings, formats, DWARF numbers, debugserver numbers, and invalidate/value relationships.
- Watchpoint and breakpoint helpers operate on the x86 debug-register state (`DBG`): `SetHardwareBreakpoint`, `SetWatchpoint`, `ClearWatchpoint`, `IsWatchpointVacant`, `IsWatchpointHit`, `ClearWatchpointHits`, and `GetWatchAddress`.
- Register context serialization APIs (`GetRegisterContextSize`, `GetRegisterContext`, `SetRegisterContext`) flatten GPR, selected FPU/vector data, and exception state into the packet-oriented register context expected by debugserver clients.

## Control Flow

Initialization registers the x86_64 plugin with the generic architecture dispatcher. Per-thread objects are then created through `Create`.

Register reads are lazy. `GetRegisterValue`, `GetPC`, `GetSP`, and context-copy operations call `GetRegisterState` or a specific `Get*State` method, which checks cached read error state unless forced. GPR reads first try `__x86_64_THREAD_FULL_STATE` and fall back to `__x86_64_THREAD_STATE`, recording whether full segment/base fields are available. FPU reads prefer AVX512F when detected, fall back to AVX if AVX512F state is not currently materialized for the process, and otherwise use the base float state. Setters write the current cached context back to the Mach thread.

Thread resume/stop handling toggles the x86 trace flag for single-step requests and clears stale debug-status bits in `dr6` before resuming. Exception notification handles `EXC_BREAKPOINT`: trap exceptions back up `rip` by one byte when a known software breakpoint is found, while single-step exceptions are checked for hardware watchpoint hits and annotated with the watched address and hardware slot.

Hardware breakpoints/watchpoints read `DBG`, find an unused `dr0`-`dr3` slot, checkpoint the debug state transaction, modify `dr7` and the selected address register, then call `SetDBGState`. Failures restore the checkpoint locally. Watchpoint size and access bits are encoded into `dr7` through `size_and_rw_bits`.

## Dependencies

The implementation depends on Mach thread/task APIs and x86_64 Mach flavor constants from `MachRegisterStatesX86_64.h`. It uses `MachThread` for the Mach port, stepping state, register metadata, and process access; `MachProcess` for breakpoints, stop count, task port, and breakpoint lookup; and `DNBLog` for thread, breakpoint, and watchpoint diagnostics. It also uses system headers for `sysctl`, `mach/mach.h`, and C runtime functions used in feature detection.

## Integration Points

This file is the concrete x86_64 implementation behind `DNBArchProtocol`. Higher-level debugserver code reaches it through the registered plugin callbacks and through `MachThread` register operations. Its register tables define the public register surface visible to remote clients, including generic PC/SP/FP/FLAGS aliases and DWARF/debugserver numbering. Breakpoint/watchpoint integration crosses into `MachProcess::Breakpoints()` and into task-level debug state when callers request `also_set_on_task`.

## Risks

- The register context layout is manually packed and must match the register metadata tables. Any offset, size, or AVX/AVX512 ordering drift can corrupt remote register packets.
- AVX512F support is conditional not only on CPU support but on whether the process has materialized AVX512 state; fallback behavior is required and easy to break.
- `SetRegisterValue` contains capability checks for FPU registers after a `break` in the GPR case, making those checks unreachable before the FPU switch body; the FPU case still handles explicit register switches, but the intended early rejection is structurally suspect.
- Hardware breakpoint and watchpoint allocation share the same four debug address registers and the same vacancy helper; callers must coordinate resources.
- Transaction state for hardware point changes logs inconsistent sequencing but does not hard-fail `StartTransForHWP`.
- Build behavior is gated by `defined(__i386__) || defined(__x86_64__)`; non-x86 targets do not compile this implementation.

## Test and Build Signals

Compile coverage requires macOS/x86 headers and Mach APIs, including AVX512F state definitions. Runtime validation should exercise GPR full-state fallback, AVX and AVX512F register reads/writes, software breakpoint PC correction, single-step trace flag cleanup, hardware watchpoint hit reporting, and register context round trips. The file has built-in diagnostic paths controlled by debugserver logging and debug-only environment flags such as `DNB_DEBUG_FPU_REGS` and `DNB_DEBUG_X86_FORCE_AVX_REGS`.
