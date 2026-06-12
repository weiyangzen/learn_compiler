# Research: sources/linux/arch/x86/include/asm/tdx.h

## Purpose
Provides a declaration-heavy architecture header for Intel TDX guest/module interface. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `ve_info`, `tdx_module_args`, `tdx_td`, `page`, `tdx_vp`
- Functions/helpers surfaced here: `tdx_get_ve_info`, `tdx_handle_virt_exception`, `tdx_halt`, `tdx_early_handle_ve`, `tdx_mcall_get_report0`, `tdx_mcall_extend_rtmr`, `tdx_hcall_get_quote`, `__seamcall`, `__seamcall_ret`, `__seamcall_saved_ret`, `tdx_init`, `tdx_get_sysinfo`, ...
- Notable macros/constants: `_ASM_X86_TDX_H`, `TDX_ERROR`, `TDX_NON_RECOVERABLE`, `TDX_SW_ERROR`, `TDX_SEAMCALL_VMFAILINVALID`, `TDX_SEAMCALL_GP`, `TDX_SEAMCALL_UD`, `TDX_SUCCESS`, `TDX_RND_NO_ENTROPY`, `seamcall`, `seamcall_ret`, `seamcall_saved_ret`

## Control Flow
The header exposes entry points such as `tdx_get_ve_info`, `tdx_handle_virt_exception`, `tdx_halt`, `tdx_early_handle_ve`, `tdx_mcall_get_report0` that other x86 code calls as part of its runtime path. Inline helpers like `tdx_early_init`, `tdx_halt`, `tdx_early_handle_ve`, `tdx_kvm_hypercall`, `__seamcall_dirty_cache` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_TDX_H`, `TDX_ERROR`, `TDX_NON_RECOVERABLE`, `TDX_SW_ERROR` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/init.h`, `linux/bits.h`, `linux/mmzone.h`, `asm/errno.h`, `asm/ptrace.h`, `asm/trapnr.h`, `asm/shared/tdx.h`, `uapi/asm/mce.h`, `asm/tdx_global_metadata.h`, `linux/pgtable.h`, ...
- Data/type definitions referenced directly: `ve_info`, `tdx_module_args`, `tdx_td`, `page`, `tdx_vp`

## Integration Points
- Bridges kernel-internal code with a user-visible or virtualization ABI via included `uapi` definitions.
- Acts as the call boundary for implementation units that provide `tdx_get_ve_info`, `tdx_handle_virt_exception`, `tdx_halt`, `tdx_early_handle_ve`.
- Its type layouts are consumed across subsystem boundaries; notable structures include `ve_info`, `tdx_module_args`, `tdx_td`, `page`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere tdx.h is included.
- Link/build signal: providers and callers of `tdx_get_ve_info`, `tdx_handle_virt_exception`, `tdx_halt`, `tdx_early_handle_ve` must still agree on prototypes and calling convention.
- ABI signal: compat, virtualization, or userspace-facing build/tests should still match the declared layouts and constants.
