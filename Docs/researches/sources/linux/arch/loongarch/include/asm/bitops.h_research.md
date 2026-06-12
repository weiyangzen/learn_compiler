# Research: sources/linux/arch/loongarch/include/asm/bitops.h

## Purpose
Provides the LoongArch arch wrapper for LoongArch bit operation helpers, mainly by selecting generic kernel support and exposing architecture-specific constants or type aliases.

## Important APIs/Data Structures
- The file is mostly a narrow ABI surface: include guards, includes, and architecture constants rather than many callable APIs.

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <linux/compiler.h>, <asm/barrier.h>, <asm-generic/bitops/ffs.h>, <asm-generic/bitops/fls.h>, <asm-generic/bitops/__ffs.h>, <asm-generic/bitops/__fls.h>, <asm-generic/bitops/builtin-ffs.h>, <asm-generic/bitops/builtin-fls.h>, <asm-generic/bitops/builtin-__ffs.h>, <asm-generic/bitops/builtin-__fls.h>, <asm-generic/bitops/ffz.h>, <asm-generic/bitops/fls64.h>
- configuration toggles referenced directly: CONFIG_32BIT_REDUCED, CONFIG_32BIT_STANDARD, CONFIG_64BIT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_32BIT_REDUCED, CONFIG_32BIT_STANDARD, CONFIG_64BIT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
