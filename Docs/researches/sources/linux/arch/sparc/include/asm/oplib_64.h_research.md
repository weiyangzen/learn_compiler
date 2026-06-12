# Research: sources/linux/arch/sparc/include/asm/oplib_64.h

## Purpose
Declares the SPARC64 PROM/OBP client interface, covering console, reboot/power, CPU control, sleep/wakeup, memory mapping, TLB loading, and device-tree/property traversal.

## Important APIs/Data Structures
- Global firmware state: `prom_version[]`, `prom_root_node`, `prom_stdout`, `prom_chosen_node`, MMU/boot mapping globals, and a set of firmware string symbols from head.S.
- Memory-list structs `linux_mlist_p1275` and `linux_mem_p1275`.
- Core APIs: `prom_init`, `prom_init_report`, `prom_getbootargs`, `prom_reboot`, `prom_feval`, `prom_cmdline`, `prom_halt`, `prom_halt_power_off`, `prom_get_idprom`, console routines.
- SMP/PM APIs: `prom_startcpu*`, `prom_stopcpu_cpuid`, `prom_stopself`, `prom_idleself`, `prom_resumecpu`, `prom_sleepself`, `prom_sleepsystem`, `prom_wakeupsystem`.
- MMU/memory APIs: `prom_getunumber`, `prom_retain`, `prom_itlb_load`, `prom_dtlb_load`, `prom_map`, `prom_unmap`.
- Device-tree/property APIs plus `prom_sun4v_guest_soft_state`, `prom_ihandle2path`, `prom_cif_init`, and `p1275_cmd_direct`.

## Control Flow
Early SPARC64 boot initializes the client-interface handler, then later code uses these wrappers to interact with IEEE 1275 firmware for tree traversal, console, explicit mappings, and CPU/power management. Mapping calls encode permissions with the `PROM_MAP_*` flags defined here.

## Dependencies
- Includes `openprom.h`.
- Coupled to assembly boot symbols and OBP client-interface calling code.

## Integration Points
Boot, suspend/resume, CPU bringup, sun4v soft-state reporting, and PROM-assisted memory/device setup all use this interface.

## Risks
The client-interface boundary is fragile and platform-specific. Mapping/TLB functions and power-management calls are especially risky because they manipulate execution environment directly.

## Test/Build Signals
Build signal is successful SPARC64 PROM library compilation. Runtime signals are correct boot console, device-tree traversal, CPU startup, and firmware-assisted mapping/power operations.
