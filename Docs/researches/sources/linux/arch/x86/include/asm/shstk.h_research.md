# Research: sources/linux/arch/x86/include/asm/shstk.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `task_struct`, `ksignal`, `thread_shstk`
- Functions/helpers surfaced here: `shstk_prctl`, `reset_thread_features`, `shstk_free`, `setup_signal_shadow_stack`, `restore_signal_shadow_stack`, `shstk_update_last_frame`, `shstk_is_enabled`, `shstk_pop`, `shstk_push`, `shstk_alloc_thread_stack`
- Notable macros/constants: `_ASM_X86_SHSTK_H`

## Control Flow
The header exposes entry points such as `shstk_prctl`, `reset_thread_features`, `shstk_free`, `setup_signal_shadow_stack`, `restore_signal_shadow_stack` that other x86 code calls as part of its runtime path. Inline helpers like `shstk_prctl`, `reset_thread_features`, `shstk_alloc_thread_stack`, `shstk_free`, `setup_signal_shadow_stack` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SHSTK_H` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`
- Data/type definitions referenced directly: `task_struct`, `ksignal`, `thread_shstk`

## Integration Points
- Acts as the call boundary for implementation units that provide `shstk_prctl`, `reset_thread_features`, `shstk_free`, `setup_signal_shadow_stack`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `task_struct`, `ksignal`, `thread_shstk`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere shstk.h is included.
- Link/build signal: providers and callers of `shstk_prctl`, `reset_thread_features`, `shstk_free`, `setup_signal_shadow_stack` must still agree on prototypes and calling convention.
