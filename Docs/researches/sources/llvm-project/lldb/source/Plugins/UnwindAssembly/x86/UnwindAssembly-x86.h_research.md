# Research: sources/llvm-project/lldb/source/Plugins/UnwindAssembly/x86/UnwindAssembly-x86.h

## Purpose
This header declares the x86 unwind assembly plugin class. It adapts `x86AssemblyInspectionEngine` to the generic `UnwindAssembly` interface.

## Important APIs and Data Structures
`UnwindAssembly_x86` overrides non-call-site unwind plan generation, call-site augmentation, fast unwind, and first-non-prologue lookup. Static lifecycle methods register and unregister the plugin. Members include an `ArchSpec` and an owned `x86AssemblyInspectionEngine *`.

## Control flow
Instances are created through `CreateInstance`, which is implemented to accept only x86 architectures. Public virtual methods are invoked by LLDB's unwind machinery and delegate to the engine after gathering process memory and register context.

## Dependencies
The header depends on `x86AssemblyInspectionEngine`, `UnwindAssembly`, and LLDB private declarations. The engine dependency brings in architecture and register-numbering concerns.

## Integration points
The class is the plugin-facing type registered under the `x86` name. It integrates with LLDB's plugin manager and target unwinding pipeline through virtual `UnwindAssembly` methods.

## Risks
The raw engine pointer requires correct destructor ownership. The header exposes no copy-control declarations, so accidental copying would be unsafe if permitted by consumers, though normal plugin usage creates heap instances.

## Test/Build Signals
Compilation of the x86 plugin validates the interface against `UnwindAssembly`. Runtime signals include successful registration, correct `GetPluginName`, and behavior of all four unwind virtual methods on x86 and x86_64 targets.
