# Research: sources/linux/sound/soc/sunxi/sun8i-adda-pr-regmap.h

## Purpose
This header declares the small public interface for creating a regmap over the Allwinner ADDA PRCM proxy register used by the analog codec block.

## Important APIs and Data Structures
The only API is `sun8i_adda_pr_regmap_init(struct device *dev, void __iomem *base)`, returning a `struct regmap *` or an error pointer. The header relies on forward-visible kernel types from includers rather than declaring private data structures.

## Control Flow
There is no executable control flow in this header. Including drivers call the initializer after mapping the proxy MMIO region, then pass the returned regmap into ASoC component registration.

## Dependencies
The declaration depends on `struct device`, `void __iomem`, and `struct regmap` being available from surrounding kernel headers. Its implementation is in `sun8i-adda-pr-regmap.c`.

## Integration Points
`sun8i-codec-analog.c` includes this header and uses the initializer during platform probe. The header is the coupling point between the generic proxy-regmap implementation and analog codec feature registration.

## Risks
Because the header does not include explicit forward declarations or include guards, includers must provide compatible type declarations first. Any signature change must be synchronized with both the implementation and analog codec probe code.

## Test and Build Signals
Build signals are successful compilation of `sun8i-codec-analog.c` against this declaration and successful linking against the exported implementation. Runtime signal is analog codec probe receiving a usable regmap from the declared initializer.
