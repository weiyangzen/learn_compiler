# Research: sources/linux/arch/x86/include/asm/thread_info.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`, `thread_info`
- Functions/helpers surfaced here: `arch_setup_new_exec`, `arch_within_stack_frames`
- Notable macros/constants: `_ASM_X86_THREAD_INFO_H`, `TOP_OF_KERNEL_STACK_PADDING`, `INIT_THREAD_INFO`, `HAVE_TIF_NEED_RESCHED_LAZY`, `HAVE_TIF_POLLING_NRFLAG`, `HAVE_TIF_SINGLESTEP`, `TIF_SSBD`, `TIF_SPEC_IB`, `TIF_SPEC_L1D_FLUSH`, `TIF_NEED_FPU_LOAD`, `TIF_NOCPUID`, `TIF_NOTSC`, ...

## Control Flow
The header exposes entry points such as `arch_setup_new_exec`, `arch_setup_new_exec` that other x86 code calls as part of its runtime path. Inline helpers like `arch_within_stack_frames` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_THREAD_INFO_H`, `TOP_OF_KERNEL_STACK_PADDING`, `INIT_THREAD_INFO`, `HAVE_TIF_NEED_RESCHED_LAZY` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/compiler.h`, `asm/page.h`, `asm/percpu.h`, `asm/types.h`, `asm/cpufeature.h`, `linux/atomic.h`, `asm/asm-offsets.h`, `asm-generic/thread_info_tif.h`
- Data/type definitions referenced directly: `task_struct`, `thread_info`

## Integration Points
- Specializes generic kernel infrastructure by layering x86-specific constants or inline behavior on top of `asm-generic` primitives.
- Acts as the call boundary for implementation units that provide `arch_setup_new_exec`, `arch_setup_new_exec`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`, `thread_info`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere thread_info.h is included.
- Link/build signal: providers and callers of `arch_setup_new_exec`, `arch_setup_new_exec` must still agree on prototypes and calling convention.
