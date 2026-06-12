# Research: sources/linux/arch/x86/include/asm/cpuid/types.h

## Purpose
Defines typed register-index enums, leaf-specific unions, and descriptor-table metadata for structured CPUID parsing.

## Important APIs/Data Structures
Important types or enums: `cpuid_regs`, `cpuid_regs_idx`, `leaf_0x2_reg`, `leaf_0x2_regs`, `_cache_table_type`, `cpuid_0x2_table`, `_tlb_table_type`, `leaf_0x2_table`. Notable macros/constants: `_ASM_X86_CPUID_TYPES_H`, `CPUID_LEAF_MWAIT`, `CPUID_LEAF_DCA`, `CPUID_LEAF_XSTATE`, `CPUID_LEAF_TSC`, `CPUID_LEAF_FREQ`, `CPUID_LEAF_TILE`, `__TLB_TABLE_TYPE_BEGIN`, `TLB_0x63_2M_4M_ENTRIES`.

## Control Flow
There is no executable control flow; typed tables and enums constrain how `cpuid/api.h` interprets returned register blocks.

## Dependencies
Direct dependencies are `linux/build_bug.h`, `linux/types.h`. These headers provide the types, config knobs, compiler barriers, or adjacent architecture facilities that this interface builds on.

## Integration Points
Integration is compile-time oriented: surrounding x86 code includes this file to pick up symbolic constants, feature flags, or layout rules tied to raw CPU identification and leaf parsing.

## Risks
If these layouts drift from architectural encoding, any typed CPUID parser built on them reports incorrect cache/TLB capabilities.

## Test/Build Signals
Relevant signals are compile-time coupling to 2 include(s), 9 macro/constant definition(s), header size of about 128 line(s). In practice, confidence comes from successful architecture builds that include this header and from any subsystem tests that execute the exposed paths.
