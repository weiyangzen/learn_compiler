# Research: sources/linux/arch/s390/boot/ipl_parm.c

## Purpose
This file owns early boot parameter ingestion on s390. It captures the IPL parameter block from firmware, builds the initial command line from the parmarea plus optional IPL payload fields, and parses early options that affect memory limits, KASLR, logging, facilities, CMMA, protected virtualization, and decompressor behavior.

## Important APIs/Data Structures
Important persistent data includes parmarea in the .parmarea section, early_command_line, ipl_block plus ipl_block_valid, __kaslr_enabled, cmma_flag, zlib_dfltcc_support, vmalloc_size, memory_limit, and vmalloc_size_set. Externally visible functions are store_ipl_parmblock, is_ipl_block_dump, setup_boot_command_line, and parse_boot_command_line. Important helper routines include __diag308, ipl_block_get_ascii_scpdata, append_ipl_block_parm, modify_fac_list, and the local command_line_buf parser workspace.

## Control Flow
store_ipl_parmblock uses DIAG 0x308 to fetch the IPL block and marks it valid only for supported versions. setup_boot_command_line normalizes the architectural parmarea command line, converts EBCDIC if needed, and appends VM or SCP-derived parameters from the IPL block when allowed. parse_boot_command_line then tokenizes the string and applies recognized early parameters one by one, updating globals that later drive memory sizing, facility masking, KASLR enablement, logging, stack protector debugging, and protected-virtualization policy.

## Dependencies
It depends on boot string and cmdline helpers, EBCDIC conversion, facility bit manipulation, asm setup and page constants, and on wrapper-imported VM parameter extraction via ipl_block_get_ascii_vmparm. It also consumes protected-virtualization state and several boot globals declared in boot.h.

## Integration Points
startup_kernel calls store_ipl_parmblock, uv_query_info, setup_boot_command_line, and parse_boot_command_line very early, before memory topology and KASLR choices are finalized. Downstream consumers include startup.c, kaslr.c, physmem_info.c, stack protector code, and the SCLP/printk paths that honor the parsed logging settings.

## Risks
This file directly translates firmware data and user-supplied boot parameters into early global state, so parsing bugs can alter memory limits, disable protection features, or mis-handle dump modes before safer subsystems exist. Another risk is that its facility-masking logic can intentionally remove hardware capabilities, which makes error reporting and validation crucial.

## Test/Build Signals
Build signals are broad because many boot globals originate here. Runtime signals include correct reproduction of the kernel command line in diagnostics, expected reactions to mem=, vmalloc=, nokaslr, bootdebug, and prot_virt options, and successful detection of dump-mode IPL blocks through is_ipl_block_dump.
