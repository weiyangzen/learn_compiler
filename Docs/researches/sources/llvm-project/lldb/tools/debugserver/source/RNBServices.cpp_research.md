# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBServices.cpp

## Purpose

`RNBServices.cpp` implements debugserver service discovery for visible applications and processes, returning an XML property-list payload used by `--applist` and lockdown service clients.

## Important APIs and Data Structures

- `GetProcesses(CFMutableArrayRef, bool)` enumerates kernel process records, filters attachable processes, and appends CoreFoundation dictionaries.
- `ListApplications(std::string &, bool, bool)` builds the final plist and optionally uses SpringBoard/BackBoard APIs when those feature macros are enabled.
- Dictionary keys come from `RNBServices.h`: `isFrontApp`, `executablePath`, `iconPath`, `displayName`, and `pid`.

## Control Flow

`ListApplications` creates a mutable CF array, chooses either raw process enumeration or SpringBoard Services based on build flags and UID, serializes the array with `CFPropertyListCreateData`, and copies the bytes into the output string. `GetProcesses` walks `DNBGetAllInfos`, skips self, PID 0, zombies, traced/exiting processes, and non-matching users unless all-users mode is active, then records PID, path, basename, and non-frontmost status.

## Dependencies

Uses `DNBGetAllInfos`, `DNBLogError`, `CFString`, `CFReleaser`, CoreFoundation collections/property lists, `libproc` `proc_pidpath`, BSD `kinfo_proc`, and optional SpringBoard Services calls under `WITH_SPRINGBOARD` or `WITH_BKS`.

## Integration Points

Called from `debugserver.cpp` in local and lockdown `--applist` modes. The generated plist is written to stdout or over `RNBSocket`, so LLDB/iOS service consumers depend on the exact key names and XML plist format.

## Risks

Platform SPI and private process fields make this Darwin-specific and sensitive to SDK changes. The filters intentionally hide traced, zombie, exiting, kernel, and current debugserver processes; relaxing them could advertise invalid attach targets. Serialization errors return negative codes that callers surface directly.

## Test and Build Signals

Build signals are successful debugserver builds with CoreFoundation/libproc and optional SpringBoard headers. Runtime signals include valid XML plist output, no empty plist serialization errors, correct root versus non-root visibility, and successful applist responses over lockdown without premature socket closure.
