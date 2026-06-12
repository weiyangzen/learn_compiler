# Research: sources/linux/arch/nios2/kernel/vmlinux.lds.S

## Purpose
This assembly file implements architecture linker-script layout for the Nios II port, in code paths that run before normal C services or directly on exception entry.

## Important APIs/Data Structures
- Primary assembly entry points include `_start`.
- The file is built around dependencies from `<asm/page.h>`, `<asm-generic/vmlinux.lds.h>`, `<asm/cache.h>`, `<asm/thread_info.h>`.

## Control Flow
- Execution enters through `_start` and then follows assembly labels and saved-register conventions rather than C call frames.

## Dependencies
- Direct include dependencies are `<asm/page.h>`, `<asm-generic/vmlinux.lds.h>`, `<asm/cache.h>`, `<asm/thread_info.h>`.
- Compile-time behavior is gated by configuration symbols like `CONFIG_NIOS2_MEM_BASE`, `CONFIG_NIOS2_KERNEL_REGION_BASE`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- The file encodes architecture-specific assumptions that are easy to break if callers, assembly layouts, or generated offsets change underneath it.
- Assembly changes here execute before much diagnostic infrastructure exists, so failures often surface as boot hangs or opaque exception loops.

## Test/Build Signals
- Build behavior changes under configuration guards such as `CONFIG_NIOS2_MEM_BASE`, `CONFIG_NIOS2_KERNEL_REGION_BASE`.
- Assembler output should export entry symbols such as `_start`.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
