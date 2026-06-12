# Research: sources/linux/arch/x86/include/uapi/asm/siginfo.h

## Purpose
Provides the x86-specific `siginfo` clock type alignment override on top of generic signal-info definitions.

## Important APIs/Data Structures
The local API is `typedef long long __kernel_si_clock_t __attribute__((aligned(4)))` after inclusion of `<asm-generic/siginfo.h>`.

## Control Flow
No runtime logic is present. The header ensures x86 signal-info layout uses the expected aligned clock field type.

## Dependencies
Depends on `asm-generic/siginfo.h`.

## Integration Points
Ensures `siginfo_t` layout compatibility for x86 userspace and kernel signal ABI.

## Risks
Alignment mismatches here would break `siginfo_t` structure layout and userspace signal decoding.

## Test/Build Signals
Build signal is successful UAPI compilation. Runtime signal is correct `siginfo_t` layout in delivered signals.
