# Research: sources/linux/arch/loongarch/include/asm/module.lds.h

## Purpose
Defines the LoongArch-side contract for module linker script fragments. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- The file is mostly a narrow ABI surface: include guards, includes, and architecture constants rather than many callable APIs.

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- Dependencies are mostly implicit kernel compile-time context: LoongArch types, core mm/irq helpers, and the consumers that include this header.

## Integration Points
Integrated by the loader and toolchain-facing kernel subsystems: ELF binary loading, module relocation, unwinding metadata, and architecture-specific linker output all consume this contract.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Signals come from successful kernel/module linking, ELF binary launch on LoongArch, module load/unload, and unwind metadata generation without relocation errors.
