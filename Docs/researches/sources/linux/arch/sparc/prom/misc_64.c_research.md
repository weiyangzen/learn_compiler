# Research: sources/linux/arch/sparc/prom/misc_64.c

## Purpose
Implements the broader SPARC64 PROM service layer, including reboot and halt operations, MMU and memory mapping services, CPU start and stop helpers, sleep controls, and selected Sun4v firmware features.

## Important APIs/Data Structures
- Service helpers include `prom_service_exists()`, `prom_sun4v_guest_soft_state()`, `prom_reboot()`, `prom_halt()`, `prom_halt_power_off()`, `prom_map()`, `prom_unmap()`, `prom_retain()`, `prom_itlb_load()`, `prom_dtlb_load()`, `prom_startcpu()`, `prom_startcpu_cpuid()`, `prom_stopcpu_cpuid()`, `prom_resumecpu()`, and sleep or unum helpers.
- Caches important handles with `prom_get_mmu_ihandle()` and `prom_get_memory_ihandle()`.

## Control Flow
- The file mostly constructs IEEE-1275 argument arrays and dispatches them through `p1275_cmd_direct()`.
- Some operations add platform-specific control flow, such as LDOM-aware reboot or power-off handling and SMP capture around `prom_cmdline()`.
- MMU service helpers first resolve and cache the relevant instance handles, then issue call-method requests such as `map`, `unmap`, or TLB load services.

## Dependencies
- Depends on the p1275 direct-call path, optional LDOM support, interrupt control, and PROM naming constants shared through `asm/oplib.h`.

## Integration Points
- Acts as the operational PROM service hub for SPARC64 after the basic CIF path is initialized.

## Risks
- The file spans many privileged firmware services; mistakes in one argument layout can trigger hard-to-debug firmware failures.
- Cached handles and LDOM conditionals mean behavior can vary significantly across machine classes.

## Test/Build Signals
- Runtime signals include successful PROM reboot or power-off, valid temporary mappings through `prom_map()`, and working CPU bring-up or sleep services when firmware supports them.
