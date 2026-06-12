# Research: sources/linux/arch/riscv/include/asm/word-at-a-time.h

## Purpose
Provides RISC-V architecture-specific definitions for `word-at-a-time.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `has_zero`, `prep_zero_mask`, `create_zero_mask`, `find_zero`, `load_unaligned_zeropad`.
- Key types or ABI containers include `struct word_at_a_time`.
- Notable constants or macros include `_ASM_RISCV_WORD_AT_A_TIME_H`, `WORD_AT_A_TIME_CONSTANTS`, `zero_bytemask`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `has_zero`, `prep_zero_mask`, `create_zero_mask`, `find_zero`, `load_unaligned_zeropad` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_DCACHE_WORD_ACCESS` select variants.

## Dependencies
- Explicit includes: `asm/asm-extable.h`, `linux/bitops.h`, `linux/wordpart.h`.
- Compile-time behavior is gated by `CONFIG_DCACHE_WORD_ACCESS`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `word-at-a-time.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `word-at-a-time.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_DCACHE_WORD_ACCESS` is enabled and the corresponding RISC-V code paths are compiled or exercised.
