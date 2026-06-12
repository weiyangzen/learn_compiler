# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_x86_64_with_base_shared.cpp

## Purpose
This implementation provides shared x86 and x86_64 register metadata helpers used by register tables that expose x86 aliases and x86_64 segment-base registers. It centralizes contained/invalidation lists and lazily initialized range/count summaries.

## Important APIs/data structures
The file defines all static arrays declared on `RegisterInfos_x86_64_with_base_shared`, including contained lists for base registers and invalidation lists for aliases such as `rax/eax/ax/ah/al`. It also implements `RegInfo &GetRegInfoShared(llvm::Triple::ArchType arch_type, bool with_base)`.

## Control flow
Static arrays are initialized at load time. `GetRegInfoShared` switches on `llvm::Triple::x86` or `x86_64`; for x86_64 it branches on `with_base`. Each case uses `std::call_once` to fill a static `RegInfo` with counts, first/last ranges, debug-register starts, and flags register number. Unsupported architecture asserts and returns an invalid static object.

## Dependencies
Dependencies include `RegisterInfos_x86_64_with_base_shared.h`, `lldb/lldb-defines.h`, `<mutex>`, x86 LLDB enum constants, and `llvm::Triple`. The with-base path must match the enum namespace in `lldb-x86-register-enums.h`.

## Integration points
Register context classes use contained/invalidate arrays to keep pseudo-register cache state coherent. `GetRegInfoShared` gives architecture-neutral code a compact summary for register-set construction, AVX handling, FPR ranges, and flags lookup.

## Risks
The arrays are hand-written and easy to desynchronize from enum additions. `assert(false)` in the default case catches misuse only in assert-enabled builds. Static initialization is thread-safe for `RegInfo` but the returned references are mutable, so callers should treat them as read-only.

## Test/build signals
Builds catch missing enum names. Runtime tests should validate alias invalidation for all GPRs and ST/MM aliases, compare `RegInfo` ranges against table counts, and exercise both x86_64 with-base and without-base paths.
