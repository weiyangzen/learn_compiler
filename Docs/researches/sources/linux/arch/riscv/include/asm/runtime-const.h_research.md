# Research: sources/linux/arch/riscv/include/asm/runtime-const.h

## Purpose
Implements runtime-patched constants by emitting placeholder instruction sequences and fixup tables that can be rewritten after feature detection.

## Important APIs/Data Structures
- Callable helpers and entry points include `__runtime_fixup_caches`, `__runtime_fixup_32`, `__runtime_fixup_ptr`, `__runtime_fixup_shift`, `runtime_const_fixup`.
- Notable constants or macros include `_ASM_RISCV_RUNTIME_CONST_H`, `runtime_const_ptr`, `RISCV_RUNTIME_CONST_64_PREAMBLE`, `RISCV_RUNTIME_CONST_64_BASE`, `RISCV_RUNTIME_CONST_64_ZBA`, `RISCV_RUNTIME_CONST_64_ZBKB`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `__runtime_fixup_caches`, `__runtime_fixup_32`, `__runtime_fixup_ptr`, `__runtime_fixup_shift`, `runtime_const_fixup` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_32BIT`, `CONFIG_RISCV_ISA_ZBA`, `CONFIG_TOOLCHAIN_HAS_ZBA`, `CONFIG_RISCV_ISA_ZBKB` select variants.

## Dependencies
- Explicit includes: `asm/asm.h`, `asm/alternative.h`, `asm/cacheflush.h`, `asm/insn-def.h`, `linux/memory.h`, `asm/text-patching.h`, `linux/uaccess.h`.
- Compile-time behavior is gated by `CONFIG_32BIT`, `CONFIG_RISCV_ISA_ZBA`, `CONFIG_TOOLCHAIN_HAS_ZBA`, `CONFIG_RISCV_ISA_ZBKB`.

## Integration Points
Consumed by neighboring `arch/riscv` code that needs `runtime-const.h`-specific architecture definitions.

## Risks
The risk profile is architecture drift: if `runtime-const.h` stops matching the code that consumes it, behavior fails in ways that are often configuration-specific and difficult to detect early.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_32BIT`, `CONFIG_RISCV_ISA_ZBA`, `CONFIG_TOOLCHAIN_HAS_ZBA`, `CONFIG_RISCV_ISA_ZBKB` is enabled and the corresponding RISC-V code paths are compiled or exercised.
