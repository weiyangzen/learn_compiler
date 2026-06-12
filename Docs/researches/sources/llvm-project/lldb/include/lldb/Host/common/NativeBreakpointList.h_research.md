# Research: sources/llvm-project/lldb/include/lldb/Host/common/NativeBreakpointList.h

## Purpose
Provides the shared data structure used by native process plugins to track hardware breakpoints.

## Important APIs and Data Structures
`HardwareBreakpoint` records breakpoint address and size, and `HardwareBreakpointMap` maps LLDB addresses to those records.

## Control Flow
Native process or thread implementations add entries after setting platform debug registers and remove entries when clearing them. The header does not perform the hardware operation itself; it standardizes bookkeeping.

## Dependencies
Depends only on LLDB address types and standard `std::map`, keeping it usable from common native-process headers.

## Integration Points
Integrated into `NativeProcessProtocol` and platform register contexts that report, set, and clear hardware breakpoints.

## Risks
Bookkeeping can diverge from hardware state if set/clear failures are not handled atomically. Address-keyed maps also require consistent canonical target addresses.

## Test/Build Signals
Signals include native debugging tests for hardware breakpoints and builds of process plugins that include `NativeProcessProtocol`.
