# Research: sources/linux/sound/soc/sunxi/sun8i-adda-pr-regmap.c

## Purpose
This file provides a regmap adapter for the Allwinner analog codec register window accessed through the PRCM ADDA proxy register. It lets codec analog controls use normal regmap reads and writes even though the hardware exposes only a small indexed 8-bit register interface behind one MMIO word.

## Important APIs and Data Structures
`adda_reg_read()` and `adda_reg_write()` are custom regmap callbacks. `adda_pr_regmap_cfg` defines a 5-bit register, 8-bit value regmap with `fast_io`, maximum register 31, and custom read/write operations. The exported API is `sun8i_adda_pr_regmap_init(struct device *dev, void __iomem *base)`.

## Control Flow
A read deasserts the ADDA reset bit, clears the write bit, programs the target analog register address into the proxy register, then reads the data-out field. A write deasserts reset, programs the address, writes the data-in field, pulses the write bit, and clears it. Initialization creates a devm-managed regmap using the supplied MMIO base as callback context.

## Dependencies
The file depends on Linux I/O accessors, bit macros, module support, regmap, and its companion header `sun8i-adda-pr-regmap.h`.

## Integration Points
`sun8i_codec_analog_probe()` in `sun8i-codec-analog.c` calls `sun8i_adda_pr_regmap_init()` after mapping its resource. The returned regmap becomes the component register access layer for analog mixers, amplifiers, bias supplies, headphone, line, and microphone controls.

## Risks
The proxy protocol has no explicit polling or acknowledgement, so ordering relies on MMIO write sequencing and the documented pulse behavior. Register numbers and values are masked to 5 and 8 bits respectively, so callers must not expect wider accesses. The reset bit is deasserted on each access, which is convenient but assumes no other agent owns that proxy register concurrently.

## Test and Build Signals
Build signals are successful compilation and symbol export for the analog codec driver. Runtime signals include successful analog regmap creation, readable and writable mixer controls, DAPM power events modifying the intended analog bits, and no regmap errors while adding controls and routes.
