# Research: sources/linux/arch/x86/include/asm/sighandling.h

## Purpose
Provides a declaration-heavy architecture header for signal frame and context ABI. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `signal_fault`, `ia32_setup_frame`, `ia32_setup_rt_frame`, `x64_setup_rt_frame`, `x32_setup_rt_frame`, `prevent_single_step_upon_eretu`
- Notable macros/constants: `_ASM_X86_SIGHANDLING_H`, `FIX_EFLAGS`

## Control Flow
The header exposes entry points such as `signal_fault`, `ia32_setup_frame`, `ia32_setup_rt_frame`, `x64_setup_rt_frame`, `x32_setup_rt_frame` that other x86 code calls as part of its runtime path. Inline helpers like `prevent_single_step_upon_eretu` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SIGHANDLING_H`, `FIX_EFLAGS` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/compiler.h`, `linux/ptrace.h`, `linux/signal.h`, `asm/processor-flags.h`

## Integration Points
- Acts as the call boundary for implementation units that provide `signal_fault`, `ia32_setup_frame`, `ia32_setup_rt_frame`, `x64_setup_rt_frame`.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sighandling.h is included.
- Link/build signal: providers and callers of `signal_fault`, `ia32_setup_frame`, `ia32_setup_rt_frame`, `x64_setup_rt_frame` must still agree on prototypes and calling convention.
