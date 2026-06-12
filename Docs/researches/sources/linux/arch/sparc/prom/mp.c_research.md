# Research: sources/linux/arch/sparc/prom/mp.c

## Purpose
Wraps the SPARC32 multiprocessor PROM CPU-start service.

## Important APIs/Data Structures
- Exported entry point: `prom_startcpu()` taking a CPU node, context-table register pointer, context number, and start PC.

## Control Flow
- The function takes `prom_lock`, dispatches only the PROM V3 `v3_cpustart` callback, and returns `-1` for older PROM versions that do not support the service.

## Dependencies
- Depends on `romvec`, `prom_vers`, `prom_lock`, and `restore_current()`.

## Integration Points
- Used during SPARC32 secondary-CPU bring-up on firmware that exposes the V3 CPU-start entry point.

## Risks
- The comment already warns that this is only meaningful on MP systems; invoking it in the wrong environment devolves quickly to firmware-defined behavior or failure.

## Test/Build Signals
- Runtime signal is successful PROM-mediated secondary CPU start on supported systems.
