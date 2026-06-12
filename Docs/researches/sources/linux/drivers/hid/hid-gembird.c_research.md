# Research: sources/linux/drivers/hid/hid-gembird.c

## Purpose
`hid-gembird.c` fixes the report descriptor for the Gembird JPD-DualForce 2 joypad. The original descriptor duplicates a Z axis and mislabels axes; the driver replaces the faulty byte sequence with a corrected descriptor segment before HID parsing.

## Important APIs/data structures
The file defines `gembird_jpd_faulty_rdesc[]` and `gembird_jpd_fixed_rdesc[]`. `gembird_report_fixup()` checks for the known faulty sequence at `GEMBIRD_START_FAULTY_RDESC`, allocates a larger replacement descriptor with `devm_kzalloc()`, copies the old prefix and suffix, inserts the fixed segment, updates `*rsize`, and returns the replacement.

## Control flow
There is no custom probe. The HID core calls `.report_fixup` before parsing for devices in `gembird_devices`. If the descriptor length and byte pattern match, the patched descriptor is returned; otherwise the original descriptor passes through unchanged.

## Dependencies
This driver depends on the HID core report-fixup callback, device-managed allocation, byte comparison/copy helpers, and `hid-ids.h` for Gembird vendor/product IDs.

## Integration points
The driver registers as `gembird` with an ID table for `USB_VENDOR_ID_GEMBIRD` and `USB_DEVICE_ID_GEMBIRD_JPD_DUALFORCE2`. The integration surface is descriptor normalization before generic HID input mapping.

## Risks
The fixup is exact-pattern and offset based; firmware variants with nearby but not identical descriptors will not be fixed. The replacement descriptor is larger than the faulty segment, so mistakes in size or suffix copying would corrupt parse input. If allocation fails, the faulty descriptor is used, preserving probe but not behavior.

## Test/build signals
Build is covered by HID driver compilation. Runtime signals include the info log about fixing the Gembird descriptor and corrected input axes after parsing. Descriptor-level tests should verify no patch on nonmatching descriptors, correct `*rsize` growth, and expected axis mappings after HID parse.
