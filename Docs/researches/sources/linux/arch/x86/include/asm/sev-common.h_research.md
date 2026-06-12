# Research: sources/linux/arch/x86/include/asm/sev-common.h

## Purpose
Provides a declaration-heavy architecture header for AMD SEV/SNP guest-host communication. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `psc_hdr`, `psc_entry`, `snp_psc_desc`, `sev_config`
- Enums: `psc_op`
- Notable macros/constants: `__ASM_X86_SEV_COMMON_H`, `GHCB_MSR_INFO_POS`, `GHCB_DATA_LOW`, `GHCB_MSR_INFO_MASK`, `GHCB_DATA`, `GHCB_MSR_SEV_INFO_RESP`, `GHCB_MSR_SEV_INFO_REQ`, `GHCB_MSR_SEV_INFO`, `GHCB_MSR_INFO`, `GHCB_MSR_PROTO_MAX`, `GHCB_MSR_PROTO_MIN`, `GHCB_MSR_CPUID_REQ`, ...
- External variables/state: `sev_cfg`

## Control Flow
Macro definitions such as `__ASM_X86_SEV_COMMON_H`, `GHCB_MSR_INFO_POS`, `GHCB_DATA_LOW`, `GHCB_MSR_INFO_MASK` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: none directly; this header stands mostly on built-in preprocessor/types context.
- Data/type definitions referenced directly: `psc_hdr`, `psc_entry`, `snp_psc_desc`, `sev_config`
- External state surfaced here: `sev_cfg`
- Additional ABI markers: `psc_op`

## Integration Points
- Shares global architecture state such as `sev_cfg` across boot, scheduler, MM, or trap-handling code.
- Its type layouts are consumed across subsystem boundaries; notable structures include `psc_hdr`, `psc_entry`, `snp_psc_desc`, `sev_config`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sev-common.h is included.
