# Research: sources/linux/include/linux/clk/samsung.h

## Purpose
This header declares Samsung S3C64xx common clock initialization.

## Important APIs/Data Structures
The public API is `s3c64xx_clk_init(struct device_node *np, unsigned long xtal_f, unsigned long xusbxti_f, bool s3c6400, void __iomem *reg_base)`. When `CONFIG_S3C64XX_COMMON_CLK` is disabled, a matching inline no-op is provided.

## Control Flow
Platform initialization passes firmware node, crystal frequencies, SoC variant flag, and clock register base. The implementation configures/registers the S3C64xx clock tree. Disabled builds silently skip the work.

## Dependencies
It depends on `struct device_node`, `bool`, `void __iomem`, and `CONFIG_S3C64XX_COMMON_CLK`.

## Integration Points
It links Samsung S3C64xx platform bring-up to the common clock framework.

## Risks
Incorrect crystal frequency inputs propagate wrong rates to child clocks. The no-op stub can hide an accidentally disabled clock driver until runtime.

## Test/Build Signals
Build signal is clean compilation in enabled and disabled configs. Runtime signal is a populated S3C64xx clock tree with rates matching `xtal_f` and `xusbxti_f`.
