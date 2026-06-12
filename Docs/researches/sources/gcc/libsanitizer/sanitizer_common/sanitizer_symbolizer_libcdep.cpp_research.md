# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_symbolizer_libcdep.cpp

## Purpose
This file implements the libc-dependent half of the generic symbolizer subsystem, including singleton initialization, module lookup orchestration, llvm-symbolizer protocol parsing, and generic subprocess I/O/restart behavior. It is the operational core of symbolization on platforms that rely on an external symbolizer tool or mixed fallback chain.

## Important APIs/Data Structures
Important entry points are `Symbolizer::GetOrInit`, `SymbolizePC`, `SymbolizeData`, `SymbolizeFrame`, `GetModuleNameAndOffsetForPC`, `Flush`, `Demangle`, `RefreshModules`, `FindModuleForAddress`, and the parsing helpers `ParseSymbolizePCOutput`, `ParseSymbolizeDataOutput`, and `ParseSymbolizeFrameOutput`. For subprocess interaction, `LLVMSymbolizerProcess`, `LLVMSymbolizer`, and `SymbolizerProcess::{SendCommand, SendCommandImpl, Restart, ReadFromSymbolizer, WriteToSymbolizer}` are central.

## Control Flow
The singleton is lazily created through platform-specific `PlatformInit`. Each symbolization request locks the global symbolizer, resolves the containing module, pre-fills module metadata, and then walks the ordered `tools_` fallback chain until one tool succeeds; the llvm-symbolizer path formats `CODE`, `DATA`, or `FRAME` commands, writes them to the subprocess, reads until a protocol-specific terminator, and parses the textual response into stack/data/local structures.

## Dependencies
It depends on internal allocation, common file and module helpers, platform-specific `PlatformInit`/`PlatformDemangle`, and the abstract contracts from `sanitizer_symbolizer_internal.h`. Module enumeration depends on `ListOfModules` refreshed from the procmaps layer.

## Integration Points
This file ties together module discovery from the procmaps subsystem, rendering from stack-trace printers, and optional tool implementations such as libbacktrace or external llvm-symbolizer. Public symbolization APIs and report formatting all transit through this layer.

## Risks
External symbolizer communication is intentionally restartable but bounded to five attempts, so repeated protocol or I/O failures eventually hard-disable symbolization with warnings. Module caching can go stale until refreshed, and the code explicitly has to retry module searches when `dlopen`/`dlclose` interception is unavailable.

## Test/Build Signals
Tests should cover parsing of inline-frame, data, and frame-local outputs; module refresh after load/unload; tool fallback ordering; and subprocess restart/failure handling. Runtime warnings such as `Symbolizer was blocked from starting itself` or `Can't read/write to symbolizer` are important failure signals.
