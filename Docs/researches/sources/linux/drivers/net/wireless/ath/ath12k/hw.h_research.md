# Research: sources/linux/drivers/net/wireless/ath/ath12k/hw.h

## Purpose
`hw.h` defines ath12k hardware profile constants, firmware/board filenames, target resource defaults, bus types, rate enums, ring-mask layout, hardware parameter tables, hardware operation callbacks, firmware IE layout, and board/regdb IE IDs.

## Important APIs/data structures
Important macros describe target vdev/station counts, peer key/offload limits, chain masks, decap modes, RX/TX queue defaults, firmware directory/file names, and board magic. `struct ath12k_hw_params` is the central hardware capability/configuration record, with firmware metadata, radio counts, CE mappings, RXDMA behavior, monitor support, suspend/shadow/ASPM/REOQ capabilities, MHI config, WMI init hook, MLO limits, IOVA mask, and datapath primary-link policy. `struct ath12k_hw_ops` maps pdev/MAC/SRNG IDs and supplies frame/ring helper callbacks.

## Control flow
Inline helpers call optional hardware operations for pdev/MAC/SRNG mapping and default to zero when not supplied. Hardware parameter instances selected elsewhere drive datapath allocation, firmware loading, WMI resource configuration, HAL setup, and bus behavior.

## Dependencies
It includes Linux MHI and UUID headers plus `wmi.h` and `hal.h`. It depends on CE configuration structures, service-to-pipe maps, HAL descriptor/encryption forward declarations, and WMI resource config types.

## Integration points
RX uses `rxdma1_enable`, ring counts, monitor support, REOQ LUT support, IOVA mask, and primary-link policy. TX uses queue and IOVA settings. Firmware loading uses file and directory constants. HAL uses `hw_ops`, ring masks, register maps, and hardware HAL params selected through these structures.

## Risks
`ath12k_hw_params` is broad and affects boot, datapath, power, firmware, and MLO behavior; incorrect defaults can fail late in unrelated subsystems. Inline helpers defaulting to zero are convenient but can mask missing hardware-specific callbacks.

## Test/build signals
Signals include successful hardware profile selection, firmware/board lookup, WMI resource init, SRNG setup with correct ring IDs, valid MAC-to-pdev mapping on multi-radio devices, monitor support matching capability flags, and correct MLO peer/link limits.
