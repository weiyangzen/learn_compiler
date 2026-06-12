# Research: sources/linux/arch/xtensa/include/asm/vermagic.h

## Purpose
- Defines the Xtensa-specific module version magic suffix so module loaders can reject binaries built for a different core variant.

## Important APIs/Data Structures
- `MODULE_ARCH_VERMAGIC` using `XCHAL_CORE_ID`.

## Control Flow
- There is no runtime logic; module build metadata picks up this macro during module compilation.

## Dependencies
- Depends on `linux/stringify.h` and the variant's `core.h` for the core ID.

## Integration Points
- Used by the generic module loader and module build system.

## Risks
- A wrong vermagic string would allow incompatible Xtensa modules to appear loadable or reject compatible ones.

## Test/Build Signals
- Build signal is correct module vermagic strings on Xtensa module builds.
