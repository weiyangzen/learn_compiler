# Research: sources/llvm-project/lldb/source/Host/macosx/cfcpp/CFCMutableDictionary.h

## Purpose
Declares `CFCMutableDictionary`, LLDB's C++ wrapper for `CFMutableDictionaryRef`.

## Important APIs/Data Structures
- Inherits `CFCReleaser<CFMutableDictionaryRef>`.
- Declares dictionary query/mutation methods and typed add/set helpers for signed integers, unsigned integers, doubles, and C strings.
- Uses `CFStringRef` keys and raw CoreFoundation values.

## Control Flow
The header exposes high-level dictionary operations; the companion implementation handles lazy creation and CoreFoundation calls.

## Dependencies
Depends on `CFCReleaser.h`, CoreFoundation dictionary/number/string types, and fixed-width integer types through included headers.

## Integration Points
Used by macOS CoreFoundation helper consumers and launch metadata construction.

## Risks
The API remains close to CoreFoundation; callers must understand ownership and duplicate-key semantics. Apple-only dependency limits portability.

## Test/Build Signals
Compilation with CoreFoundation and implementation tests for typed setters/adders are the relevant signals.
