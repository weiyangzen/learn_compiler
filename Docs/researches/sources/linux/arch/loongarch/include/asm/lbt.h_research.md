# Research: sources/linux/arch/loongarch/include/asm/lbt.h

## Purpose
Defines the LoongArch-side contract for Loongson binary translation state. The file comment highlights author: qi hu <huqi@loongson.cn> huacai chen <chenhuacai@loongson.cn> copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- functions/hooks: is_lbt_enabled, is_lbt_owner, enable_lbt, disable_lbt, __own_lbt, own_lbt_inatomic, own_lbt, lose_lbt_inatomic, lose_lbt, init_lbt

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as is_lbt_enabled, is_lbt_owner, enable_lbt, disable_lbt, __own_lbt, own_lbt_inatomic. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <asm/cpu.h>, <asm/current.h>, <asm/loongarch.h>, <asm/processor.h>
- configuration toggles referenced directly: CONFIG_CPU_HAS_LBT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_CPU_HAS_LBT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
