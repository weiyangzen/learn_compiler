# Research: sources/linux/drivers/hid/hid-ids.h

## Purpose
`hid-ids.h` is the shared vendor/product ID registry for HID drivers in this source tree. It gives HID quirk and device drivers symbolic names for USB, Bluetooth, I2C, and other HID transport IDs so ID tables do not duplicate numeric constants.

## Important APIs/data structures
The file is a guarded header (`HID_IDS_H_FILE`) containing `#define` constants such as `USB_VENDOR_ID_*`, `USB_DEVICE_ID_*`, `BT_VENDOR_ID_*`, `I2C_VENDOR_ID_*`, `I2C_PRODUCT_ID_*`, and some HID-specific product IDs. It includes no functions or data objects; its "API" is the symbol namespace consumed by driver ID tables and descriptor fixups.

## Control flow
There is no runtime control flow. Preprocessor inclusion resolves symbolic IDs at compile time. The only guard flow is the include guard preventing repeated definitions.

## Dependencies
The header has no includes and no runtime dependencies. Its consumers depend on the constants matching real device IDs and remaining unique enough for readable ID tables.

## Integration points
All listed HID drivers except pure generic/test code use this header for match tables or product-specific switch statements. Examples in this work item include FT260, Gembird, Google Hammer/Stadia, GreenAsia, Gyration, Holtek, Huawei, Glorious, MSI, and iCade constants.

## Risks
Because it is a global registry, duplicate or incorrect numeric IDs can make drivers bind wrong devices or fail to bind intended devices. Naming inconsistencies can propagate into many drivers. Adding IDs is low-code but high-impact because match tables are compiled from these constants.

## Test/build signals
Build validation is primarily compile-time: every included symbol must be defined once and consumers must compile. Runtime validation is indirect through driver binding to expected hardware. Review should check new IDs against device descriptors and ensure no accidental reuse changes existing match behavior.
