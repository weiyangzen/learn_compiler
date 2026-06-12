# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/NativeRegisterContextDBReg.h

## Purpose
`NativeRegisterContextDBReg.h` declares a common debug-register helper base for native hardware breakpoints and watchpoints on ARM-family and LoongArch targets.

## Important APIs/data structures
`NativeRegisterContextDBReg` virtually extends `NativeRegisterContextRegisterInfo`. It defines `DREGType`, `DREG`, fixed arrays for breakpoint and watchpoint registers, max-supported counts, and virtual hooks such as `AdjustWatchpoint`, `MakeBreakControlValue`, `ReadHardwareDebugInfo`, and `WriteHardwareDebugRegs`.

## Control flow
The public API provides the LLDB register-context breakpoint/watchpoint contract. Architecture subclasses supply validation, encoding, size extraction, and register IO.

## Dependencies
It depends on `NativeRegisterContextRegisterInfo.h`, `<array>`, `<optional>`, and LLDB address/status types.

## Integration points
Architecture-specific native register contexts inherit this class to avoid duplicating slot management and rollback behavior.

## Risks
The base assumes up to 16 hardware slots and a single enable-bit convention per subclass. Architectures outside that model need a different implementation.

## Test/build signals
Compile coverage includes all subclass files. Tests should exercise the base methods through concrete architecture register contexts.
