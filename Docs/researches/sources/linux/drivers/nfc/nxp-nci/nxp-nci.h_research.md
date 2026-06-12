# Research: sources/linux/drivers/nfc/nxp-nci/nxp-nci.h

## Purpose
Defines the internal interface between the NXP NCI generic core, firmware downloader, and physical transports. It provides firmware framing constants, mode definitions, PHY callback contracts, and shared private structures.

## Important APIs/data structures
Important constants are `NXP_NCI_FW_HDR_LEN`, `NXP_NCI_FW_CRC_LEN`, and `NXP_NCI_FW_FRAME_LEN_MASK`. `enum nxp_nci_mode` distinguishes cold, NCI, and firmware modes. `struct nxp_nci_phy_ops` defines `set_mode` and `write`. `struct nxp_nci_fw_info` and `struct nxp_nci_info` hold firmware download state and core device state.

## Control flow
The header declares the core lifecycle (`nxp_nci_probe/remove`), firmware lifecycle (`nxp_nci_fw_download`, worker, receive frame, work complete), and the mode/write callbacks used by core and firmware paths.

## Dependencies
Depends on Linux completion, firmware, NFC, and NCI core headers. It is private to the `nxp-nci` directory.

## Integration points
Included by `core.c`, `firmware.c`, and `i2c.c`. The I2C transport fills `nxp_nci_phy_ops`; the core initializes `nxp_nci_info`; firmware logic mutates `fw_info` under the same lock.

## Risks
The shared `mode` field is the routing key for transport IRQs and send validation, so mode transitions must remain consistent. `max_payload` controls firmware chunk sizing; too small a payload relative to firmware header/CRC lengths would underflow chunk calculations.

## Test/build signals
Compile-time validation appears when all three NXP NCI objects link. Runtime validation is correct cold/NCI/firmware mode switching and successful firmware chunks constrained by `max_payload`.
