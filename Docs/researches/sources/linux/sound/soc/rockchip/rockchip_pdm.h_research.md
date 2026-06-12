# Research: sources/linux/sound/soc/rockchip/rockchip_pdm.h

## Purpose
This header defines the Rockchip PDM controller register offsets and bitfield macros used by `rockchip_pdm.c`.

## Important APIs/Data Structures
The header covers PDM system/config/control registers (`PDM_SYSCONFIG`, `PDM_CTRL0`, `PDM_CTRL1`, `PDM_CLK_CTRL`, `PDM_HPF_CTRL`, FIFO/DMA/interrupt registers, data/valid/version registers) and masks/values for RX start/clear, data mode, channel path enables, sample-rate code, valid data width, fractional divider numerator/denominator, path routing, clock enable/polarity/downsample ratios, CIC ratio, high-pass filter, and DMA read watermarks.

## Control Flow
There is no runtime control flow. The macros are used by the PDM driver to compose regmap updates during probe, format setup, hardware-parameter programming, and trigger start/stop.

## Dependencies
The header depends on kernel bit helpers from includers. The field encodings are tied to Rockchip PDM hardware versions handled by `rockchip_pdm.c`.

## Integration Points
`rockchip_pdm.c` is the direct consumer. Device-tree path-map values ultimately feed `PDM_PATH()` encodings from this header, and capture DMA uses `PDM_RXFIFO_DATA`.

## Risks
Several macros encode values as `X - 1`, so callers must avoid zero widths or watermarks. Path and channel enable masks assume a maximum of four PDM paths. Version-specific interpretation of some fields means using a macro on the wrong hardware variant can silently misconfigure capture.

## Test/Build Signals
Build success of `rockchip_pdm.c` confirms symbol coverage. Runtime confidence comes from correct capture sample width, channel enablement, path mapping, PDM clocking, and DMA FIFO behavior.
