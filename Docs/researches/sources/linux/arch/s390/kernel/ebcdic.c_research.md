# Research: sources/linux/arch/s390/kernel/ebcdic.c

## Purpose
Provides the architecture-owned EBCDIC/ASCII translation tables used by s390 boot, IPL, and virtualization code when firmware or control program data arrives in EBCDIC rather than ASCII.

## Important APIs/Data Structures
- `_ascebc` and `_ebcasc`: 256-byte codepage 037 translation tables.
- `_ascebc_500` and `_ebcasc_500`: alternative codepage 500 mappings.
- `_ebc_tolower` and `_ebc_toupper`: EBCDIC case-conversion tables exported for in-place normalization.
- The file has no logic functions; its API surface is the exported table data consumed through `asm/ebcdic.h` helpers such as `EBCASC` and `EBC_TOLOWER`.

## Control Flow
- There is no runtime control path inside the file.
- Callers pass buffers through macros or helpers that index these tables to translate bytes or fold case.
- IPL and sysinfo paths rely on these tables to decode load parameters, VM parameters, and machine identity strings.

## Dependencies
- Includes `linux/types.h` for fixed-width byte types.
- Includes `linux/export.h` to publish the tables to other compilation units and modules.
- Includes `asm/ebcdic.h`, which defines the consumer-side conversion macros and declarations.

## Integration Points
- `ipl.c`, `ipl_vmparm.c`, and `lgr.c` use EBCDIC conversion helpers to expose firmware-provided strings via sysfs or logs.
- The tables are architecture data rather than generic Linux charset code because they match s390 firmware/control-program conventions.

## Risks
- Incorrect table contents would silently corrupt boot parameters, device identifiers, or debug text.
- The file hardcodes only the supported codepages; consumers must know whether they want codepage 037 or 500 semantics.
- Because the API is raw table data, misuse by callers can lead to double conversion or partial-buffer conversion bugs.

## Test/Build Signals
- Build signal is straightforward: the file contributes exported symbols only and has no init path.
- Link-time failures would surface if declarations in `asm/ebcdic.h` drift from the exported symbol names.
- Runtime confidence comes indirectly from features that decode firmware strings correctly; there are no local self-tests in this file.
