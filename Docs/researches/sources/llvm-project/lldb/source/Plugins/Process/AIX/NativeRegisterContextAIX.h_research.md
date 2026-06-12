# Research: sources/llvm-project/lldb/source/Plugins/Process/AIX/NativeRegisterContextAIX.h

## Purpose
Declares the shared base class for AIX native register contexts.

## Important APIs/data structures
`NativeRegisterContextAIX`, `CreateHostNativeRegisterContextAIX`, `ReadRegisterSet`, `WriteRegisterSet`, register-bank read/write hooks, `GetGPRBuffer`, `GetGPRSize`, `GetFPRBuffer`, and `GetFPRSize`.

## Control flow
Architecture-specific subclasses instantiate through the static factory and provide concrete buffers. The base exposes protected helpers for register-bank transfers through the owning native thread/process.

## Dependencies
Depends on `NativeRegisterContextRegisterInfo`, `NativeThreadProtocol`, `ArchSpec`, and LLDB register data structures.

## Integration points
Defines the inheritance point used by `NativeRegisterContextAIX_ppc64` and any future AIX architecture register contexts.

## Risks
The base constructor starts with no register-info interface, so subclasses must set one correctly. Missing bank implementations lead to explicit unsupported behavior.

## Test/build signals
Compile-time subclass conformance and successful factory creation for the target architecture are the key signals.
