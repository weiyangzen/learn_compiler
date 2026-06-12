# Research: sources/linux/arch/loongarch/include/asm/cpu-features.h

## Purpose
Defines the LoongArch-side contract for runtime CPU feature predicates. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited derived from mips: copyright (c) 2003, 2004 ralf baechle copyright (c) 2004 maciej w. rozycki.

## Important APIs/Data Structures
- macros/constants: cpu_opt, cpu_has, cpu_has_loongarch, cpu_has_loongarch32, cpu_has_loongarch64, cpu_has_cpucfg, cpu_has_lam, cpu_has_lam_bh, cpu_has_scq, cpu_has_ual

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <asm/cpu.h>, <asm/cpu-info.h>
- configuration toggles referenced directly: CONFIG_32BIT, CONFIG_64BIT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_32BIT, CONFIG_64BIT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
