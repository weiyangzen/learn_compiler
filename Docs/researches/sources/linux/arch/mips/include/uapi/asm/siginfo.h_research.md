# Research: sources/linux/arch/mips/include/uapi/asm/siginfo.h

## Purpose
Defines the MIPS user ABI adjustments around `siginfo_t`, primarily the `__ARCH_SIGEV_PREAMBLE_SIZE` contract and the IRIX-compatible `si_code` values used for asynchronous notification delivery.

## Important APIs/Data Structures
Key items are `__ARCH_SIGEV_PREAMBLE_SIZE`, `__ARCH_HAS_SWAPPED_SIGINFO`, and the MIPS overrides for `SI_ASYNCIO`, `SI_TIMER`, and `SI_MESGQ` layered on top of `asm-generic/siginfo.h`.

## Control Flow
The header first advertises architecture traits, then imports the generic signal-info layout, and finally rewrites selected `si_code` constants so user space and the kernel agree on MIPS-specific encodings.

## Dependencies
Depends directly on `asm-generic/siginfo.h` and on the rest of the UAPI signal ABI that consumes `siginfo_t` payload sizing and `si_code` numbering.

## Integration Points
Integrated by libc headers, signal delivery code, timer/AIO/message-queue users, and any compatibility layer that serializes or decodes `siginfo_t` across the syscall boundary.

## Risks
Changing any constant here is an ABI break. The swapped-siginfo declaration and negative `si_code` values must stay aligned with kernel signal frame layout and userspace expectations built around IRIX-compatible numbering.

## Test/Build Signals
Build signal is mainly inclusion from userspace-visible headers; there is no executable logic here. Validation comes from successful kernel/userspace header compilation and from signal/timer ABI tests that inspect `siginfo_t` fields.
