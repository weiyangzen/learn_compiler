# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imxrt1170-pinfunc.h

## Purpose
This header defines i.MX RT1170 pin multiplexing constants for device tree sources. It gives DTS authors symbolic names for each pad/function combination instead of raw register tuples.

## Important APIs/Data Structures
The file is almost entirely `#define` macros. `IMX_PAD_SION` is an extra flag bit, and each `IOMUXC_*` macro expands to a 5-cell tuple: `<mux_reg conf_reg input_reg mux_mode input_val>`.

## Control Flow
There is no runtime control flow in the header itself. The effective flow is offline: DTS files include the header, embed these tuples in pinctrl nodes, then the i.MX pinctrl driver consumes the compiled values during boot.

## Dependencies
It depends on the NXP/Freescale i.MX pinctrl binding convention and on matching register layouts in the RT1170 IOMUX controller. Consumers also depend on the device tree compiler accepting the macro expansions.

## Integration Points
The macros are referenced from RT1170 board `.dts` and `.dtsi` files through `fsl,pins`-style pinctrl properties. They integrate with the Linux pinctrl subsystem rather than any C call path in `arch/arm`.

## Risks
The tuple encoding is dense and weakly typed, so a swapped register field or wrong input select value will still compile but can silently misroute hardware. Large generated pin tables also age badly when SoC revisions or binding expectations change.

## Test/Build Signals
Build coverage comes from `dtc` compiling DTS files that include this header. That catches syntax and missing symbol problems, but functional correctness still requires booting RT1170 boards and validating the affected peripherals.
