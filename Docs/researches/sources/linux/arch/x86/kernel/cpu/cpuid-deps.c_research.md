# Research: sources/linux/arch/x86/kernel/cpu/cpuid-deps.c

## Purpose
`cpuid-deps.c` maintains the transitive dependency graph between x86 capability bits. When a feature is force-cleared or disappears, this file ensures all dependent features are also cleared and provides a warning path for impossible capability combinations that remain enabled.

## Important APIs/Data Structures
- `struct cpuid_dep { feature, depends; }` models one directed dependency edge.
- `cpuid_deps[]` is the static dependency table covering xstate, AVX/AVX-512, SGX, AMX, CET-adjacent, cache QoS, and several speculation-control related features.
- Internal helper `clear_feature()` clears either the boot CPU global feature set or a specific CPU’s `x86_capability` bitmap.
- `do_clear_cpu_cap()` computes the full transitive closure of features that must be disabled once one prerequisite is removed.
- Public entry points are `clear_cpu_cap()`, `setup_clear_cpu_cap()`, and `check_cpufeature_deps()`.

## Control Flow
- `clear_cpu_cap()` and `setup_clear_cpu_cap()` both funnel into `do_clear_cpu_cap()`. The latter starts from one feature, marks it in a temporary bitmap, repeatedly scans `cpuid_deps[]`, and clears any feature whose prerequisite is already disabled until the closure stabilizes.
- `setup_clear_cpu_cap()` targets global boot capability state and also records the cleared bit in `cpu_caps_cleared`, allowing later reprobes to preserve the policy.
- `check_cpufeature_deps()` is the diagnostic path. It walks the same table and emits a one-time warning when a CPU advertises a dependent feature without its prerequisite, which can happen under forced overrides, odd virtualization, or broken probing.

## Dependencies
- Depends on `asm/cpufeature.h` for the capability bit layout, access macros, and feature-name arrays.
- Integrates with `common.c`, which uses `check_cpufeature_deps()` after probing and uses the clearing APIs for command-line CPU feature overrides and vendor fixups.
- Uses kernel bitmap and warning infrastructure; it intentionally is not `__init` because hotplug paths may reuse it.

## Integration Points
- Vendor init and generic CPU probing use `clear_cpu_cap()` when hardware quirks or policy require synthetic capability removal.
- Early boot command-line handlers like `clearcpuid=`/`noxsave` in `common.c` rely on `setup_clear_cpu_cap()` to propagate removals consistently.
- Alternatives and feature-dependent kernel code rely indirectly on this file because it keeps the feature bitmap internally coherent before those subsystems act on it.

## Risks
- The dependency table is curated manually; missing edges leave impossible feature combinations enabled, while overly broad edges can suppress valid functionality.
- Closure semantics matter for forced feature overrides. A user clearing one prerequisite can implicitly disable a large family of features, which is correct but easy to misinterpret.
- The code warns only once per dependency failure, so persistent inconsistent state might be easy to miss unless boot logs are checked.

## Test/Build Signals
- Build-time coverage is simple, but functional testing should verify that disabling `XSAVE`, `AVX`, `SGX`, or `AMX` prerequisites clears the expected dependent features.
- Boot logs should emit a clear warning if a synthetic or virtualized CPU ends up with unmet dependencies.
- Hotplug safety is a signal called out by the source comments: the file remains resident specifically so post-init CPU operations do not trip init-reference problems.
