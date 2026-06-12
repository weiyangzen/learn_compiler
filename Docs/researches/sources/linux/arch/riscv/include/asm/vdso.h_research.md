# Research: sources/linux/arch/riscv/include/asm/vdso.h

## Purpose
Defines the RISC-V vDSO-side interface for `vdso.h`, where kernel-exported fast paths are shared with userspace stubs.

## Important APIs/Data Structures
- Notable constants or macros include `_ASM_RISCV_VDSO_H`, `__VDSO_PAGES`, `VDSO_SYMBOL`, `COMPAT_VDSO_SYMBOL`.

## Control Flow
There is no standalone runtime body here. The file influences later control flow by defining macros, types, and compile-time switches that other RISC-V code expands.

## Dependencies
- Explicit includes: `generated/vdso-offsets.h`, `generated/vdso-cfi-offsets.h`, `generated/compat_vdso-offsets.h`.
- Compile-time behavior is gated by `CONFIG_MMU`, `CONFIG_RISCV_USER_CFI`, `CONFIG_COMPAT`.

## Integration Points
Integrated with the RISC-V vDSO build and with userspace fast paths such as time or random-number helpers. The kernel and vDSO images must agree on these definitions exactly.

## Risks
vDSO contracts are brittle because they cross the kernel/userspace boundary without a syscall. Mismatched structures, unsupported instructions, or bad fallback assumptions usually surface as subtle userspace breakage.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_MMU`, `CONFIG_RISCV_USER_CFI`, `CONFIG_COMPAT` is enabled and the corresponding RISC-V code paths are compiled or exercised.
