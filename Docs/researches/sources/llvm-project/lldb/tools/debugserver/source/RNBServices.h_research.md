# Research: sources/llvm-project/lldb/tools/debugserver/source/RNBServices.h

## Purpose

`RNBServices.h` declares the application-listing service API and shared CoreFoundation plist key constants used by debugserver service responses.

## Important APIs and Data Structures

- `ListApplications(std::string &plist, bool opt_runningApps, bool opt_debuggable)` is the exported service entry point.
- `DTSERVICES_APP_*_KEY` macros define `CFSTR` keys for frontmost state, executable path, icon path, display name, and PID.

## Control Flow

Consumers include this header, call `ListApplications`, and receive either a filled XML plist string or a nonzero error code. The key macros are consumed while dictionaries are built in `RNBServices.cpp`.

## Dependencies

Depends on `RNBDefs.h`, `<string>`, and CoreFoundation `CFSTR` availability through implementation-side includes.

## Integration Points

Integrated by `debugserver.cpp` for `--applist` and lockdown applist behavior. It is the narrow boundary between command-line service handling and platform-specific process/application enumeration.

## Risks

The header exposes CF string macros without including CoreFoundation itself, so include order/platform availability matters. Renaming keys would break clients that parse the debugserver services plist.

## Test and Build Signals

Compile success for debugserver service modes is the main build signal. Runtime signals come from callers receiving plists with the documented keys and compatible value types.
