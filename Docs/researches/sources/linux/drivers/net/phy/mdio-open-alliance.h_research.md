# Research: sources/linux/drivers/net/phy/mdio-open-alliance.h

## Purpose

This header centralizes Open Alliance TC14 10BASE-T1S MDIO register addresses and bit definitions. It covers PLCA configuration/status registers in `MDIO_MMD_VEND2` and advanced diagnostic feature registers for harness defect detection, SQI, and SQI Plus.

## Important APIs and Data Structures

- `MDIO_OATC14_PLCA_IDVER`, `MDIO_OATC14_PLCA_CTRL0`, `MDIO_OATC14_PLCA_CTRL1`, `MDIO_OATC14_PLCA_STATUS`, `MDIO_OATC14_PLCA_TOTMR`, and `MDIO_OATC14_PLCA_BURST` define the TC14 PLCA register block.
- PLCA masks and bits include `MDIO_OATC14_PLCA_IDM`, `MDIO_OATC14_PLCA_VER`, `MDIO_OATC14_PLCA_EN`, `MDIO_OATC14_PLCA_RST`, `MDIO_OATC14_PLCA_NCNT`, `MDIO_OATC14_PLCA_ID`, and `MDIO_OATC14_PLCA_PST`.
- Diagnostic registers include `MDIO_OATC14_ADFCAP`, `MDIO_OATC14_HDD`, `MDIO_OATC14_DCQ_SQI`, and `MDIO_OATC14_DCQ_SQIPLUS`.
- Diagnostic masks include capability fields, HDD control/ready/start/valid bits, short/open status bits, and SQI/SQI Plus value fields.
- `enum oatc14_hdd_status` gives named values for cable OK, open, short, and indeterminate harness-defect status.

## Control Flow

This file has no executable control flow. It is a pure definition header. Callers include it, select `MDIO_MMD_VEND2`, then use these register addresses and masks with MDIO MMD read/modify/write helpers. The intended flow for PLCA is read ID/version, configure node count and local node ID, enable or reset PLCA, and read status. The intended flow for diagnostics is to discover capability, start or control HDD if supported, wait for ready/valid status, and translate the short/open field through `enum oatc14_hdd_status`.

## Dependencies

The header includes `<linux/mdio.h>` for MDIO MMD definitions and relies on common bit macros such as `BIT()` and `GENMASK()`. All registers are explicitly noted as located in `MDIO_MMD_VEND2`.

## Integration Points

- 10BASE-T1S PHY drivers can include this header to share Open Alliance register names rather than duplicating vendor-independent constants.
- PLCA control code can use the PLCA register and mask names to expose standard configuration through phylib or ethtool.
- Cable-diagnostic or quality reporting code can use the advanced diagnostic register definitions to report SQI, SQI Plus, and harness defect state.

## Risks

- The header only provides constants; it does not enforce MMD selection. Using these addresses against the wrong MMD will silently access unrelated registers.
- The HDD status values are standard encodings, but vendor-specific registers may be needed for more detailed fault information when status is `OATC14_HDD_STATUS_NOT_DETECTABLE`.
- Capability bits should be checked before using optional HDD, SQI, or SQI Plus registers.

## Test and Build Signals

Build validation is mainly inclusion and macro-use coverage in dependent PHY drivers. Runtime validation should check that an Open Alliance-capable 10BASE-T1S PHY reports the expected `OATC14_IDM`, accepts PLCA enable/reset writes, returns plausible PLCA status, and exposes SQI/HDD values only when advertised in `MDIO_OATC14_ADFCAP`.
