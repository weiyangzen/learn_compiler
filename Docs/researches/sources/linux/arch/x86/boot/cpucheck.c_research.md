# Research: sources/linux/arch/x86/boot/cpucheck.c

## Purpose
Implements the actual early CPU compatibility policy for setup code. It detects family level, checks required feature masks, applies a handful of vendor-specific feature-unmasking quirks, and blocks known-bad processor configurations.

## Important APIs/Data Structures
- Static tables `req_level`, `req_flags`, and `err_flags` encode the minimum CPU family and required feature bits.
- Vendor probes `is_amd`, `is_centaur`, `is_transmeta`, and `is_intel` gate special handling paths.
- `check_cpuflags` computes which required bits are missing.
- `check_cpu` populates caller outputs, applies vendor-specific MSR workarounds like enabling SSE/CX8/PAE, and returns pass or fail.
- `check_knl_erratum` rejects 32-bit non-PAE kernels on affected Xeon Phi x200 systems.

## Control Flow
The code starts from a conservative 80386 assumption, upgrades the detected level via EFLAGS and CPUID, then compares the loaded feature bitmap against required masks. If the only failure is a known vendor quirk, it tries an MSR-based fixup or an explicit `forcepae` override, reruns validation, and only then decides. The final result and optional `err_flags` pointer are returned to `cpu.c` for message formatting.

## Dependencies
Depends on feature-mask headers, vendor constants, MSR access helpers, and the local string/command-line helpers. Raw feature loading comes from `cpuflags.c`.

## Integration Points
This file is the policy engine behind `validate_cpu`. It must stay aligned with the generated capability-string table and with the boot command-line parser for `forcepae`.

## Risks
Vendor-specific MSR pokes are inherently brittle and depend on exact model/family matches. Required-mask coverage is also intentionally partial for some feature words, so adding new mandatory features requires keeping several generated and handwritten tables in sync.

## Test/Build Signals
Build signal is successful compilation across 16-, 32-, or 64-bit setup modes. Runtime signal is that unsupported machines fail fast in setup, while supported-but-quirky CPUs can be salvaged by the documented workaround paths.
