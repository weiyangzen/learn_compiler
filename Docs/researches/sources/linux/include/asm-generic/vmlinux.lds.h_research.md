# Research: sources/linux/include/asm-generic/vmlinux.lds.h

## Purpose
Defines the common linker-script macro library used to assemble the kernel image layout: text, init, rodata, data, percpu, BSS, debug, notes, tables, and discard sections.

## Important APIs/Data Structures
Important macros/constants include `LOAD_OFFSET`, `NOTES_HEADERS`, `NOTES_HEADERS_RESTORE`, `RO_EXCEPTION_TABLE`, `ALIGN_FUNCTION`, `TEXT_MAIN`, `DATA_MAIN`, `SDATA_MAIN`, `RODATA_MAIN`, `BSS_MAIN`, `SBSS_MAIN`, `STRUCT_ALIGNMENT`, `STRUCT_ALIGN`, `SCHED_DATA`.

## Control Flow
Control is entirely linker/preprocessor driven. Architecture linker scripts expand these macros inside `SECTIONS`; configuration symbols select optional fragments for ftrace, CFI, exception tables, init/exit retention, kprobes, jump labels, BTF, kallsyms, alternatives, and debug data.

## Dependencies
Direct includes are `asm-generic/codetag.lds.h`. Configuration-sensitive paths mention `CONFIG_FUNCTION_ALIGNMENT`, `CONFIG_HAVE_DYNAMIC_FTRACE_NO_PATCHABLE`, `CONFIG_ARCH_SUPPORTS_CFI`, `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_TRACER`, `CONFIG_TRACE_BRANCH_PROFILING`, `CONFIG_PROFILE_ALL_BRANCHES`, `CONFIG_KPROBES`, `CONFIG_FUNCTION_ERROR_INJECTION`, `CONFIG_EVENT_TRACING`.

## Integration Points
Included by architecture `vmlinux.lds.S` files and consumed by the kernel build, module tooling, runtime init-freeing logic, tracing, exception handling, and boot loaders that inspect ELF headers.

## Risks
Section ordering and symbol boundaries are ABI-like contracts. Misplacing init, rodata, exception, percpu, or discard fragments can break boot, memory permissions, hotpatching, tracing, module lookup, or debug metadata.

## Test/Build Signals
The best signals are successful `vmlinux` links across configs, sane `readelf` section/program headers, boot tests, ftrace/kprobe/jump-label selftests, and absence of orphan-section warnings.
