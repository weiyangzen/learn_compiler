# Research: sources/linux/drivers/nfc/microread/microread.h

## Purpose
This header defines the transport-facing interface for the Inside Secure Microread NFC HCI core.

## Important APIs/Data Structures
It defines `DRIVER_DESC` and declares `microread_probe` and `microread_remove`. Probe accepts a transport PHY identifier, `nfc_phy_ops`, LLC name, transport headroom/tailroom, transport payload size, and an output `struct nfc_hci_dev **`.

## Control Flow
The header itself has no runtime flow. A transport driver allocates its PHY state, calls `microread_probe` to register the HCI NFC device, stores the returned HCI device, and later calls `microread_remove`.

## Dependencies
The header includes `<net/nfc/hci.h>` for `struct nfc_hci_dev`, `struct nfc_phy_ops`, and NFC HCI declarations.

## Integration Points
`microread.c` implements the declared APIs. `i2c.c` calls them with SHDLC LLC and I2C frame sizes; `mei.c` calls them with NOP LLC and MEI frame sizes.

## Risks
The probe signature bakes transport sizing into core allocation. Incorrect headroom/tailroom/payload values from a transport can corrupt framing or cause oversized packets. Transport lifetime must ensure `phy_id` remains valid until `microread_remove` completes.

## Test/Build Signals
Compile all Microread transport modules against this header. Runtime probe should return a non-NULL HCI device and remove should unregister/free it without leaking the transport-owned PHY.
