# Research: sources/linux/drivers/reset/sti/Kconfig

## Purpose
Defines the STiH407 reset driver configuration option.

## Important APIs/Data Structures
`STIH407_RESET` is a bool option shown for compile testing under an `ARCH_STI || COMPILE_TEST` guard.

## Control Flow
If the architecture or compile-test condition is true, the user can enable the STiH407 reset driver. The symbol controls compilation of both STiH407 descriptor and syscfg common objects.

## Dependencies
Depends on STi architecture or compile testing. Runtime dependencies are expressed in the source files rather than this Kconfig snippet.

## Integration Points
The symbol is consumed by `drivers/reset/sti/Makefile` to build `reset-stih407.o` and `reset-syscfg.o`.

## Risks
The option has no explicit `depends on MFD_SYSCON` or regmap dependency in this file, so broader kernel configuration must provide required infrastructure.

## Test/Build Signals
Build signal is enabling `CONFIG_STIH407_RESET` and confirming both STI reset objects compile.
