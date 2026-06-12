# Research: sources/gcc/libobjc/libobjc.def

## Purpose
`libobjc.def` is a Windows DLL export-definition file for `libobjc`. It declares which runtime symbols should be exported when building the GNU Objective-C runtime as a DLL on Win32-like platforms.

## Important APIs/Data Structures
The file is declarative rather than executable: it names the `LIBRARY libobjc` and an `EXPORTS` list containing memory helpers, thread primitives, selector APIs, type-encoding functions, message lookup entry points, class-table bootstrap hooks, and other runtime symbols such as `nil_method` and `__objc_exec_class`. The embedded `FIXME` note states that the list may be stale.

## Control Flow
There is no runtime control flow; the linker consumes this file during DLL production. The effective behavior is that only the enumerated symbols become part of the DLL's export surface.

## Dependencies
The export list must stay synchronized with actual object-file symbol names and with the public import/export macros in `objc/objc-decls.h`. It also depends on the Windows/shared-library build path selected in `configure.ac` and libtool.

## Integration Points
This file is the bridge between internal runtime implementation files and Windows consumers linking against `libobjc.dll`. The symbols listed overlap heavily with declarations in `objc/message.h`, `objc/objc-exception.h`, `objc/objc-sync.h`, `objc/objc.h`, and private runtime entry points used during bootstrap.

## Risks
The main risk is skew: if the export list lags behind the actual API or still names removed internals, Windows builds may miss required symbols or expose obsolete ones. The explicit comment that the file "needs to be updated or removed" is itself a maintenance warning.

## Test/Build Signals
A valid Windows build should produce a DLL exporting the listed names and allow importers guarded by `objc_EXPORT`/`objc_DECLARE` to link cleanly. Link-time missing-symbol failures or duplicate/obsolete exports are the clearest sign that this file has drifted from the implementation.
