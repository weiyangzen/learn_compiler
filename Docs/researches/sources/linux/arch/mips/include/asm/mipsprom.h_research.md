# Research: sources/linux/arch/mips/include/asm/mipsprom.h

## Purpose
This header enumerates PROM service numbers for legacy MIPS firmware interfaces and declares the `prom_getenv()` accessor.

## Important APIs/data structures
- Service identifiers `PROM_RESET` through `PROM_NV_SET`, covering reboot, I/O, environment, cache, and miscellaneous firmware commands.
- `prom_getenv(char *)`: external environment-query function.

## Control flow
The header is a command-number registry rather than an implementation. Firmware interaction code uses these constants to dispatch PROM calls, while `prom_getenv()` provides a typed helper entry point.

## Dependencies
- Depends on a PROM calling convention implementation elsewhere in the MIPS port.

## Integration points
- Early boot, firmware console, environment-variable handling, and legacy platform restart/reboot paths.

## Risks
- Many entries are marked `XXX`, highlighting unclear or weakly documented semantics.
- PROM interfaces are platform- and firmware-specific; using the wrong command number or assuming support can hang early boot code.

## Test/build signals
- Build signal is successful linkage against a PROM support implementation providing `prom_getenv()`.
- Runtime signals are successful firmware environment access and correct reboot/console behavior on PROM-based systems.
