# Research: sources/linux/arch/riscv/include/asm/string.h

## Purpose
Provides RISC-V architecture-specific definitions for `string.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `strcmp`, `strlen`, `strncmp`, `strnlen`.
- Notable constants or macros include `_ASM_RISCV_STRING_H`, `__HAVE_ARCH_MEMSET`, `__HAVE_ARCH_MEMCPY`, `__HAVE_ARCH_MEMMOVE`, `__HAVE_ARCH_STRCMP`, `__HAVE_ARCH_STRLEN`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `strcmp`, `strlen`, `strncmp`, `strnlen` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN` select variants.

## Dependencies
- Explicit includes: `linux/types.h`, `linux/linkage.h`.
- Compile-time behavior is gated by `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `string.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `string.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_KASAN_GENERIC`, `CONFIG_KASAN_SW_TAGS`, `CONFIG_KASAN` is enabled and the corresponding RISC-V code paths are compiled or exercised.
