# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_ipc.h

## Purpose
This header defines the Pearl PCIe boot, firmware-loading, descriptor, and host-address protocol constants shared by Pearl transport code and firmware.

## Important APIs/Data Structures
It defines endpoint state bits (`QTN_EP_HAS_UBOOT`, `QTN_EP_FW_LOADRDY`, `QTN_EP_FW_SYNC`, `QTN_EP_FW_QLINK_DONE`, `QTN_EP_FW_DONE`), root-complex state bits (`QTN_RC_PCIE_LINK`, `QTN_RC_FW_FLASHBOOT`, `QTN_RC_FW_QLINK`, `QTN_RC_FW_LOADRDY`, `QTN_RC_FW_SYNC`), HDP interrupt masks, address split/recombine macros (`QTN_HOST_HI32`, `QTN_HOST_LO32`, `QTN_HOST_ADDR`), BDA version/name sizes, firmware download block constants, TX descriptor bit fields, and `enum qtnf_fw_loadtype`.

## Control Flow
The header has no runtime control flow. Pearl firmware work and data-path code use these constants to set and poll BDA state bits, construct firmware download headers, interpret descriptor lengths and completion bits, and choose interrupt masks.

## Dependencies
It includes Linux types and local `shm_ipc_defs.h`. It depends on architecture DMA address width to define host-address conversion correctly.

## Integration Points
`pearl_pcie.c` uses the boot state flags for firmware bringup, `QTN_PCIE_FW_BUFSZ` and firmware load type enum for upload packets, `QTN_TXDONE_MASK` and `QTN_GET_LEN` for RX completion parsing, and descriptor bit fields for TX. Pearl register definitions in `pearl_pcie_regs.h` provide the MMIO locations these protocol values are written to.

## Risks
These constants are firmware ABI. Any mismatch with Pearl firmware BDA layout, descriptor format, or state bits can break boot or data transfer. The 32-bit versus 64-bit DMA address macros must match the platform DMA mask and endpoint capability. Firmware buffer sizes and retry masks determine upload behavior and can trigger timeouts if incorrect.

## Test/Build Signals
Build on both 32-bit and 64-bit DMA-address configurations if supported. Runtime signals are successful state transitions through load-ready, sync, firmware-done, and QLINK-done, correct TX/RX descriptor lengths, and absence of HHBM underrun or firmware retry loops during upload.
