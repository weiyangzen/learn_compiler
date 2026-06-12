# Research: sources/linux/arch/x86/include/asm/sev.h

## Purpose
Provides a declaration-heavy architecture header for AMD SEV/SNP guest-host communication. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `boot_params`, `es_fault_info`, `pt_regs`, `es_em_ctxt`, `insn`, `cc_blob_sev_info`, `real_mode_header`, `snp_cpuid_fn`, ...
- Enums: `es_result`, `stack_type`, `msg_type`, `aead_algo`, `psc_op`
- Functions/helpers surfaced here: `do_vc_no_ghcb`, `vc_no_ghcb`, `vc_boot_ghcb`, `handle_vc_boot_ghcb`, `__sev_es_ist_enter`, `__sev_es_ist_exit`, `sev_es_setup_ap_jump_table`, `__sev_es_nmi_complete`, `sev_enable`, `setup_ghcb`, `snp_register_ghcb_early`, `snp_set_memory_shared`, ...
- Notable macros/constants: `__ASM_ENCRYPTED_STATE_H`, `GHCB_PROTOCOL_MIN`, `GHCB_PROTOCOL_MAX`, `GHCB_DEFAULT_USAGE`, `VMGEXIT`, `CC_BLOB_SEV_HDR_MAGIC`, `SNP_CPUID_COUNT_MAX`, `PVALIDATE_FAIL_SIZEMISMATCH`, `PVALIDATE_FAIL_NOUPDATE`, `RMPUPDATE_FAIL_OVERLAP`, `PSMASH_FAIL_INUSE`, `RMP_PG_SIZE_4K`, ...
- External variables/state: `snp_vmpl`, `ghcb_version`, `boot_ghcb`, `sev_snp_needs_sfw`

## Control Flow
The header exposes entry points such as `do_vc_no_ghcb`, `vc_no_ghcb`, `vc_boot_ghcb`, `handle_vc_boot_ghcb`, `__sev_es_ist_enter` that other x86 code calls as part of its runtime path. Inline helpers like `lower_bits`, `sev_es_ist_enter`, `sev_es_ist_exit`, `sev_es_nmi_complete`, `rmpadjust` encode the fast path directly in callers, so control flow is partly compiled into each include site rather than funneled through one C file. Macro definitions such as `__ASM_ENCRYPTED_STATE_H`, `GHCB_PROTOCOL_MIN`, `GHCB_PROTOCOL_MAX`, `GHCB_DEFAULT_USAGE` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/types.h`, `linux/sev-guest.h`, `asm/insn.h`, `asm/sev-common.h`, `asm/coco.h`, `asm/set_memory.h`, `asm/svm.h`
- Data/type definitions referenced directly: `boot_params`, `es_fault_info`, `pt_regs`, `es_em_ctxt`, `insn`, `cc_blob_sev_info`, `real_mode_header`, `snp_cpuid_fn`, ...
- External state surfaced here: `snp_vmpl`, `ghcb_version`, `boot_ghcb`, `sev_snp_needs_sfw`
- Additional ABI markers: `es_result`, `stack_type`, `msg_type`, `aead_algo`

## Integration Points
- Acts as the call boundary for implementation units that provide `do_vc_no_ghcb`, `vc_no_ghcb`, `vc_boot_ghcb`, `handle_vc_boot_ghcb`.
- Shares global architecture state such as `snp_vmpl`, `ghcb_version`, `boot_ghcb`, `sev_snp_needs_sfw` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `boot_params`, `es_fault_info`, `pt_regs`, `es_em_ctxt`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.
- Inline helper changes alter code generation in every translation unit that includes the header, which can complicate review and bisecting.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sev.h is included.
- Link/build signal: providers and callers of `do_vc_no_ghcb`, `vc_no_ghcb`, `vc_boot_ghcb`, `handle_vc_boot_ghcb` must still agree on prototypes and calling convention.
