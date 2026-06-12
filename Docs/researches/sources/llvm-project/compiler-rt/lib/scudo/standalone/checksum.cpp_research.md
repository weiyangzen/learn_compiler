# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/checksum.cpp

## Purpose
This source selects Scudo checksum hardware support at runtime and defines the global checksum algorithm default.

## Important APIs/Data Structures
It defines `Checksum HashAlgorithm = Checksum::BSD` and implements `hasHardwareCRC32()` for x86/x86_64, ARM/AArch64, LoongArch, and a default false fallback. x86 uses CPUID vendor and SSE4.2 checks; ARM uses Fuchsia CPU features or `getauxval`; LoongArch uses HWCAP bits.

## Control Flow
Preprocessor branches compile the architecture-specific implementation. Each implementation queries CPU or OS feature state and returns whether Scudo can safely use hardware CRC32 instructions.

## Dependencies
It depends on `checksum.h`, `atomic_helpers.h`, `chunk.h`, architecture headers such as `<cpuid.h>`, `<sys/auxv.h>`, or Zircon feature headers, and platform macros.

## Integration Points
`chunk.h` uses checksum selection to validate chunk headers. Runtime initialization can switch `HashAlgorithm` to hardware CRC when `hasHardwareCRC32()` is true and compiled support exists.

## Risks
Incorrect feature detection can execute unsupported instructions or miss available acceleration. Vendor and HWCAP constants must stay current for supported architectures.

## Test/Build Signals
Architecture-specific builds plus Scudo chunk/checksum tests indicate hardware detection compiles and returns safe values on target hosts.
