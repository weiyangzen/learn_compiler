# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_mdio.h

## Purpose

`hclge_mdio.h` declares the PF driver's MDIO and PHY-facing API. It is the small public header used by PF code that needs to configure an MDIO bus, connect or disconnect a PHY, start or stop PHY state machines, or read/write PHY registers through HCLGE firmware commands.

## Important APIs and Data Structures

- Forward declaration: `struct hclge_dev`.
- Includes `hnae3.h` for `struct hnae3_handle`.
- Declares:
  - `hclge_mac_mdio_config(struct hclge_dev *hdev)`
  - `hclge_mac_connect_phy(struct hnae3_handle *handle)`
  - `hclge_mac_disconnect_phy(struct hnae3_handle *handle)`
  - `hclge_mac_start_phy(struct hclge_dev *hdev)`
  - `hclge_mac_stop_phy(struct hclge_dev *hdev)`
  - `hclge_read_phy_reg(struct hclge_dev *hdev, u16 reg_addr, u16 *val)`
  - `hclge_write_phy_reg(struct hclge_dev *hdev, u16 reg_addr, u16 val)`

## Control Flow

This header has no executable control flow. It establishes the call surface used by probe/open/close/remove and PHY configuration code. The implementation in `hclge_mdio.c` provides the actual sequencing: bus registration, PHY connection, PHY start/stop, and firmware-backed register access.

## Dependencies

- Depends on `hnae3.h` for handle typing.
- Implementation depends on Linux PHY/MDIO APIs and HCLGE command descriptors, but this header intentionally exposes only PF device/handle pointers and simple register access arguments.

## Integration Points

- Included by code paths that initialize board PHY support and attach the netdev to PHYLIB.
- Used by lifecycle code to start and stop PHY operation with the PF netdev.
- Used by MAC/PHY control paths that need direct PHY register access, such as page-based PHY feature configuration.

## Risks

- The API mixes `struct hclge_dev *` and `struct hnae3_handle *`, so callers must pass the correct context for device-level versus netdev/client-level operations.
- Register read/write helpers expose raw 16-bit PHY register access; callers must enforce valid pages/registers and serialization if needed.
- Because the header hides whether a PHY exists, callers should tolerate no-op behavior from connect/start/stop functions when `phydev` is absent.

## Test and Build Signals

- Build coverage should confirm all declared functions match `hclge_mdio.c` definitions.
- Runtime signals are indirect: successful PHY attachment, no-op behavior on PHY-less boards, and successful PHY register reads/writes through higher-level features.
