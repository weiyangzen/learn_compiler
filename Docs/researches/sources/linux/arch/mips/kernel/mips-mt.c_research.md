# Research: sources/linux/arch/mips/kernel/mips-mt.c

## Purpose
This file provides generic MIPS MT setup and tuning support. It parses boot parameters controlling VPE/TC limits and selected CPU options, programs Config7 or ITC-related hardware state on supported cores, and registers the `mt` sysfs class.

## Important APIs/Data Structures
- Global tunables include `vpelimit`, `tclimit`, `mt_opt_rpsctl`, `mt_opt_nblsu`, `mt_opt_forceconfig7`, `mt_opt_config7`, and `itc_base`.
- `mips_mt_set_cpuoptions()` is the main hardware-programming routine.
- `mt_class` is the exported class descriptor registered at `subsys_initcall` time.

## Control Flow
- Boot parameters `maxvpes=`, `maxtcs=`, `rpsctl=`, `nblsu=`, `config7=`, and `itcbase=` populate the global tuning variables.
- `mips_mt_set_cpuoptions()` reads current `Config7`, applies overrides for return-prediction stack or ALU/LSU sync behavior, optionally forces the whole register, and writes it back with barriers if anything changed.
- If `itc_base` is set, the function temporarily enables ITC register access through `ErrCtl`, derives the block geometry from cache-tag state, and programs the ITC mapping.
- `mips_mt_init()` later registers the `mt` class with the device model.

## Dependencies
- Uses CP0 register helpers, cache-tag operations, and MT-specific definitions from `<asm/mipsmtregs.h>` and `<asm/mips_mt.h>`.
- Depends on the Linux device core for `class_register()`.

## Integration Points
- Intended to be called during CPU bring-up on MT-capable cores before higher-level MT facilities rely on those options.
- The registered `mt` class provides a namespace for MT-related device-model exposure elsewhere.

## Risks
- Config7 and ITC programming are highly core-specific; incorrect overrides can destabilize processor behavior rather than just tuning performance.
- The ITC path assumes a 34K-family access model and would be unsafe if reused on incompatible cores.

## Test/Build Signals
- Boot parameter handling and the `subsys_initcall(mips_mt_init)` registration are the main visible hooks.
- Runtime validation should exercise Config7 overrides, ITC mapping on supported hardware, and class registration under `/sys/class/mt`.
