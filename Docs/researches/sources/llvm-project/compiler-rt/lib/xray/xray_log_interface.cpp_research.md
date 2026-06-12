# Research: sources/llvm-project/compiler-rt/lib/xray/xray_log_interface.cpp

## Purpose

`xray_log_interface.cpp` implements the mode registry and dispatch layer for XRay logging implementations.

## Important APIs and Data Structures

It owns `XRayImplMutex`, `CurrentXRayImpl`, `GlobalXRayImpl`, `XRayBufferIterator`, a null iterator, and a linked list of `ModeImpl` entries. Public APIs include `__xray_log_register_mode()`, `__xray_log_select_mode()`, `__xray_log_get_current_mode()`, `__xray_set_log_impl()`, `__xray_remove_log_impl()`, `__xray_log_init*()`, `__xray_log_finalize()`, `__xray_log_flushLog()`, `__xray_log_process_buffers()`, and buffer-iterator setters.

## Control Flow

Modes register complete `XRayLogImpl` structures. Selecting a mode copies its implementation into the current slot and installs the arg0 handler. Initialization/finalization/flushing calls dispatch through the selected implementation under the mutex. Buffer processing repeatedly calls the active iterator starting with `{nullptr, 0}` until it returns a null buffer.

## Dependencies

It depends on the public log and instrumentation interfaces, sanitizer internal allocation, atomics, mutexes, and `xray_defs.h`.

## Integration Points

FDR and profiling dynamic initializers register modes here. Their buffer iterators are exposed to external processors through `__xray_log_process_buffers()`. Handler installation routes through `xray_interface.cpp`.

## Risks

The mode registry uses internal allocation and a linked list, not a standard map. `__xray_log_process_buffers()` reads global mode state with limited synchronization compared with lifecycle calls. Incomplete implementations are rejected, so mode structs must provide every function pointer.

## Test and Build Signals

Signals include duplicate/incomplete mode registration tests, mode selection tests, legacy direct `__xray_set_log_impl()` behavior, init/finalize/flush dispatch tests, and buffer iterator processing for FDR/profiling modes.
