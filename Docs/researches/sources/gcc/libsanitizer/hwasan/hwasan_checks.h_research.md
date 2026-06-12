# Research: sources/gcc/libsanitizer/hwasan/hwasan_checks.h

## Purpose
`hwasan_checks.h` contains the inline fast-path memory-tag validation logic used by compiler-emitted HWASan checks and by runtime memintrinsic/interceptor code. It is optimized to avoid function-call overhead on common access checks.

## Important APIs/Data Structures
Important enums are `ErrorAction` and `AccessType`. Important inline functions are `SigTrapEncoding`, `SigTrap` overloads, `ShortTagSize`, `PossiblyShortTagMatches`, `CheckAddress`, and `CheckAddressSized`. These functions rely on tag helpers from `hwasan.h` and shadow mapping from `hwasan_mapping.h`.

## Control Flow
The checking flow is straightforward: determine whether an address lies in a taggable region, read the relevant shadow byte(s), compare memory tag versus pointer tag, and trigger an architecture-specific trap or direct report path on mismatch. `CheckAddress` handles compile-time-known sizes; `CheckAddressSized` scans a shadow range for variable-size accesses and handles short-granule tails separately. `SigTrap` encodes access type, recoverability, and size into platform-specific trap instructions so Linux signal handlers or Fuchsia direct-report paths can reconstruct the failure.

## Dependencies
It depends on `hwasan_allocator.h`, `hwasan_mapping.h`, `hwasan_registers.h`, and `sanitizer_common` basics. Fuchsia-specific direct reporting depends on being able to capture registers via `GetRegisters`.

## Integration Points
`hwasan.cpp` exports public `__hwasan_load*` and `__hwasan_store*` wrappers around these templates. `hwasan_memintrinsics.cpp` and interceptor macros also use `CheckAddressSized` for recoverable checking.

## Risks
This is extremely performance- and ABI-sensitive code. Trap encoding must stay synchronized with Linux signal decoding in `hwasan_linux.cpp`, and short-granule rules must match allocator/tagging semantics. Small mistakes here can create widespread false positives or let real invalid accesses pass silently.

## Test/Build Signals
Signals include architecture-conditional trap implementations for AArch64, x86_64, and RISC-V, plus `__builtin_unreachable()` on aborting paths. Successful runtime mismatch decoding on Linux/Fuchsia is an integration-level test of this header’s encoding rules.
