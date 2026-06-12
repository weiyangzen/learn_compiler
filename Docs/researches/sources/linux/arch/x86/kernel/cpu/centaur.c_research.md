# Research: sources/linux/arch/x86/kernel/cpu/centaur.c

## Purpose
`centaur.c` provides vendor-specific CPU initialization for Centaur/VIA/WinChip-family processors. It fills gaps in CPUID reporting, enables vendor hardware features such as ACE and RNG blocks, fixes cache-size quirks, and registers the `cpu_dev` used by generic x86 CPU identification.

## Important APIs/Data Structures
- `init_c3()` handles Centaur extended feature leaves and programs vendor MSRs like `MSR_VIA_FCR` and `MSR_VIA_RNG`.
- `early_init_centaur()` and `init_centaur()` are the vendor hooks wired into `struct cpu_dev centaur_cpu_dev`.
- 32-bit-only support includes `centaur_size_cache()` for legacy cache-size correction and older WinChip configuration via `MSR_IDT_FCR1`.
- The registered `cpu_dev` supplies `c_early_init`, `c_init`, `legacy_cache_size`, and vendor identity fields for `"CentaurHauls"`.

## Control Flow
- Early CPU identification can call `early_init_centaur()`, which marks synthetic capabilities such as `X86_FEATURE_CENTAUR_MCR`, `X86_FEATURE_CONSTANT_TSC`, and `X86_FEATURE_NONSTOP_TSC` based on family and power bits.
- Full vendor init runs through `init_centaur()`. It first reuses the early init logic, then delegates cache discovery to `init_intel_cacheinfo()` because Centaur parts expose compatible cache enumeration.
- If CPUID leaf 10 advertises architectural PMU support, `init_centaur()` sets `X86_FEATURE_ARCH_PERFMON`.
- On 32-bit kernels, older WinChip models program FCR bits, may clear the TSC capability for buggy parts, emulate MTRRs, force `CX8`/`3DNOW`, and derive model strings/cache sizes from extended CPUID leaves.
- For family 6 and later C3-class processors, `init_c3()` enables ACE crypto and RNG hardware if present but disabled, copies the Centaur extended feature word into the capability array, and applies family/model feature fixes such as `REP_GOOD`.
- Finalization calls `init_ia32_feat_ctl(c)` so generic IA32 feature-control handling still runs after vendor fixups.

## Dependencies
- Uses generic x86 CPU capability helpers, CPUID accessors, MSR helpers, MTRR and E820 headers, and the common CPU registration interface from `cpu.h`.
- Depends on `init_intel_cacheinfo()` from the shared cacheinfo layer instead of implementing a separate cache topology path.
- Several behaviors are `CONFIG_X86_32` or `CONFIG_X86_64` specific.

## Integration Points
- Integrated into the generic CPU pipeline by `cpu_dev_register(centaur_cpu_dev)`, letting `common.c` discover and invoke the hooks by vendor string.
- Shares the cacheinfo and IA32 feature-control infrastructure with the rest of the x86 CPU subsystem.
- The capability bits and model strings set here affect later mitigation decisions, scheduler behavior, and `/proc/cpuinfo` style reporting through generic paths.

## Risks
- Much of the code targets old parts with incomplete or misleading CPUID support; synthetic feature setting must stay aligned with historical quirks.
- MSR programming enables hardware blocks directly. On unknown steppings or partially compatible clones, a wrong MSR write could produce broken behavior instead of just wrong reporting.
- The Intel cacheinfo reuse is practical but assumes Centaur cache enumeration stays close enough to Intel semantics.

## Test/Build Signals
- Build signals are mainly architecture guards: the largest quirk surface exists only under `CONFIG_X86_32`.
- Runtime validation signals are boot logs for enabled ACE/RNG hardware, expected model strings like WinChip/C3 variants, and corrected cache sizing on affected models.
- Capability validation should confirm synthetic features such as `CONSTANT_TSC`, `REP_GOOD`, `CX8`, or `3DNOW` appear only on the intended families/models.
