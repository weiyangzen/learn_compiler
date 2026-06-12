# Research: sources/linux/arch/loongarch/include/asm/bootinfo.h

## Purpose
Defines the LoongArch-side contract for boot firmware and platform description. The file comment highlights copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: NR_WORDS
- structs: loongson_board_info, loongson_system_configuration
- functions/hooks: io_master, init_environ, memblock_init, platform_init, init_numa_memory, test_bit

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as io_master, init_environ, memblock_init, platform_init, init_numa_memory, test_bit. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- includes: <linux/types.h>, <asm/setup.h>
- externally provided symbols: init_environ, memblock_init, platform_init, init_numa_memory, efi_system_table, fw_arg2, b_info, loongson_sysconf

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
These interfaces describe platform or firmware contracts. If the data layout drifts from what boot firmware or platform code expects, failures usually appear very early and are difficult to recover from.

## Test/Build Signals
The baseline signal is successful inclusion in LoongArch kernel builds. Runtime confidence comes from the subsystems that include this header exercising the declared helpers or constants without compile-time mismatches.
