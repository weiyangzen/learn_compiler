# Research: sources/linux/tools/arch/arm64/include/uapi/asm/bitsperlong.h

## Purpose
- Defines arm64 UAPI word-size selection for Linux tools, fixing `__BITS_PER_LONG` at 64 bits.

## Important APIs/Data Structures
- `__BITS_PER_LONG 64` exposes the ABI long width for arm64 tools.
- The header includes `<asm-generic/bitsperlong.h>` for generic derived definitions.

## Control Flow
- No runtime control flow exists; the preprocessor selects constants according to compiler/ABI macros.
- Generic derived definitions are included after the architecture has supplied `__BITS_PER_LONG`.

## Dependencies
- Depends on architecture compiler macros and `<asm-generic/bitsperlong.h>`.
- Consumers depend on this header through UAPI type and syscall structures.

## Integration Points
- Used by Linux tools UAPI headers to size longs, masks, and ABI-visible structures correctly.
- Part of the architecture include overlay used when building tools outside the target kernel.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- A wrong long-width value corrupts ABI structure layout and syscall argument decoding.
- Cross-compilation builds are especially sensitive to compiler predefined macros.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- ABI-sensitive consumers should show correct structure sizes for the selected architecture.
