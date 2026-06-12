# Research: sources/linux/arch/powerpc/include/asm/vdso.h

## Purpose
PowerPC VDSO layout and symbol-offset helpers shared by C and assembly VDSO code.

## Important APIs/Data Structures
Key callable entry points include `vdso_getcpu_init`. Important compile-time constants/macros include `_ASM_POWERPC_VDSO_H`, `VDSO_VERSION_STRING`, `__VDSO_PAGES`, `VDSO64_SYMBOL`, `VDSO32_SYMBOL`, `V_FUNCTION_BEGIN`, `V_FUNCTION_END`, `V_LOCAL_FUNC`. Its direct include surface ties it to `generated/vdso64-offsets.h`, `generated/vdso32-offsets.h`. The exported layout is consumed both by kernel build steps and by user-visible VDSO runtime code, so symbol offsets and shared data fields matter more than large function bodies.

## Control Flow
The file mainly shapes build-time and runtime VDSO flow. Build steps generate symbol offsets or shared data layouts, kernel setup populates those fields, and user-space fast paths later consume the same layout to avoid a syscall.

## Dependencies
Direct include dependencies are `generated/vdso64-offsets.h`, `generated/vdso32-offsets.h`. Conditional compilation is visibly shaped by `CONFIG_PPC64`, `CONFIG_VDSO32`. The VDSO headers depend on generated offset headers and on user-visible ABI stability, because both kernel code and mapped user-space code consume the same published layout.

## Integration Points
The kernel VDSO build, shared data setup, and mapped user-space helpers all converge on these definitions, which form part of the stable kernel-to-user interface.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. Any ABI drift between generated offsets, shared data, and user-visible code can break VDSO fast paths in ways that only appear on particular kernels, toolchains, or compat modes.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC64`, `CONFIG_VDSO32`. Signals include generated offset headers matching the mapped VDSO image, correct fast-path symbol resolution, and user-space time/syscall capability reads behaving as expected. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `vdso_getcpu_init`.
