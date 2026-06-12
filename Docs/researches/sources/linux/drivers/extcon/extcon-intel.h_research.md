# Research: sources/linux/drivers/extcon/extcon-intel.h

## Purpose
This local header defines shared USB-ID classifications for Intel extcon drivers. It gives multiple PMIC/ACPI drivers a common vocabulary for ID ground, float, and ACA resistor IDs.

## Important APIs and Data Structures
The only data structure is `enum extcon_intel_usb_id`, with values `INTEL_USB_ID_OTG`, `INTEL_USB_ID_GND`, `INTEL_USB_ID_FLOAT`, `INTEL_USB_RID_A`, `INTEL_USB_RID_B`, and `INTEL_USB_RID_C`.

## Control Flow
There is no executable control flow. Including drivers return or compare these enum values after decoding PMIC or GPIO status.

## Dependencies
The header has only an include guard and no external includes. It is consumed by Intel extcon source files such as Cherry Trail Whiskey Cove and Merrifield Basin Cove drivers.

## Integration Points
The enum connects PMIC-specific register decoding to generic policy decisions such as host mode for ID_GND/RID_A and device/none mode for floating ID.

## Risks
Changing enum ordering can affect any code that stores or switches on these values. Adding IDs requires auditing all switch statements in consumers for safe defaults.

## Test and Build Signals
Build signals are successful compilation of consumers that include the header. Runtime behavior is indirectly tested through host/device role decisions in Intel extcon drivers.
