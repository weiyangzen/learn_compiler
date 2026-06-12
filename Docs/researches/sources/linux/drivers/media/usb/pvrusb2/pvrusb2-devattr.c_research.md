# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-devattr.c

## Purpose
Centralizes per-device PVRUSB2 hardware descriptions, USB IDs, firmware names, I2C client lists, routing schemes, and optional DVB frontend/tuner attachment callbacks.

## Important APIs/Data Structures
- Static `pvr2_device_desc` instances describe device families such as 29xxx, 24xxx, Gotview, AV400, OnAir, 73xxx/75xxx, and 160xxx.
- `pvr2_device_client_desc` arrays list required chip clients.
- Optional `pvr2_dvb_props` structures attach demods/tuners through `dvb_attach()` or `dvb_module_probe()`.
- `pvr2_device_table[]` maps USB IDs to descriptor pointers via `driver_info`.
- `MODULE_FIRMWARE()` declares FX2 firmware filenames.

## Control Flow
At USB probe, the main driver uses the matched table entry's `driver_info` to select a descriptor. Other modules then use descriptor fields to choose firmware, I2C clients, routing update logic, tuner defaults, digital control scheme, LED/IR handling, and DVB attach callbacks.

## Dependencies
Uses Linux USB module tables, I2C/tuner IDs, V4L2 standard masks, and, under `CONFIG_VIDEO_PVRUSB2_DVB`, many DVB frontend/tuner headers.

## Integration Points
Feeds hardware-specific policy to `pvrusb2-hdw`, chip routing files, firmware upload paths, EEPROM handling, and `pvrusb2-dvb.c`.

## Risks
Descriptor mistakes affect an entire hardware family. DVB attach callbacks must unwind module-probed clients correctly. Some devices are marked experimental, and many settings encode hardware knowledge that is difficult to validate without devices.

## Test/Build Signals
Build with and without DVB support validates conditional frontend definitions. Runtime validation includes USB ID matching, correct firmware requests, expected input capabilities, routing scheme selection, and successful DVB frontend/tuner registration for hybrid models.
