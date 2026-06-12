# Research: sources/llvm-project/libunwind/src/CompactUnwinder.hpp

## Purpose
This implementation header performs virtual stack unwinding from Mach-O compact unwind encodings for x86, x86_64, and arm64 targets.

## Important APIs/Data Structures
It defines `EXTRACT_BITS` and architecture-specific template classes `CompactUnwinder_x86`, `CompactUnwinder_x86_64`, and `CompactUnwinder_arm64`. Each class exposes `stepWithCompactEncoding` and private helpers for frame-based and frameless unwind modes.

## Control Flow
Each `stepWithCompactEncoding` switches on the mode bits from `compact_unwind_encoding_t`. Frame modes restore saved nonvolatile registers from frame-pointer-relative locations, then restore old frame pointer, stack pointer, and instruction pointer. Frameless modes decode stack size/register permutations, restore saved registers from stack slots, and advance IP/SP from the return address. Arm64 handles frame and frameless modes, including link-register ordering for pointer authentication semantics.

## Dependencies
The file includes public `libunwind.h`, Mach-O compact unwind encodings, `Registers.hpp`, and `libunwind_ext.h`. It depends on architecture register classes and constants such as `UNW_X86_64_REG_RBX` and `UNW_AARCH64_X19`.

## Integration Points
Higher-level unwind cursor logic calls these helpers when compact unwind metadata is available. `compact_unwind_encoding.h` defines the bit masks consumed here, and `AddressSpace` supplies memory reads.

## Risks
Invalid compact encodings abort rather than returning recoverable errors. Permutation decoding is duplicated for x86 and x86_64 and must match linker/compiler encoding exactly. Pointer-authenticated arm64 unwinding depends on setting SP and IP in the correct order.

## Test/Build Signals
Mach-O compact unwind runtime tests on i386, x86_64, and arm64 are the strongest validation. Build coverage depends on target macros from `__libunwind_config.h`.
