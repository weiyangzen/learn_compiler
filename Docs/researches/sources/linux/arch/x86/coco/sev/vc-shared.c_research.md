# Research: sources/linux/arch/x86/coco/sev/vc-shared.c

## Purpose
This file holds the shared SEV-ES `#VC` support routines used by both early-boot and runtime handling. It covers opcode/exit-code validation, I/O exit encoding and emulation, GHCB hypervisor-call setup, CPUID handling, TSC emulation, GHCB registration, CPU feature validation, and GHCB protocol negotiation.

## Important APIs/Data Structures
- Validation/setup: `vc_check_opcode_bytes()`, `vc_init_em_ctxt()`, `vc_finish_insn()`.
- I/O emulation: `vc_ioio_exitinfo()`, `vc_handle_ioio()`, `vc_insn_string_read()`, `vc_insn_string_write()`.
- GHCB interaction: `verify_exception_info()`, `sev_es_ghcb_hv_call()`, `snp_register_ghcb_early()`, `sev_es_negotiate_protocol()`.
- CPUID/TSC: `vc_handle_cpuid()`, `vc_handle_cpuid_snp()`, `vc_handle_rdtsc()`, `__sev_cpuid_hv_ghcb()`.
- Feature gate: `sev_es_check_cpu_features()`.

## Control Flow
The caller initializes an emulation context, optionally decodes the instruction, validates that the actual opcode matches the reported SVM exit code, and dispatches into I/O, CPUID, TSC, or generic GHCB handling. I/O instructions compute GHCB exit-info bitfields from the decoded instruction and either copy data through the shared buffer for string I/O or use `RAX` for scalar in/out operations. `sev_es_ghcb_hv_call()` standardizes protocol/version setup, executes `VMGEXIT`, and interprets returned exception information. CPUID handling optionally routes through the SNP CPUID table, with GHCB fallback for hypervisor-supplied leaves.

## Dependencies
- Requires the instruction-decoder state in `struct es_em_ctxt`.
- Uses GHCB field helpers and VMGEXIT constants from the SEV ABI.
- Relies on CPUID, XCR0, and TSC platform state from x86 core code.

## Integration Points
- Included directly into `vc-handle.c`, so its static routines become part of that compilation unit.
- Used indirectly by early boot, runtime #VC handlers, and `core.c` functions that issue secure AVIC or AP-related GHCB traffic.
- Negotiated `ghcb_version` is a global input to all later GHCB exits.

## Risks
- The file assumes the hypervisor-reported exit code is honest only after opcode cross-checking; missing an opcode case could permit wrong emulation.
- GHCB protocol negotiation failure is fatal very early in boot.
- String-I/O and CPUID behavior are tightly coupled to ABI details; regressions will usually surface only under virtualization workloads.

## Test/Build Signals
- Boot-time signal: `sev_es_check_cpu_features()` and `sev_es_negotiate_protocol()` must succeed.
- Runtime signal: correct handling of CPUID, TSC, and port-I/O intercepts without guest termination.
- There are no local tests; diagnostic coverage comes from warnings on malformed exception information and unsupported opcode/exit-code pairs.
