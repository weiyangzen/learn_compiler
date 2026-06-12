# Research: sources/linux/arch/powerpc/kernel/cpu_specs_44x.h

## Purpose
Defines the `cpu_specs[]` table for IBM/AMCC 44x-family BookE processors, mapping PVR values to feature flags, cache geometry, machine-check handlers, and optional setup hooks.

## Important APIs/data structures
- `static struct cpu_spec cpu_specs[] __initdata`: one entry per 440/460/APM821xx variant plus a generic fallback.
- Important fields populated per entry: `pvr_mask`, `pvr_value`, `cpu_name`, `cpu_features`, `cpu_user_features`, `mmu_features`, `cpu_setup`, `machine_check`, and `platform`.
- Setup hooks include `__setup_cpu_440ep`, `__setup_cpu_440grx`, `__setup_cpu_440gx`, `__setup_cpu_460ex`, `__setup_cpu_460gt`, `__setup_cpu_460sx`, and `__setup_cpu_apm821xx`.

## Control flow
- `identify_cpu()` in `cputable.c` scans this array sequentially and picks the first matching masked PVR.
- Logical-PVR comments document cases where one entry intentionally matches synthetic variants such as 440EP logical PVRs.
- The fallback generic 44x entry ensures a match even when a specific stepping is absent.

## Dependencies
- Relies on `struct cpu_spec` and macros like `CPU_FTRS_44X`, `CPU_FTRS_440x6`, and `MMU_FTR_TYPE_44x`.
- Machine-check callbacks depend on handlers such as `machine_check_4xx` and `machine_check_440A`.

## Integration points
- Included via `cpu_specs.h` when `CONFIG_44x` is enabled.
- Supplies setup callbacks used by early CPU bringup and feature/MMU initialization.

## Risks
- Ordering matters because some masks overlap; a broad match placed too early would hide a more specific stepping entry.
- Feature flags are the contract for later code patching and exception handling, so an incorrect table entry can cause subtle boot/runtime faults.

## Test/build signals
- Build signal is successful resolution of all referenced setup and machine-check symbols for 44x configs.
- Runtime signals include correct CPU naming, expected cache line sizes, and the right setup hook firing for each PVR.
