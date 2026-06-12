# Research: sources/gcc/libstdc++-v3/src/c++26/debugging.cc

## Purpose
This file implements the C++26 `<debugging>` runtime support in libstdc++. It answers whether a debugger is present and provides portable breakpoint primitives that can trap into that debugger.

## Important APIs/Data Structures
- `__gnu_cxx::debugger_signal_for_breakpoint` is a global override that debuggers can mutate to control breakpoint behavior.
- `std::is_debugger_present()` probes platform-specific tracing/debugger state.
- `std::breakpoint()` raises a signal or emits a target-specific trap instruction.
- `std::breakpoint_if_debugging()` calls `is_debugger_present()` and then `breakpoint()` only when a debugger appears attached.
- `PROBE(name)` expands to SystemTap probes when supported.

## Control Flow
- `is_debugger_present()` first honors the manual override variable, then tries Linux `/proc/self/status`, `ptrace(PTRACE_TRACEME)`, and Windows `IsDebuggerPresent()` depending on configured platform support.
- `breakpoint()` first respects a positive `debugger_signal_for_breakpoint`, then chooses the best available trap mechanism for the target architecture or falls back to `__builtin_trap()`.
- `breakpoint_if_debugging()` stays intentionally out-of-line so debuggers can break on the function call itself without inlining overhead.

## Dependencies
- Uses `<debugging>`, `<csignal>`, and optionally `<fstream>`, `<string>`, `<sys/ptrace.h>`, `<errno.h>`, `<debugapi.h>`, and `<sys/sdt.h>`.
- Controlled by feature macros such as `__cpp_lib_debugging`, `_GLIBCXX_USE_PROC_SELF_STATUS`, `_GLIBCXX_USE_PTRACE`, and `_GLIBCXX_HAVE_DEBUGAPI_H`.

## Integration Points
- This file is the runtime backing for the standard C++26 debugging API.
- SystemTap integration exposes probe points for external observability tools.
- Architecture-specific inline assembly makes the implementation sensitive to the target backend and ABI.

## Risks
- Debugger detection is heuristic; for example the `/proc/self/status` path recognizes only a short list of tracer command names.
- `ptrace(PTRACE_TRACEME)` based detection can interact badly with sandboxing or unusual process policies.
- The trap instruction matrix is architecture-specific and easy to regress on less common targets.

## Test/Build Signals
- All functionality is gated by `__cpp_lib_debugging`; unsupported builds compile no implementation body.
- The comments and code show explicit support for Linux, Windows, x86, ARM/Thumb, AArch64, RISC-V, and PowerPC, which are the most obvious cross-target test points.
