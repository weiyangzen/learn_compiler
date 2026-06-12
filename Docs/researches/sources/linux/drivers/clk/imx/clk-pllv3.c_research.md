# Research: sources/linux/drivers/clk/imx/clk-pllv3.c

**Purpose**
- Implements the flexible PLLv3 family used across several i.MX and VF610 variants.
- Covers multiple behaviors in one file: simple USB-style 20x/22x PLLs, system PLLs, AV/fractional PLLs, VF610-specific fractional handling, and fixed-rate ENET PLLs.

**Important APIs/Data Structures**
- `struct clk_pllv3` stores the base address, power-bit semantics, divider mask/shift, optional reference-clock constant, and numerator/denominator offsets.
- Multiple `clk_ops` tables (`clk_pllv3_ops`, `clk_pllv3_sys_ops`, `clk_pllv3_av_ops`, `clk_pllv3_vf610_ops`, `clk_pllv3_enet_ops`) select behavior by PLL type.
- `imx_clk_hw_pllv3()` is the type-dispatching constructor.

**Control Flow**
- `prepare()` and `unprepare()` toggle the relevant power bit according to the variant and then wait for the lock bit if needed.
- The simple and system variants quantize rates to limited legal ranges, while AV and VF610 variants compute fractional numerator/denominator values and write them to dedicated registers.
- ENET variants bypass arithmetic entirely and report a fixed reference clock configured in the constructor.

**Dependencies**
- Depends on CCF registration, MMIO polling, and helper definitions from `clk.h`.
- Consumed by SoC files such as `clk-imxrt1050.c`.

**Integration Points**
- Supplies a common PLL layer used by several SoC clock-tree files instead of duplicating variant math per platform.
- Interacts with downstream PFD, mux, and divider drivers that assume the exported PLL rate model is correct.

**Risks**
- The file packs many hardware variants into one constructor, so a wrong `enum imx_pllv3_type` or divider mask produces materially different semantics.
- Some variants only support coarse quantization, which can surprise callers expecting arbitrary frequency selection.
- Power-bit polarity and register-offset differences are easy to misuse when adding new SoC support.

**Test/Build Signals**
- Build signal is the exported constructor `EXPORT_SYMBOL_GPL(imx_clk_hw_pllv3)`.
- Runtime confidence comes from lock polling, sensible recalculated rates, and stable peripheral operation for consumers of the programmed PLL outputs.
