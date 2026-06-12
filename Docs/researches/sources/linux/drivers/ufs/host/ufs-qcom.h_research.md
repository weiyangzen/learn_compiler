# Research: sources/linux/drivers/ufs/host/ufs-qcom.h

## Purpose
This header defines Qualcomm-specific UFS controller register offsets, bit masks, MPHY/UniPro attributes, helper macros, and variant-private structures consumed by `ufs-qcom.c`.

## Important APIs and Data Structures
Important structures are `struct ufs_qcom_host`, `struct ufs_hw_version`, `struct ufs_qcom_testbus`, `struct ufs_qcom_drvdata`, and `struct ufs_eom_coord`. The header declares `ufs_qcom_testbus_config()` and provides inline reset helpers `ufs_qcom_assert_reset()` and `ufs_qcom_deassert_reset()`. It also defines MCQ address constants, ESI limits, test-bus selector constants, ICE capability bits, debug register ranges, clock-cycle masks, and RX FOM/EOM coordinate data.

## Control Flow
The header itself has no active control flow, but it encodes the data used by Qualcomm init, debug, MCQ, crypto, and link tuning flows. `ufs-qcom.c` populates `struct ufs_qcom_host`, reads controller revision into `struct ufs_hw_version`, uses the reset helpers during host reset, selects test-bus routes with `struct ufs_qcom_testbus`, and uses `sw_rx_fom_eom_coords_g6` while scanning or deriving RX figure of merit data.

## Dependencies
It includes Linux reset-controller/reset interfaces, Qualcomm ICE declarations, and UFSHCD definitions. Many constants reference UFS/UniPro symbols such as `PA_HS_MODE_B` and UFS EOM masks supplied by broader UFS headers.

## Integration Points
The definitions are private to the Qualcomm host driver, but they form its contract with Qualcomm controller MMIO, UniPro DME attributes, MCQ register layout, reset-controller registration, and inline crypto configuration. The `ufs_qcom_drvdata` structure is the bridge between OF match data and selected variant behavior.

## Risks
Register offsets and bit fields are hardware contracts; incorrect values can break clocks, MCQ, test bus, ICE, or debug dumps. The header contains static coordinate and mask tables used by tuning code, so mismatches with actual PHY generations can produce misleading FOM results. The `ceil` macro name is broad and could conflict if included into wider contexts, though this header is local to the driver.

## Test and Build Signals
Build signals are successful compilation of `ufs-qcom.c` with this header and no missing UFS, reset, or ICE symbols. Runtime validation is indirect: correct controller revision decoding, reset behavior, MCQ base/stride programming, debug dump readability, and stable link tuning on supported Qualcomm SoCs.
