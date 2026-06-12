# Research: sources/linux/arch/hexagon/include/asm/thread_info.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/hexagon/include/asm/thread_info.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `_ASM_THREAD_INFO_H`, `THREAD_SHIFT`, `THREAD_SIZE`, and `THREAD_SIZE_ORDER`.

## Important APIs/Data Structures
Primary callable surface: `asm`. Important types or declarations: `struct thread_info`, `struct task_struct`, and `struct pt_regs`. Important constants/macros: `_ASM_THREAD_INFO_H`, `THREAD_SHIFT`, `THREAD_SIZE`, `THREAD_SIZE_ORDER`, `INIT_THREAD_INFO`, `qqstr`, `qstr`, `QUOTED_THREADINFO_REG`, `current_thread_info`, and `TIF_SYSCALL_TRACE`. Direct dependencies exposed in the file include `asm/processor.h`, `asm/registers.h`, `asm/page.h`, and `asm/asm-offsets.h`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Header-level dependencies: `asm/processor.h`, `asm/registers.h`, `asm/page.h`, and `asm/asm-offsets.h`.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `_ASM_THREAD_INFO_H`, `THREAD_SHIFT`, `THREAD_SIZE`, and `THREAD_SIZE_ORDER` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
