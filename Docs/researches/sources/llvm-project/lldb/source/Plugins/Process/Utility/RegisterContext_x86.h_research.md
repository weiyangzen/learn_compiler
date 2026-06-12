# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterContext_x86.h

## Purpose
This header centralizes generic x86 and x86_64 register numbering and floating-point/vector state layout definitions. It provides the shared DWARF/EHFrame constants and packed FXSAVE/XSAVE-compatible data structures used by platform-specific x86 register contexts.

## Important APIs/data structures
The file defines i386 EHFrame and DWARF enums, x86_64 DWARF/EHFrame enums, and register state structs such as `MMSReg`, `XMMReg`, `FXSAVE`, `XSAVE_HDR`, `XSAVE`, `FPR`, `YMMReg`, `MPXReg`, and `MPX`. `XSAVE_HDR::XFeature` is a bitmask enum describing OS-enabled xstate features. Inline helpers `XStateToYMM()` and `YMMToXState()` combine or split XMM and YMM high-half bytes. It declares `AbridgedToFullTagWord()` and `FullToAbridgedTagWord()`.

## Control flow
The inline helpers perform direct byte copies between XSAVE-style storage and LLDB's full YMM representation. Most of the file is declarative layout and numbering data, with static assertions guarding packed sizes.

## Dependencies
It uses LLVM `ArrayRef`, `BitmaskEnum`, and compiler packing helpers, plus C integer types. It intentionally avoids platform-specific process APIs.

## Integration points
Windows x86_64 and POSIX x86 register-info headers use these enums and structs to set `RegisterInfo` kind numbers, byte sizes, and offsets. XSAVE/FXSAVE definitions also guide native register reads/writes and packet serialization.

## Risks
Layout drift is high risk because offsets must match kernel/debugger ABI buffers. The i386 Darwin EHFrame note is a portability hazard; generic values intentionally do not encode Darwin's swapped esp/ebp numbering. Incorrect YMM composition would corrupt AVX register views.

## Test/build signals
Static assertions check FPU structure sizes. Additional signals should include x86/x86_64 register-table count tests, unwind register-number tests, FXSAVE/XSAVE offset tests, and AVX YMM round-trip tests using `XStateToYMM()` and `YMMToXState()`.
