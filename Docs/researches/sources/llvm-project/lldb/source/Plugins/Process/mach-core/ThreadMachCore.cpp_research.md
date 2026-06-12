# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/ThreadMachCore.cpp

## Purpose
Implements Mach-O core-file thread objects. It lazily builds register contexts from object-file thread contexts plus metadata and derives crash stop info for ARM64 exception registers.

## Important APIs/data structures
- `ThreadMachCore` stores the thread name, dispatch queue address, cached register context, and `m_objfile_lc_thread_idx` mapping back to the object-file thread context.
- `CreateRegisterContextForFrame` returns unwinder contexts for nonzero frames and a cached `RegisterContextUnifiedCore` for frame zero.
- `CalculateStopInfo` reads ARM64 `esr` and `far` registers and uses `AppleArm64ExceptionClass` to create exception stop info for crashing exception classes.

## Control flow
On first frame-zero register access, the thread asks `ProcessMachCore` for the core object file, fetches the `LC_THREAD` context by index, extracts matching thread metadata from the process metadata `threads` array if present, and constructs `RegisterContextUnifiedCore`. Stop-info calculation then uses the register context and target architecture to mark crash threads preferentially.

## Dependencies
Depends on `ProcessMachCore`, `RegisterContextUnifiedCore`, object-file thread-context APIs, structured data, LLDB unwinding, target architecture, `StopInfo`, and Apple ARM64 exception helpers.

## Integration points
Created by `ProcessMachCore::DoUpdateThreadList`. Register contexts integrate with normal LLDB frame/register display and unwinding. Stop-info output influences which thread LLDB selects in a Mach core session.

## Risks
The metadata `threads` array must match the number/order of object-file thread contexts or metadata is ignored for that thread. `CalculateStopInfo` assumes named `esr` and `far` registers exist for ARM64 contexts. Non-ARM64 threads get no synthesized crash stop info here.

## Test/build signals
Built by the Mach core plugin. Tests should open Mach core files with multiple thread contexts, verify metadata register merging, ensure nonzero-frame unwinding still works, and check ARM64 crash-thread stop reason selection.
