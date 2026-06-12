# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/LinuxProcMaps.h

## Purpose
`LinuxProcMaps.h` declares callback-based helpers for parsing Linux process memory map text.

## Important APIs/data structures
It defines `LinuxMapCallback` as `llvm::function_ref<bool(llvm::Expected<MemoryRegionInfo>)>` and declares `ParseLinuxMapRegions` and `ParseLinuxSMapRegions`.

## Control flow
Callers pass the full text and a callback. The parser feeds each parsed region or error to the callback and stops when the callback returns false.

## Dependencies
It depends on `lldb/Target/MemoryRegionInfo.h`, `llvm/ADT/FunctionExtras.h`, and `llvm/Support/Error.h`.

## Integration points
Linux process implementations use this as the boundary between raw `/proc` text and target memory-region metadata.

## Risks
The callback API means callers must handle both success and error `Expected` values. Ignoring errors can produce incomplete memory maps.

## Test/build signals
Build coverage is through Linux process utility code. Tests should verify callback stop behavior and error propagation.
