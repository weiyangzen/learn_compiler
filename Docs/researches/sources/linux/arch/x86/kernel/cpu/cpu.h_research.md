# Research: sources/linux/arch/x86/kernel/cpu/cpu.h

## Purpose
`cpu.h` is the local contract header for the x86 CPU subsystem in this directory. It defines the vendor registration structure used by `common.c`, declares shared initialization helpers from peer source files, and provides small configuration-dependent stubs so the rest of the CPU code can call feature hooks uniformly.

## Important APIs/Data Structures
- The central type is `struct cpu_dev`, which describes a vendor implementation:
  - Identity fields `c_vendor`, `c_ident[]`, and `c_x86_vendor`.
  - Hook functions `c_early_init`, `c_bsp_init`, `c_init`, `c_identify`, and `c_detect_tlb`.
  - On 32-bit builds, optional `legacy_cache_size()` and a small legacy model-name table.
- `cpu_dev_register()` places a `cpu_dev` into the `.x86_cpu_dev.init` linker section for later enumeration by `init_cpu_devs()`.
- Declared shared helpers cover feature probing (`get_cpu_cap()`, `get_cpu_address_sizes()`), cache discovery (`cpu_detect_cache_sizes()`, `init_*_cacheinfo()`), topology/cache ID helpers, mitigation selection (`cpu_select_mitigations()`), and timing helpers (`aperfmperf_get_khz()`).
- Intel-specific declarations like `tsx_init()`, `tsx_ap_init()`, and `intel_unlock_cpuid_leafs()` are compiled as real declarations or empty inline stubs depending on `CONFIG_CPU_SUP_INTEL`.

## Control Flow
- There is no runtime control flow in the header itself, but it shapes the initialization sequence by standardizing which callbacks a vendor file may provide.
- At link time, `cpu_dev_register()` causes each vendor definition to be discoverable between `__x86_cpu_dev_start` and `__x86_cpu_dev_end`.
- During runtime, `common.c` iterates those section entries, builds the vendor table, matches by CPUID vendor string, and invokes the hooks declared here in the early and full CPU identification phases.

## Dependencies
- Includes the architecture-level `asm/cpu.h`, topology types, and the local `topology.h` helper header used by the CPU directory.
- Couples directly to implementations in `common.c`, `cacheinfo.c`, and vendor files such as `centaur.c`/`cyrix.c`.
- Configuration guards tie it to Intel support, AMD northbridge support, sysfs, and 32-bit legacy CPU naming/cache handling.

## Integration Points
- Every vendor-specific CPU file in this directory integrates through `struct cpu_dev` and `cpu_dev_register()`.
- `common.c` consumes nearly every declaration here to orchestrate CPU identification, cache setup, and mitigation selection.
- The header also forms the boundary between shared architecture code and per-vendor implementations by hiding config-dependent stub behavior behind consistent names.

## Risks
- Because `cpu_dev_register()` relies on a linker section, mismatched structure initialization or forgotten registration silently removes vendor support from discovery.
- The 32-bit-only fields are easy to overlook; changing `struct cpu_dev` affects both modern 64-bit flow and older legacy model/cache paths.
- Empty Intel stubs mean callers compile regardless of config, so code can appear wired while doing nothing on non-Intel-support builds.

## Test/Build Signals
- Build success across multiple config combinations is the main signal for this header, especially with and without Intel support, AMD northbridge support, and `CONFIG_X86_32`.
- Runtime validation comes from vendor hooks actually being invoked: correct vendor matching, cache sizing, model naming, and TSX/CPUID unlock behavior indicate the declarations align with implementations.
