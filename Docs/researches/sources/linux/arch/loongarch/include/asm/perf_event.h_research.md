# Research: sources/linux/arch/loongarch/include/asm/perf_event.h

## Purpose
Defines the LoongArch-side contract for perf register snapshot helpers. The file comment highlights author: huacai chen <chenhuacai@loongson.cn> copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: __LOONGARCH_PERF_EVENT_H__, perf_arch_bpf_user_pt_regs, perf_arch_fetch_caller_regs

## Control Flow
There is little executable flow in this header. Its main effect is to shape how other LoongArch code compiles, what constants it uses, and which externally implemented helpers it is allowed to call.

## Dependencies
- includes: <asm/ptrace.h>

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
