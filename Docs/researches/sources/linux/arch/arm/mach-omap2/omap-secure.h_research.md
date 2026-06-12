# Research: sources/linux/arch/arm/mach-omap2/omap-secure.h

## Purpose
Defines the constant set and function prototypes for the OMAP secure-monitor, secure HAL, and PPA interfaces used across power-management and SMP code.

## Important APIs/Data Structures
- Error/result constants such as `API_HAL_RET_VALUE_OK`, `..._FAIL`, and monitor error values.
- Flag constants: `FLAG_START_CRITICAL`, `FLAG_IRQFIQ_MASK`, `FLAG_IRQ_ENABLE`, `FLAG_FIQ_ENABLE`, `NO_FLAG`.
- Secure RAM sizing and API indices for OMAP4, OMAP5/DRA7, AM43xx, and RX-51.
- Prototypes for `omap_secure_dispatcher()`, `omap_smc1()`, `omap_smc2()`, `omap_smc3()`, `omap_secure_ram_reserve_memblock()`, `save_secure_ram_context()`, and RX-51 helper routines.
- Extern `bool optee_available`.

## Control Flow
Header only. It defines the vocabulary used by C and assembly secure-call implementations and their consumers.

## Dependencies
- Includes `<linux/types.h>`.
- Uses `SZ_1K` in the secure RAM size macro, so broader kernel size macros must be visible.

## Integration Points
- Shared directly by `omap-secure.c`, `omap-smp.c`, `omap-wakeupgen.c`, and `omap4-common.c`.
- The `__ASSEMBLER__` guard keeps only constants visible to assembly consumers while hiding C prototypes.

## Risks
- API index constants are firmware contracts; using the wrong constant can invoke the wrong secure service with no compile-time protection.
- The header mixes several platform families and calling styles, so consumers need to choose the right service subset explicitly.

## Test/Build Signals
- Standalone header with no direct tests.
- Build coverage is broad because many secure-aware OMAP files include it.
