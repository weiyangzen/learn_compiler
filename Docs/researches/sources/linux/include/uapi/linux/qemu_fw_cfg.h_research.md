# Research: sources/linux/include/uapi/linux/qemu_fw_cfg.h

## Purpose
Defines the QEMU fw_cfg selector values, file table entry layout, DMA access descriptor, and vmcoreinfo structure.

## Important APIs/Data Structures
Exports fw_cfg item selectors for signatures, IDs, command line, initrd, kernel, boot device, file directory, DMA interface bits, `struct fw_cfg_file`, `struct fw_cfg_dma_access`, and `struct fw_cfg_vmcoreinfo`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `fw_cfg_file`, `fw_cfg_dma_access`, `fw_cfg_vmcoreinfo`. Representative enums: none found in this header. Representative macros: `_LINUX_FW_CFG_H`, `FW_CFG_ACPI_DEVICE_ID`, `FW_CFG_SIGNATURE`, `FW_CFG_ID`, `FW_CFG_UUID`, `FW_CFG_RAM_SIZE`, `FW_CFG_NOGRAPHIC`, `FW_CFG_NB_CPUS`, `FW_CFG_MACHINE_ID`, `FW_CFG_KERNEL_ADDR`, `FW_CFG_KERNEL_SIZE`, `FW_CFG_KERNEL_CMDLINE`, `FW_CFG_INITRD_ADDR`, `FW_CFG_INITRD_SIZE`, `FW_CFG_BOOT_DEVICE`, `FW_CFG_NUMA`.

## Control Flow
Guest firmware or kernel code selects fw_cfg items or submits a DMA descriptor; QEMU returns configuration blobs, file-table metadata, kernel/initrd/cmdline data, or vmcoreinfo addresses.

## Dependencies
Includes `linux/types.h`; structures use big-endian fields for the fw_cfg protocol where declared. Direct includes: `linux/types.h`. Include guard: `_LINUX_FW_CFG_H`.

## Integration Points
Used by QEMU guests, boot paths, crash dump setup, firmware loaders, and tooling that consumes fw_cfg files.

## Risks
This ABI mirrors QEMU device protocol. Endianness, file-name length, selector constants, and DMA control bits must match the virtual device exactly.

## Test/Build Signals
Signals include guest kernel build coverage, QEMU boot smoke tests, fw_cfg file-directory reads, DMA read/write tests, and vmcoreinfo validation under crash-kernel scenarios.
