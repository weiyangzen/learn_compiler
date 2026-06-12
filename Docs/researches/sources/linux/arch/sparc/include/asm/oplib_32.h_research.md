# Research: sources/linux/arch/sparc/include/asm/oplib_32.h

## Purpose
Declares the SPARC32 PROM library API used after boot to interact with OpenPROM for console, reboot, CPU control, memory discovery, and device-tree traversal.

## Important APIs/Data Structures
- Global PROM state: `romvec`, `prom_vers`, `prom_rev`, `prom_prev`, `prom_root_node`, `prom_nodeops`, `prom_lock`.
- Version enum `prom_major_version`.
- Core lifecycle and console APIs: `prom_init`, `prom_getbootargs`, `prom_reboot`, `prom_feval`, `prom_cmdline`, `prom_halt`, `prom_setsync`, `prom_console_write_buf`, `prom_printf`, `prom_write`.
- CPU/memory/device-tree APIs: `prom_startcpu`, `prom_meminit`, `prom_getchild`, `prom_getsibling`, `prom_getproplen`, `prom_getproperty`, `prom_getint*`, `prom_getbool`, `prom_getstring`, `prom_searchsiblings`, `prom_nextprop`, `prom_finddevice`, `prom_setprop`, `prom_inst2pkg`.
- Range helpers and CPU probing helpers.

## Control Flow
Early boot calls `prom_init()` with the ROM vector, records firmware version state, and then later code uses the library wrappers instead of touching `romvec` directly. Device-tree and memory/range helpers abstract firmware differences across PROM versions.

## Dependencies
- Includes `openprom.h`, spinlocks, and compiler attributes.

## Integration Points
SPARC32 boot, memory setup, console output, CPU bringup, and device discovery are tightly coupled to this interface.

## Risks
Firmware-version variation is a core complexity here. The API hides multiple PROM generations, so regressions often show up only on older machines.

## Test/Build Signals
Build signal is successful SPARC32 PROM library compilation. Runtime signals are boot argument retrieval, console I/O, PROM tree walking, and CPU startup on multiprocessor systems.
