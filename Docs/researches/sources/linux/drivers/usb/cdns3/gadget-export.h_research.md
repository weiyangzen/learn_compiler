# Research: sources/linux/drivers/usb/cdns3/gadget-export.h

## Purpose
This header provides conditional gadget initializer declarations for Cadence CDNS3 and CDNSP gadget implementations. It lets shared core or platform code call gadget init functions only when the corresponding Kconfig option is enabled.

## Important APIs/Data Structures
The APIs are `cdnsp_gadget_init(struct cdns *cdns)` under `CONFIG_USB_CDNSP_GADGET` and `cdns3_gadget_init(struct cdns *cdns)` under `CONFIG_USB_CDNS3_GADGET`. When disabled, static inline stubs return `-ENXIO`.

## Control Flow
There is no runtime control flow in the header. Compile-time configuration selects either a real function declaration or a stub. Core role initialization treats `-ENXIO` as device-side functionality unavailable.

## Dependencies
It depends on `struct cdns` being visible to includers. The real implementations live in CDNSP/CDNS3 gadget source files outside this work item, while this header only defines the interface contract.

## Integration Points
Platform glue or core setup assigns one of these functions to `cdns->gadget_init`. `core.c` invokes that hook while initializing roles for OTG or peripheral mode.

## Risks
Configuration mismatch is the main risk: a platform may request peripheral or OTG mode while the relevant gadget option is disabled, causing `-ENXIO` and probe failure. The two gadget implementations target different controller versions, so selecting the wrong initializer for `cdns->version` would register incompatible role behavior.

## Test/Build Signals
Build signals are successful compilation with any combination of CDNS3/CDNSP gadget options. Runtime signals include peripheral-mode probe success when enabled and clean failure with `Device initialization failed` when disabled but required.
