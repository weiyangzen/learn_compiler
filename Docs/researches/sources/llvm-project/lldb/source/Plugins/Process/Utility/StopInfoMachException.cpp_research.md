# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/StopInfoMachException.cpp

## Purpose
This file implements LLDB stop-reason handling for Mach exceptions. It converts raw Mach exception tuples into descriptive exception stops or more specific LLDB stop reasons such as signal, exec, breakpoint, watchpoint, and trace.

## Important APIs/data structures
Key APIs are `StopInfoMachException::GetDescription`, `CreateStopReasonWithMachException`, `PerformAction`, `WasContinueInterrupted`, `GetTagFaultAddress`, `DetermineTagMismatch`, and `DeterminePtrauthFailure`. A local `PtrauthInstructionInfo` records whether a disassembled instruction authenticates, loads, or branches.

## Control flow
`GetDescription` maps `m_value`, `m_exc_code`, and `m_exc_subcode` to Mach names and architecture-specific descriptions. On arm64 it attempts pointer-authentication and MTE tag-mismatch diagnostics. `CreateStopReasonWithMachException` first handles soft signals and exec, then disambiguates `EXC_BREAKPOINT` into breakpoints, watchpoints, and instruction-step completions using exception code, subcode, PC adjustment, process breakpoint sites, and watchpoint resources. Unknown or unhandled cases return a `StopInfoMachException`.

## Dependencies
The file depends on LLDB target, process, thread, breakpoint, watchpoint, disassembler, ABI, dynamic loader, register context, logging, and signal APIs. Apple SDK headers provide resource exception decoding when available.

## Integration points
Darwin and Mach-based process plugins call `CreateStopReasonWithMachException` when receiving exception messages. The returned `StopInfo` drives user-visible stop reason, stop data, breakpoint stepping behavior, and trap-instruction skipping on AArch64.

## Risks
Mach exception encodings are architecture- and kernel-version-specific. The breakpoint/watchpoint/step disambiguation is intentionally heuristic and can return no stop for breakpoints invalid for the current thread. Pointer-authentication detection depends on disassembly and ABI address fixing. `PerformAction` assumes a live thread/register context after weak-pointer locking.

## Test/build signals
Useful tests include Darwin breakpoint/watchpoint/single-step scenarios on x86_64 and arm64, soft-signal-to-signal mapping, exec detection, MTE tag fault descriptions, ptrauth diagnostics, and continue-interrupted detection with hardware watchpoints or breakpoints.
