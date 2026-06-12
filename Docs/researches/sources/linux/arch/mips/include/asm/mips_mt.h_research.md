# Research: sources/linux/arch/mips/include/asm/mips_mt.h

## Purpose
This header declares cross-model MIPS MT support state shared between VSMP and AP/SP kernels. It exposes global limits, FPU-sharing metadata, and the hook for enabling MT-related CPU options.

## Important APIs/data structures
- Global knobs `tclimit` and `vpelimit`.
- `mt_fpu_cpumask` and `mt_fpemul_threshold`.
- `mips_mt_set_cpuoptions()`: real function under `CONFIG_MIPS_MT`, otherwise a stub.
- `mt_class`: exported sysfs class descriptor.

## Control flow
There is no local algorithm. Consumers:
1. Read limits and masks to decide how many TCs/VPEs to use.
2. Call `mips_mt_set_cpuoptions()` during CPU setup if MT is configured.
3. Expose or inspect MT state through `mt_class`.

## Dependencies
- Includes `<linux/cpumask.h>`.
- Depends on MT support implementations elsewhere in the MIPS port.

## Integration points
- CPU bring-up, MT scheduling/topology code, FPU emulation policy, and sysfs exposure for MIPS MT.

## Risks
- Globals represent policy as mutable shared state, so initialization order matters.
- The stubbed `mips_mt_set_cpuoptions()` can hide missing MT enablement in builds where support is off.

## Test/build signals
- Build signal is correct symbol availability with and without `CONFIG_MIPS_MT`.
- Runtime signals include correct TC/VPE limitation and MT-specific CPU option setup.
