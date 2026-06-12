# Research: sources/linux/arch/sparc/include/asm/mbus.h

## Purpose
Defines MBUS module IDs, hardware-bug flags, CPU/module identification helpers, and exported CPU implementation revision state for SPARC32 MBUS systems.

## Important APIs/Data Structures
- `enum mbus_module` identifies supported CPU/MMU module families.
- Exported globals: `srmmu_modtype`, `viking_rev`, `swift_rev`, `cypress_rev`.
- Hardware-bug masks such as `HWBUG_COPYBACK_BROKEN` and `HWBUG_SUPERSCALAR_BAD`.
- Implementation/revision constants for Ross, Viking, LSI, and Fujitsu modules.
- Inline helpers `get_cpuid()` and `get_modid()`.

## Control Flow
Early CPU probing reads the MMU control register elsewhere, classifies the module using these constants, and then applies workaround flags. `get_cpuid()` derives the current CPU ID from `%tbr`.

## Dependencies
- Includes implementation-specific headers `ross.h` and `viking.h`.

## Integration Points
SRMMU initialization, cache/MMU workaround code, and MP support on MBUS machines depend on this classification layer.

## Risks
Hardware-quirk handling is only as good as the detected module/revision. A wrong module ID or workaround mask can lead to hard-to-debug cache/MMU failures.

## Test/Build Signals
Build signal is successful MBUS/SRMMU code compilation. Runtime signals are correct CPU module identification and stable operation on hardware with known errata.
