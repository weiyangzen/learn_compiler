# Research: sources/linux/drivers/clk/bcm/Kconfig

## Purpose
This Kconfig file defines the configuration surface for Broadcom clock drivers in this subtree. It controls which SoC-specific clock providers are available, their platform dependencies, and a few supporting subsystem selections such as reset-controller support.

## Important APIs/data structures
- Boolean and tristate config symbols such as `CLK_BCM2711_DVP`, `CLK_BCM2835`, `CLK_BCM_63XX`, `CLK_BCM_63XX_GATE`, `CLK_BCM63268_TIMER`, `CLK_BCM_KONA`, `CLK_BCM_CYGNUS`, `CLK_BCM_HR2`, and `CLK_RASPBERRYPI`.
- Hidden helper symbol `COMMON_CLK_IPROC`, selected by multiple iProc-based SoC options.
- `depends on`, `select`, and `default` clauses that describe build eligibility and automatic subsystem enablement.

## Control flow
Kconfig evaluation exposes or hides each driver option based on architecture symbols or `COMPILE_TEST`. Selecting a given option causes its object mappings in the matching Makefile to become active. Some options also pull in supporting frameworks, for example `CLK_BCM2711_DVP` selects `RESET_CONTROLLER` and `RESET_SIMPLE`, while several iProc-family entries select `COMMON_CLK_IPROC`.

## Dependencies
- Architecture symbols such as `ARCH_BCM2835`, `ARCH_BCM_MOBILE`, `ARCH_BCM_CYGNUS`, `ARCH_BCM_HR2`, and `BMIPS_GENERIC`.
- The common clock framework via `depends on COMMON_CLK` for exposed drivers.
- The reset subsystem for drivers that pair clocks with reset control.

## Integration points
- Acts as the control-plane counterpart to `drivers/clk/bcm/Makefile`.
- Groups related SoC families, particularly the Kona and iProc derivatives, under distinct configuration switches.
- Provides `COMPILE_TEST` escape hatches that let the drivers be built outside their native platform.

## Risks
- Incorrect `depends on` constraints can hide working drivers or allow impossible combinations to compile.
- Incorrect `select` usage can create undeclared subsystem dependencies that only fail later in the build.
- Default settings influence distro and defconfig behavior, so even small edits can change which drivers are built by default.

## Test/build signals
- Menuconfig signal: the relevant options should appear only for supported architectures or `COMPILE_TEST`.
- Build signal: enabling a symbol should activate the expected object rules in the Broadcom clock Makefile.
- Integration signal: selected helper subsystems like reset controllers and `COMMON_CLK_IPROC` should come in automatically when required.
