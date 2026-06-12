# Research: sources/linux/drivers/net/usb/pegasus.h

## Purpose
This header provides both the Pegasus driver's internal register/state definitions and, when included with `PEGASUS_DEV` macros defined, the large supported-device table used to generate USB IDs and per-device feature metadata.

## Important APIs/Data Structures
When `PEGASUS_DEV` is not defined, the header defines Pegasus feature bits (`PEGASUS_II`, `HAS_HOME_PNA`), MTU and timeout constants, EEPROM/PHY command bits, driver flags, RX/TX status bits, vendor request constants, and `enum pegasus_registers`.

The main structure is `typedef struct pegasus pegasus_t`, containing USB/netdev pointers, `mii_if_info`, flags, feature bits, WoL options, URBs, RX skb, interrupt/TX buffers, cached Ethernet registers, PHY ID, and GPIO reset data. `struct usb_eth_dev` stores the device marketing name, vendor ID, product ID, and feature/private flags. Vendor ID macros and `PEGASUS_DEV`/`PEGASUS_DEV_CLASS` invocations form the supported device list.

## Control Flow
The header uses a dual-include pattern. In normal include mode it supplies definitions to `pegasus.c`. When `pegasus.c` defines `PEGASUS_DEV` and includes the header, the same device list expands into either `struct usb_eth_dev` initializers or `struct usb_device_id` entries.

## Dependencies
The header assumes Linux USB, netdevice, MII, workqueue/tasklet, and skb types are already available through `pegasus.c` includes. It is tightly coupled to `pegasus.c`'s macro expansion pattern and register-access helpers.

## Integration Points
`pegasus.c` includes this file three ways: once for definitions and twice indirectly through macro expansion for the private device table and USB match table. Feature flags from the table drive reset GPIO programming, Pegasus II setup, HomePNA/MII mode selection, and device-specific quirks.

## Risks
The dual-purpose include pattern is compact but fragile: macro names, sentinel slots, or table ordering must remain synchronized with `pegasus_ids` indices because `pegasus_probe` derives `dev_index` from the USB ID table. Adding devices requires correct feature flags or reset behavior may break. The table includes a class-qualified Belkin entry to avoid a Bluetooth ID collision, so simplification of the match macros could reintroduce false binding.

## Test/Build Signals
Build validation should ensure both macro-expansion modes compile and the generated USB device table remains aligned with `usb_dev_id`. Runtime validation should probe at least one plain Pegasus, one Pegasus II, one HomePNA-capable entry, and the Belkin collision case, confirming feature flags lead to correct setup paths.
