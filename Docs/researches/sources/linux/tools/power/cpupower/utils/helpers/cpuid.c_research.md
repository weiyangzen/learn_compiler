# Research: sources/linux/tools/power/cpupower/utils/helpers/cpuid.c

## Purpose
This file reads x86 vendor/family/model/stepping information and derives cpupower capability flags from `/proc/cpuinfo` and CPUID leaves. It also exposes simple CPUID register helper functions on x86.

## Important APIs/Data Structures
The primary public API is `get_cpu_info(struct cpupower_cpu_info *)`. On x86, macro-generated helpers `cpuid_eax`, `cpuid_ebx`, `cpuid_ecx`, and `cpuid_edx` return one register from a CPUID operation. Capability bits include invariant TSC, APERF/MPERF, AMD CPB/hardware pstate/AMD pstate, Intel IDA/perf-bias/turbo-ratio, and Sandy Bridge classification.

## Control Flow
`get_cpu_info` initializes all fields to unknown, opens `/proc/cpuinfo`, tracks the entry matching `base_cpu`, extracts vendor, family, model, and stepping, then uses CPUID level checks to set capability bits. AMD/Hygon paths inspect extended leaves for CPB, pstate, RDPRU, and AMD pstate state. Intel paths inspect CPUID leaf 6 and selected family/model combinations for IDA, perf-bias, turbo ratio, and SNB-style base clock handling.

## Dependencies
It depends on `/proc/cpuinfo`, GCC `<cpuid.h>` on x86, helper capability definitions, `base_cpu`, and `cpupower_amd_pstate_enabled` for AMD pstate override behavior.

## Integration Points
`cpupower.c` calls `get_cpu_info` once at startup and stores the result in global `cpupower_cpu_info`. Frequency-info, set, AMD helpers, MSR monitors, and idle monitors all branch on these capability bits.

## Risks
Non-x86 systems return limited or unknown information, which is intended but can disable features. Parsing depends on `/proc/cpuinfo` field names and tab formatting. Capabilities are inferred from `base_cpu`; heterogeneous systems may not be represented accurately. AMD pstate detection calls into cpufreq driver state while CPU info is being initialized.

## Test/Build Signals
Build should compile both x86 and non-x86 paths. Runtime checks include Intel, AMD, Hygon, non-x86, missing `/proc/cpuinfo`, and offline `base_cpu` scenarios. Feature smoke tests are indirect through boost reporting, perf-bias, APERF/MPERF monitor registration, and AMD pstate output.
