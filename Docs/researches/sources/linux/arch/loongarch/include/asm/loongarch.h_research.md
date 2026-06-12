# Research: sources/linux/arch/loongarch/include/asm/loongarch.h

## Purpose
Defines the LoongArch-side contract for core LoongArch CSR/ISA constants. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: read_cpucfg, REG_ZERO, REG_RA, REG_TP, REG_SP, REG_A0, REG_A1, REG_A2, REG_A3, REG_A4
- functions/hooks: rdtime_h, rdtime_l, rdtime_d, get_csr_cpuid, csr_any_send, read_csr_excode, write_csr_index, read_csr_pagesize, write_csr_pagesize, read_csr_tlbrefill_pagesize
- inline ISA operations: rdtimeh.w, rdtimel.w, rdtime.d

## Control Flow
Control flow is mostly compile-time construction of instruction fields and CSR encodings. Runtime users feed immediates, registers, or bitfields into these helpers and then consume the generated machine words or register values elsewhere.

## Dependencies
- includes: <linux/bits.h>, <linux/linkage.h>, <linux/types.h>, <larchintrin.h>
- configuration toggles referenced directly: CONFIG_32BIT, CONFIG_64BIT, CONFIG_PAGE_SIZE_4KB, CONFIG_PAGE_SIZE_16KB, CONFIG_PAGE_SIZE_64KB, CONFIG_AS_HAS_FCSR_CLASS

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
Instruction encodings and patch sites are architecture-specific. A small constant or field error can turn a legitimate patch or trap into invalid control flow.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_32BIT, CONFIG_64BIT, CONFIG_PAGE_SIZE_4KB, CONFIG_PAGE_SIZE_16KB, CONFIG_PAGE_SIZE_64KB, CONFIG_AS_HAS_FCSR_CLASS. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
