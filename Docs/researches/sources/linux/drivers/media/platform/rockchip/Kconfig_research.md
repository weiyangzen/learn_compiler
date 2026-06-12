# Research: sources/linux/drivers/media/platform/rockchip/Kconfig

## Purpose
This Kconfig fragment groups Rockchip media platform drivers and includes the per-driver configuration files for RGA, CIF, ISP1, and RKVDEC.

## Important APIs/Data Structures
The file defines a visible `comment "Rockchip media platform drivers"` and uses `source` directives for `drivers/media/platform/rockchip/rga/Kconfig`, `rkcif/Kconfig`, `rkisp1/Kconfig`, and `rkvdec/Kconfig`.

## Control Flow
There is no runtime control flow. During kernel configuration, the media platform Kconfig hierarchy reaches this file and recursively loads Rockchip driver options.

## Dependencies
Its only direct dependencies are Kconfig parser support and the referenced Kconfig files. The listed source subset includes RGA and RKCIF fragments; RKISP1 and RKVDEC are referenced but not part of this work item.

## Integration Points
This file is the top-level Rockchip media menu integration point. Driver-specific `config` symbols become selectable only because this fragment sources their Kconfig files.

## Risks
Removing or misspelling a `source` line hides an entire driver family from configuration. Referencing missing files would break Kconfig parsing. Ordering can affect menu presentation but not runtime behavior.

## Test/Build Signals
Run kernel configuration targets with media platform drivers enabled and confirm Rockchip RGA/CIF symbols appear. A build with selected symbols verifies the sourced Makefiles participate correctly.
