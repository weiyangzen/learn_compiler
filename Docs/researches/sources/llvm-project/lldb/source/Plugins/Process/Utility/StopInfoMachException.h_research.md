# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/StopInfoMachException.h

## Purpose
This header declares `StopInfoMachException`, LLDB's `StopInfo` subclass for Mach exception stops. It defines the public interface used by process plugins to represent or translate Mach exception data.

## Important APIs/data structures
The class stores `m_exc_data_count`, `m_exc_code`, `m_exc_subcode`, and `m_not_stepping_but_got_singlestep_exception`. Public overrides include `GetStopReason`, `GetDescription`, `GetStopReasonDataCount`, `GetStopReasonDataAtIndex`, `PerformAction`, and `WasContinueInterrupted`. Static factory `CreateStopReasonWithMachException` can return this class or another `StopInfo` subclass. On Apple builds, nested `MachException` maps exception names and codes.

## Control flow
The header defines small inline behavior for stop reason and stop data access. Description generation, translation, trap skipping, and interrupted-continue checks are implemented in the `.cpp`.

## Dependencies
It includes `<algorithm>`, `<optional>`, `<string>`, `lldb/Target/StopInfo.h`, and Apple `<mach/exception.h>` when available. The declarations depend on LLDB forward types for `Thread`, `Event`, and stop-info smart pointers.

## Integration points
Mach process plugins call the static factory with raw exception values. Generic LLDB stop-reason clients call the virtual methods through `StopInfo`. Tests and command output can use stop reason data indices to inspect exception type, code, and subcode.

## Risks
Only exception type, code, and subcode are exposed despite Mach exceptions possibly carrying more data. `GetStopReasonDataCount` clamps to three fields, which preserves old behavior but loses richer exception payloads.

## Test/build signals
Header-level build signals come from Apple/non-Apple conditional compilation. Behavioral tests should verify stop data count/index results, fallback description creation, and factory translation paths implemented in the companion `.cpp`.
