# Research: sources/linux/lib/raid/xor/um/xor_arch.h

## Purpose

Reuses the x86 XOR architecture selection header for User Mode Linux builds.

## Important APIs and Data Structures

- Includes `<../x86/xor_arch.h>` directly.
- Defines no new templates or functions.

## Control Flow

- No independent control flow; UML inherits x86 `arch_xor_init()` behavior from the included header.
- The include makes the generic XOR core see the x86 policy when building UML.

## Dependencies

- Depends on the relative location and compatibility of `x86/xor_arch.h`.
- Any x86 header dependencies must also be valid in the UML build context.

## Integration Points

- Integrates UML with existing x86 XOR backend selection instead of duplicating policy.
- Affects `xor-core.c` only when the UML source arch includes this header.

## Risks

- Relative include fragility can break if the directory layout changes.
- x86 feature assumptions must remain compatible with UML's exposed CPU feature model.

## Test and Build Signals

- Build signal is successful UML XOR compilation.
- Runtime signal is UML boot/test behavior matching the inherited x86 XOR selection.
