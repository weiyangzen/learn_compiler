# Research: sources/linux/drivers/gpu/drm/mgag200/mgag200_ddc.c

## Purpose
`mgag200_ddc.c` implements a bit-banged I2C/DDC adapter over Matrox DAC GPIO pins. It provides EDID access for VGA connectors by mapping `mgag200_device_info` data/clock bit positions into Linux `i2c_algo_bit_data`.

## Important APIs/Data Structures
- Public constructor: `mgag200_ddc_create()`.
- Private `struct mgag200_ddc` stores the `mga_device`, GPIO masks, algobit callbacks, and `i2c_adapter`.
- Callback set includes SDA/SCL setters/getters plus `pre_xfer` and `post_xfer` lock management.
- `mgag200_ddc_release()` removes the adapter through DRM managed cleanup.

## Control Flow
Creation allocates a managed DDC object, initializes DAC GPIO control/data registers, computes data and clock masks from device info, fills algobit callbacks/timing, initializes adapter metadata, and registers the bus with `i2c_bit_add_bus()`. If registration succeeds, it registers a DRM managed action to delete the adapter on device cleanup. Transfers lock `mdev->rmmio_lock` before bit banging and unlock it afterward.

## Dependencies
The file depends on Linux I2C core and algobit helpers, PCI/module definitions through included headers, DRM managed allocation/actions, and mgag200 register macros. It consumes `mdev->info->i2c.data_bit` and `clock_bit`.

## Integration Points
`mgag200_vga.c` and `mgag200_vga_bmc.c` call `mgag200_ddc_create()` and pass the adapter to `drm_connector_init_with_ddc()`. Connector detection and mode enumeration then use standard DRM DDC helpers.

## Risks
- Data and clock lines are open-drain emulated by writing inverted masks; incorrect bit assignments per variant break EDID.
- DDC shares DAC/MMIO registers with modesetting, so locking through `rmmio_lock` is essential.
- The timeout is short and hardware-specific; marginal DDC lines may fail mode detection.
- Initial GPIO register writes affect shared DAC state and must remain ordered before I2C registration.

## Test/Build Signals
Build signals include I2C algobit symbols resolving when `DRM_MGAG200` selects `I2C_ALGOBIT`. Runtime signals include successful EDID reads, connector hotplug detection via DDC, and no concurrent register corruption during modesets.
