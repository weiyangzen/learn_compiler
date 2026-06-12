# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_solaris.h

## Purpose
Declares Solaris-specific runtime structures needed by sanitizer_common without relying solely on system headers.

## Important APIs/Data Structures
- `Rt_map` mirrors Solaris runtime linker map fields used by sanitizer code.
- `dl_phdr_info_test` defines a local form of dynamic-loader program-header information.

## Control Flow
The header has no runtime control flow; it supplies type layouts for Solaris-specific implementation files.

## Dependencies
Depends on Solaris ELF program-header types and sanitizer platform guards.

## Integration Points
Included by Solaris sanitizer implementation code that needs dynamic-loader or proc/link-map details.

## Risks
Struct layout drift against Solaris system definitions can break runtime behavior. Names are deliberately local but must remain compatible with expected ABI fields.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Solaris compiler-rt builds should catch header/API mismatches; runtime dynamic-loader tests provide stronger validation.
