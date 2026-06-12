# Research: sources/linux/arch/x86/include/asm/sgx.h

## Purpose
Provides a declaration-heavy architecture header for architecture-specific x86 declarations. It centralizes declarations used by nearby x86 code so implementation files can share a stable contract without duplicating low-level constants or prototypes.

## Important APIs/Data Structures
- Key structures: `sgx_secs`, `sgx_tcs`, `sgx_pageinfo`, `sgx_secinfo`, `sgx_pcmd`, `sgx_sigstruct_header`, `sgx_sigstruct_body`, `sgx_sigstruct`
- Enums: `sgx_encls_function`, `sgx_return_code`, `sgx_miscselect`, `sgx_attribute`, `sgx_tcs_flags`, `sgx_page_type`, `sgx_secinfo_flags`
- Notable macros/constants: `_ASM_X86_SGX_H`, `SGX_CPUID`, `SGX_CPUID_EPC`, `SGX_CPUID_EPC_INVALID`, `SGX_CPUID_EPC_SECTION`, `SGX_CPUID_EPC_MASK`, `SGX_ENCLS_FAULT_FLAG`, `SGX_MODULUS_SIZE`, `SGX_MISC_RESERVED_MASK`, `SGX_SSA_GPRS_SIZE`, `SGX_SSA_MISC_EXINFO_SIZE`, `SGX_ATTR_RESERVED_MASK`, ...

## Control Flow
Macro definitions such as `_ASM_X86_SGX_H`, `SGX_CPUID`, `SGX_CPUID_EPC`, `SGX_CPUID_EPC_INVALID` steer compile-time selection, register layout, or instruction encoding before any runtime logic executes.

## Dependencies
- Includes: `linux/bits.h`, `linux/types.h`
- Data/type definitions referenced directly: `sgx_secs`, `sgx_tcs`, `sgx_pageinfo`, `sgx_secinfo`, `sgx_pcmd`, `sgx_sigstruct_header`, `sgx_sigstruct_body`, `sgx_sigstruct`
- Additional ABI markers: `sgx_encls_function`, `sgx_return_code`, `sgx_miscselect`, `sgx_attribute`

## Integration Points
- Its type layouts are consumed across subsystem boundaries; notable structures include `sgx_secs`, `sgx_tcs`, `sgx_pageinfo`, `sgx_secinfo`.

## Risks
- Structure layout changes can silently break assembly, context-save code, firmware handoff, or user/kernel ABI expectations.
- This header carries many compile-time knobs, so small macro edits can produce broad behavioral changes without a single obvious call site.

## Test/Build Signals
- Basic signal: the header must preprocess and compile cleanly anywhere sgx.h is included.
