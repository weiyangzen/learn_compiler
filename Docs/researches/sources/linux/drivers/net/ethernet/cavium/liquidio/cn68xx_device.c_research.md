# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn68xx_device.c

## Purpose
This file implements CN68XX-specific LiquidIO adaptation on top of the shared CN6XXX helpers. It customizes DPI setup, soft reset, packet-control programming, PCIe MRRS choice, card-type detection, vendor-message filtering, and the CN68XX setup entry that installs common operations into `octeon_device->fn_list`.

## Important APIs/Data Structures
- `lio_setup_cn68xx_octeon_device()` is the exported setup entry.
- `struct octeon_cn6xxx` is reused as the CN68XX chip state.
- CN68XX-specific helpers include `lio_cn68xx_set_dpi_regs()`, `lio_cn68xx_soft_reset()`, `lio_cn68xx_setup_pkt_ctl_regs()`, `lio_cn68xx_setup_device_regs()`, `lio_cn68xx_vendor_message_fix()`, and `lio_is_210nv()`.

## Control Flow
- Setup maps BAR0 and BAR1, initializes the shared DROQ interrupt lock, installs common CN6XXX queue, interrupt, BAR1, and IO-queue callbacks, and installs CN68XX-specific reset/device-register callbacks.
- The card type defaults to `LIO_410NV`; `lio_is_210nv()` reads `CN6XXX_MIO_QLM4_CFG` and switches to `LIO_210NV` when the QLM configuration indicates that variant.
- Device-register setup configures PCIe MPS and MRRS, enables error reporting, programs common global input/output registers, applies CN68XX packet-control settings, and sets the SLI window timeout.
- Soft reset reuses CN6XXX reset and then programs DPI DMA control, engine enable/buffer sizes, and DPI control.

## Dependencies
- Shared LiquidIO CN6XXX helpers and register definitions from `cn66xx_device.h` and `cn66xx_regs.h`.
- CN68XX-specific register definitions from `cn68xx_regs.h`.
- PCI config-space access, BAR mapping helpers, MMIO CSR helpers, and Octeon config lookup.

## Integration Points
- The LiquidIO core reaches CN68XX hardware through `fn_list` callbacks installed here.
- CN68XX intentionally shares CN6XXX IQ/OQ setup, interrupt handling, BAR1 windowing, and queue enable/disable while overriding reset and packet-control programming.
- Card-type selection integrates with the common configuration table through `oct_get_config_info()`.

## Risks
- CN68XX setup depends on shared CN6XXX behavior; changes in common helpers can alter CN68XX operation.
- Card-type detection is based on a specific QLM config bit pattern; incorrect detection selects the wrong LiquidIO config profile.
- DPI engine buffer sizing uses fixed values for six engines and must match hardware expectations.
- Vendor-message filter changes write PCI config space and may affect platform-specific PCIe message behavior.

## Test/Build Signals
- Build signals require `cn68xx_device.c` in `liquidio-core-y` and successful linkage against CN6XXX helpers.
- Runtime signals include BAR mapping, config selection for `LIO_410NV` or `LIO_210NV`, reset plus DPI programming, queue bring-up through shared callbacks, and interrupt handling through the CN6XXX path.
