# Research: sources/linux/arch/x86/include/asm/spec-ctrl.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Functions/helpers surfaced here: `x86_virt_spec_ctrl`, `speculative_store_bypass_ht_init`, `speculation_ctrl_update`, `speculation_ctrl_update_current`, `ssbd_tif_to_spec_ctrl`, `stibp_tif_to_spec_ctrl`, `ssbd_spec_ctrl_to_tif`, `stibp_spec_ctrl_to_tif`, `ssbd_tif_to_amd_ls_cfg`, `__update_spec_ctrl`
- Notable macros/constants: `_ASM_X86_SPECCTRL_H_`
- External variables/state: `x86_amd_ls_cfg_base`, `x86_amd_ls_cfg_ssbd_mask`, `itlb_multihit_kvm_mitigation`

## Control Flow
The header exposes entry points such as `x86_virt_spec_ctrl`, `speculative_store_bypass_ht_init`, `speculation_ctrl_update`, `speculation_ctrl_update_current`, `x86_virt_spec_ctrl` that other x86 code calls as part of its runtime path. Inline helpers like `ssbd_tif_to_spec_ctrl`, `stibp_tif_to_spec_ctrl`, `ssbd_spec_ctrl_to_tif`, `stibp_spec_ctrl_to_tif`, `ssbd_tif_to_amd_ls_cfg` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `_ASM_X86_SPECCTRL_H_` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/thread_info.h`, `asm/nospec-branch.h`, `asm/msr.h`
- External state surfaced here: `x86_amd_ls_cfg_base`, `x86_amd_ls_cfg_ssbd_mask`, `itlb_multihit_kvm_mitigation`

## Integration Points
- Acts as the call boundary for implementation units that provide `x86_virt_spec_ctrl`, `speculative_store_bypass_ht_init`, `speculation_ctrl_update`, `speculation_ctrl_update_current`.
- Shares global architecture state such as `x86_amd_ls_cfg_base`, `x86_amd_ls_cfg_ssbd_mask`, `itlb_multihit_kvm_mitigation` across boot, scheduler, MM, or trap-handling code.

## Risks
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere spec-ctrl.h is included.
- Link/build signal: providers and callers of `x86_virt_spec_ctrl`, `speculative_store_bypass_ht_init`, `speculation_ctrl_update`, `speculation_ctrl_update_current` must still agree on prototypes and calling convention.
