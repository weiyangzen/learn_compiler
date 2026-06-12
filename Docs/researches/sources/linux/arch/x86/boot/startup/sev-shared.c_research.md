# Research: sources/linux/arch/x86/boot/startup/sev-shared.c

## Purpose
Holds SEV-SNP and SVSM helper logic shared between the compressed boot stage and later startup/runtime paths. It centralizes guest termination, hypervisor feature queries, SVSM call mechanics, and validated SNP CPUID-table handling.

## Important APIs/Data Structures
- `sev_es_terminate`, `get_hv_features`, `svsm_issue_call`, and `svsm_perform_msr_protocol` implement low-level GHCB and SVSM request paths.
- `snp_cpuid_get_table`, `snp_cpuid`, and their validation/post-processing helpers expose the SNP CPUID table as a trusted source of CPUID answers.
- `find_cc_blob_setup_data` and `setup_cpuid_table` locate and cache confidential-computing metadata passed by firmware or bootloaders.
- Shared state includes `cpuid_table_copy`, range maxima, and `sev_snp_needs_sfw`.

## Control Flow
The file first offers fatal termination and hypervisor/SVSM request primitives, then implements a CPUID pipeline: locate a validated SNP CPUID entry, optionally fetch hypervisor-sourced fields that are intentionally per-vCPU, post-process leaves like `0x1`, `0x7`, `0xB`, `0xD`, and `0x8000001E`, and return the result to callers. It also copies the firmware CPUID table into local storage and derives valid-leaf ranges so all-zero sparse entries can be distinguished from out-of-range queries.

## Dependencies
Depends on GHCB MSR accessors, SEV/SNP structures, setup-data parsing, xsave/xcr/xss state, and in some configurations feature helpers from the normal kernel. It is textually included by both `boot/compressed/sev.c` and `startup/sev-startup.c`.

## Integration Points
This file is the main code-sharing device between compressed boot and the later startup SEV path. It keeps SNP CPUID behavior, SVSM interaction, and CC-blob parsing consistent across both stages.

## Risks
Because it is included into two different environments, the code has to stay free of assumptions that only hold in one of them. It also implements security-sensitive CPUID mediation, so bugs here can either break boot or relax the trust boundary between guest and hypervisor.

## Test/Build Signals
Build signal is successful inclusion in both compressed and startup objects with the right macro environment. Runtime signals are stable SNP CPUID answers, successful SVSM calls, and informative termination behavior when mandatory features are missing.
