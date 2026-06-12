# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/gaudi2_fw_if.h

## Purpose
This header defines a narrow firmware interface for Gaudi2 boot, mailbox placement, power-state encoding, reset-source reporting, and redundancy/binning state. It is an ABI contract between host driver code and on-device firmware components.

## Important APIs/Data Structures
- Boot and image placement constants: `UBOOT_FW_OFFSET`, `LINUX_FW_OFFSET`, `GAUDI2_DCCM_BASE_ADDR`.
- Mailbox layout constants: `GAUDI2_MAILBOX_BASE_ADDR`, per-endpoint TX/RX sizes and derived addresses/offsets.
- Operational constants: `GAUDI2_EVENT_QUEUE_MSIX_IDX`, `GAUDI2_PLL_FREQ_LOW`, `GAUDI2_NUM_MME`, watchdog GPIO calculations.
- `POWER_MODE_LEVELS` defines reduced-power operating points.
- `enum gaudi2_fw_status` defines staged firmware bring-up states for PID/ARC0, ARM Linux, and management ARC1.
- `enum gaudi2_rst_src` is a reset-source bitmap including cold, manual, watchdog, FLR, and ECC-driven resets.
- `struct gaudi2_redundancy_ctx` is a packed little-endian structure describing disabled/redundant HBM, EDMA, TPC, VDEC, MME, NIC, router, and isolation masks.

## Control Flow
The implied bring-up flow is: place firmware images at fixed offsets, use the SRAM mailbox windows for ARM and ARC communication, observe status progression through `gaudi2_fw_status`, and exchange redundancy/binning state through `gaudi2_redundancy_ctx`. Reset handlers interpret `gaudi2_rst_src` bits to classify the reboot reason.

## Dependencies
The header relies on kernel integer types such as `__le32`, `__le64`, and `__u8`. Semantically it depends on firmware using the same packed layout, little-endian field encoding, and mailbox address scheme.

## Integration Points
- Boot-loader and firmware-loading code.
- Mailbox transport between host, ARM Linux, and ARC firmware.
- Device health reporting and redundancy-aware feature masking.
- Reset diagnosis paths that persist or inspect reset-source state.

## Risks
- This is ABI-sensitive; changing sizes, packing, or endianness would break host/firmware interoperability.
- Fixed addresses and offsets assume the surrounding memory map is correct for the target ASIC stepping.
- `POWER_MODE_LEVELS` is encoded as a macro list, so callers must expand it carefully.

## Test/Build Signals
Compilation verifies the type contract. Runtime signals are stronger: successful firmware boot progression, functional mailbox traffic, correct reset-source reporting after induced reset paths, and consistency between redundancy masks and the device features exposed to higher layers.
