# Research: sources/linux/arch/nios2/kernel/head.S

## Purpose
This assembly file implements reset-time and early boot assembly startup for the Nios II port, in code paths that run before normal C services or directly on exception entry.

## Important APIs/Data Structures
- Primary assembly entry points include `_start`, `exception_handler_hook`, `fast_handler`, `fast_handler_end`.
- The file is built around dependencies from `<linux/init.h>`, `<linux/linkage.h>`, `<asm/thread_info.h>`, `<asm/processor.h>`, `<asm/cache.h>`, `<asm/page.h>`.

## Control Flow
- Execution enters through `_start`, `exception_handler_hook`, `fast_handler`, `fast_handler_end` and then follows assembly labels and saved-register conventions rather than C call frames.

## Dependencies
- Direct include dependencies are `<linux/init.h>`, `<linux/linkage.h>`, `<asm/thread_info.h>`, `<asm/processor.h>`, `<asm/cache.h>`, `<asm/page.h>`, `<asm/asm-offsets.h>`, `<asm/asm-macros.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- Its externally visible behavior is coupled to the MM, trap, and ABI support code elsewhere in `sources/linux/arch/nios2/mm/` and `sources/linux/arch/nios2/kernel/`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Assembly changes here execute before much diagnostic infrastructure exists, so failures often surface as boot hangs or opaque exception loops.

## Test/Build Signals
- Assembler output should export entry symbols such as `_start`, `exception_handler_hook`, `fast_handler`, `fast_handler_end`.
- The strongest runtime signal is a clean boot plus stable exception, syscall, and signal behavior on the target architecture.
