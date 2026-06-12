# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_internal_defs.h

## Purpose
This header is the foundational portability layer for sanitizer runtimes. It defines core integer and OS types, calling-convention and visibility attributes, assertion macros, trap helpers, and shared constants used nearly everywhere else in the runtime.

## Important APIs/Data Structures
- Base typedefs: `uptr`, `sptr`, `u8/u16/u32/u64`, `s8/s16/s32/s64`, `fd_t`, `error_t`, `pid_t`, `OFF_T`, `ThreadID`, `Tid`, `StackID`
- Export/weak machinery: `SANITIZER_INTERFACE_ATTRIBUTE`, `SANITIZER_WEAK_ATTRIBUTE`, `SANITIZER_INTERFACE_WEAK_DEF`
- Compiler attributes: `ALWAYS_INLINE`, `NOINLINE`, `NORETURN`, `THREADLOCAL`, `LIKELY`, `UNLIKELY`, `FORMAT`
- Assertion and failure macros: `RAW_CHECK*`, `CHECK*`, `DCHECK*`, `UNREACHABLE`, `UNIMPLEMENTED`, `COMPILER_CHECK`
- Utility macros: `ARRAY_SIZE`, `HANDLE_EINTR`, `ENABLE_FRAME_POINTER`, `GET_CALLER_PC`, `GET_CURRENT_FRAME`
- Namespace reexports for each sanitizer runtime namespace

## Control Flow
There is almost no runtime logic beyond `Trap()`. The main control structure is preprocessor specialization by platform, compiler, word size, and libc model. The header defines the rules that other files compile under.

## Dependencies
- `sanitizer_platform.h`
- `sanitizer_redefine_builtins.h`
- On Windows, `sanitizer_win_defs.h`

## Integration Points
Every listed source file in this work item depends on this header either directly or indirectly. It is the common ABI and assertion vocabulary shared across ASan, TSan, MSan, LSan, UBSan, Scudo, XRay, and others.

## Risks
- Small mistakes here have repo-wide blast radius because the header defines types, ABI attributes, and safety checks for the whole runtime.
- Some portability choices are subtle, such as x32 unwind pointer handling, weak-hook availability, and platform-specific `OFF_T` sizing.

## Test/Build Signals
- Strong compile-time signals: `#error Unsupported compiler`, `static_assert`-based `COMPILER_CHECK`, and platform-gated macro branches.
- The duplicated namespace `using namespace __sanitizer;` exports show this file is treated as canonical shared infrastructure rather than a local utility.
