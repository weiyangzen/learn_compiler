# Research: sources/linux/drivers/clk/imgtec/Kconfig

## Purpose
Defines the Kconfig entry that enables the Imgtec Boston clock driver.

## Important APIs/Data Structures
Introduces `CONFIG_COMMON_CLK_BOSTON` with `depends on MIPS || COMPILE_TEST` and `select MFD_SYSCON`.

## Control Flow
There is no runtime logic. The symbol gates whether `clk-boston.c` is compiled and ensures the syscon dependency needed for register access is selected.

## Dependencies
Depends on MIPS architecture or compile-test builds and on the syscon framework through `select MFD_SYSCON`.

## Integration Points
Feeds the directory Makefile and therefore the kernel build graph. The help text documents that the driver derives system and CPU clocks from a platform register.

## Risks
Because the driver is limited to Boston boards, enabling it broadly outside MIPS mainly serves compile coverage. Missing the `MFD_SYSCON` selection would break its runtime dependency on syscon-backed regmap access.

## Test/Build Signals
Primary signal is whether `CONFIG_COMMON_CLK_BOSTON` causes `clk-boston.o` to be built. `COMPILE_TEST` support indicates the code is intended to stay build-clean outside target hardware.
