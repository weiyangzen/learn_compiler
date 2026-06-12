# Research: sources/linux/arch/mips/include/asm/mach-loongson64/mmzone.h

## Purpose
Declares machine-specific service entry points without implementing them here. The header defines the public contract for platform timer, reset, or firmware helpers supplied elsewhere in the architecture code.

## Important APIs/Data Structures
Declared or inline entry points: `prom_init_numa_memory()`.
Representative macros/constants: `_ASM_MACH_LOONGSON64_MMZONE_H`, `NODE_ADDRSPACE_SHIFT`, `pa_to_nid`, `nid_to_addrbase`.

## Control Flow
The runtime control flow lives in implementation files; this header documents the callable entry points and expected sequencing between registration, configuration, enablement, and teardown operations.

## Dependencies
Depends on matching implementations in platform source files and on any included type definitions used in the function signatures.

## Integration Points
Integration points are board setup code, platform devices, or drivers that invoke these services during initialization and shutdown.

## Risks
Prototype drift between declaration and implementation can cause subtle ABI or calling-convention bugs. Call ordering also matters when APIs represent stateful platform services such as timers or reset lines.

## Test/Build Signals
Build signal is clean linkage against the corresponding object files. Runtime signals come from the platform service behaving correctly when exercised by init code or drivers.
