# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/dwo-not-found-warning.cpp

## Purpose
This small C++ test verifies LLDB's diagnostic when split DWARF references a missing `.dwo` file. It ensures users get a warning while debugging still proceeds in degraded mode.

## Important APIs/Data Structures
The generated object contains split-DWARF skeleton information from `-gsplit-dwarf`, including a reference to a `.dwo` file that the test deletes before launching LLDB. The source itself only needs a `main` for breakpoint lookup.

## Control Flow
The file is compiled with `%clangxx --target=x86_64-pc-linux -g -gsplit-dwarf -c`, the produced `%t.dwo` is removed, and LLDB runs `br set -n main`. stderr/stdout are combined for FileCheck.

## Dependencies
Depends on clang split-DWARF emission, `rm`, LLDB, and FileCheck. No lld requirement because LLDB opens the object file directly.

## Integration Points
This integrates DWO discovery failure handling with ordinary breakpoint commands.

## Risks
Risks include silent degradation with no warning, excessive hard failure that prevents breakpoint setting, or unstable diagnostic text.

## Test and Build Signals
Passing signal is a warning matching `unable to locate separate debug file (dwo, dwp). Debugging will be degraded`.
