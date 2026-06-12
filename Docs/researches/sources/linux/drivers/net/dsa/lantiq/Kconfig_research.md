# Research: sources/linux/drivers/net/dsa/lantiq/Kconfig

## Purpose
This Kconfig file defines the build-time configuration symbols for the Lantiq/Intel/MaxLinear GSWIP DSA drivers and their shared common library.

## Important APIs/Data Structures
- `NET_DSA_LANTIQ_COMMON` is a hidden tristate that selects `REGMAP` and builds shared GSWIP logic.
- `NET_DSA_LANTIQ_GSWIP` enables the Lantiq/Intel GSWIP SoC driver, depends on `HAS_IOMEM`, selects the GSWIP tagger, and selects the common library.
- `NET_DSA_MXL_GSW1XX` enables standalone MaxLinear GSW1xx switch support, selects the MXL GSW1xx tagger, common library, and PHY common property helpers.

## Control Flow
There is no runtime control flow. The file controls which source files and tag protocol support become available to the kernel build based on selected symbols.

## Dependencies
The SoC GSWIP option depends on memory-mapped I/O. Both visible drivers depend indirectly on the common code and their DSA tag protocols. The GSW1xx option also depends on PHY polarity/slew property parsing via `PHY_COMMON_PROPS`.

## Integration Points
The symbols are consumed by the local Makefile to build `lantiq_gswip.o`, `lantiq_gswip_common.o`, and `mxl-gsw1xx.o`. They also pull in the taggers required by DSA packet handling.

## Risks
The common symbol is selected rather than user-visible; missing selects from future drivers would lead to unresolved common symbols. Tagger selection must stay aligned with the hardware-specific `.tag_protocol` values in the drivers.

## Test/Build Signals
Build-test `NET_DSA_LANTIQ_GSWIP=m/y` and `NET_DSA_MXL_GSW1XX=m/y`. Expected output is that the common object is built in both cases and the corresponding tag protocols are available.
