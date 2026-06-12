# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_ptrauth.h

## Purpose
Provides a small abstraction for stripping pointer authentication codes from program counters on Apple arm64e while compiling to no-op behavior elsewhere.

## Important APIs/Data Structures
- `ptrauth_strip` is declared inline with `xpaci` assembly for Apple arm64e.
- `STRIP_PAC_PC(pc)` either strips the pointer auth code or casts to `uptr` unchanged.

## Control Flow
When `__arm64e__` and `__APPLE__` are defined, callers pass a PC-like pointer to `ptrauth_strip`, which emits `xpaci` and returns the stripped pointer. Other targets use the macro identity conversion.

## Dependencies
Depends on `sanitizer_internal_defs.h` for `uptr` and compiler/target support for arm64e inline assembly.

## Integration Points
Stack unwinding uses `STRIP_PAC_PC` before interpreting return addresses on AArch64 paths. This is important for stacktrace correctness and symbolizer module lookup on pointer-authenticated Apple systems.

## Risks
The inline assembly is target-specific and must only build under the guarded macro. Stripping with the wrong key or failing to strip can produce unsymbolizable or invalid PCs.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Apple arm64e stacktrace tests should confirm PCs symbolize correctly with signed return addresses.
