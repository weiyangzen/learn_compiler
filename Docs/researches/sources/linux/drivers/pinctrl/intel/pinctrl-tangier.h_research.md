# Research: sources/linux/drivers/pinctrl/intel/pinctrl-tangier.h

## Purpose
This header defines the shared interface and descriptor structures for Intel Tangier pinctrl implementations. It lets SoC-specific Tangier-family files describe register families, pins, groups, and functions while reusing the implementation in `pinctrl-tangier.c`.

## Important APIs/Data Structures
- `TNG_FAMILY_NR` and `TNG_FAMILY_LEN`: constants for family count/spacing assumptions.
- `struct tng_family`: describes one register family with BAR index, first pin, pin count, optional protection flag, and runtime `regs` base.
- `TNG_FAMILY()` and `TNG_FAMILY_PROTECTED()`: initializer macros for normal and access-protected families.
- `struct tng_pinctrl`: private controller state containing device, spinlock, pinctrl descriptor/device, families, functions, groups, and pins.
- `devm_tng_pinctrl_probe(struct platform_device *pdev)`: exported probe entry point implemented by the `.c` file.

## Control Flow
This header has no executable control flow. Its structures are filled by SoC descriptor files and copied during `devm_tng_pinctrl_probe()`. The probe helper then patches runtime family `regs` pointers and registers a pinctrl device using the descriptor data.

## Dependencies
The header depends on spinlock types, Linux pinctrl descriptors, platform device forward declarations, and shared Intel pin group/function structures from `pinctrl-intel.h`.

## Integration Points
SoC-specific drivers include this header to build match data and call `devm_tng_pinctrl_probe()`. The data types become the contract between static board/SoC descriptions and the reusable Tangier pinctrl implementation.

## Risks
The header encodes layout assumptions such as `TNG_FAMILY_LEN` and contiguous pin ranges. Incorrect `TNG_FAMILY` ranges or a missing `TNG_FAMILY_PROTECTED` marker can cause runtime register access to unavailable hardware. Because `struct tng_pinctrl` stores const descriptor pointers, SoC tables must remain valid for the lifetime of the driver.

## Test/Build Signals
Build validation comes from compiling both the common Tangier implementation and at least one SoC file that initializes these structures. Runtime validation should confirm that each family maps to the intended MMIO chunk, protected families are rejected, and pinctrl registration sees the expected number of pins, groups, and functions.
