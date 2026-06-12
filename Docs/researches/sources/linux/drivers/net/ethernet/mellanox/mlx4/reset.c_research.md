# Research: sources/linux/drivers/net/ethernet/mellanox/mlx4/reset.c

## Purpose

`reset.c` implements `mlx4_reset`, the device-level hardware reset routine for mlx4 adapters. It saves PCI configuration state, obtains the adapter reset semaphore, writes the reset register, waits for the PCI device to return, and restores selected PCI/PCIe configuration registers.

## Important APIs and Data Structures

- `mlx4_reset(struct mlx4_dev *dev)`: performs the reset and returns `0` or a negative error.
- Local saved `hca_header`: 256-byte PCI configuration snapshot stored as 64 dwords.
- Reset register constants:
  - `MLX4_RESET_BASE`: BAR0 offset for reset register mapping.
  - `MLX4_RESET_SIZE`: ioremap size.
  - `MLX4_SEM_OFFSET`: hardware semaphore offset.
  - `MLX4_RESET_OFFSET`: reset trigger offset.
  - `MLX4_RESET_VALUE`: value written to trigger reset.
- Timeout constants: `MLX4_SEM_TIMEOUT_JIFFIES` and `MLX4_RESET_TIMEOUT_JIFFIES`.

## Control Flow

The function allocates memory for the PCI config snapshot, locates the PCIe capability, and reads the first 64 dwords of PCI config space while intentionally skipping dwords 22 and 23 because the source comments mark them special. It maps the reset register window from BAR0 plus `MLX4_RESET_BASE`.

Before resetting, it polls the hardware semaphore at `MLX4_SEM_OFFSET` until it reads zero or the 10-second timeout expires. If the semaphore remains held, reset aborts with `-EAGAIN`. Once acquired, it writes `MLX4_RESET_VALUE` to the reset offset, unmaps the reset window, waits one second as required by device documentation, then polls `PCI_VENDOR_ID` for up to two seconds until the device is visible again.

After the device returns, it restores PCIe Device Control and Link Control registers if the PCIe capability exists. It then restores the first 16 dwords of PCI config space, skipping `PCI_COMMAND` until the end, and finally restores `PCI_COMMAND`. All failure exits free the saved header.

## Dependencies

- Uses PCI APIs: `pci_read_config_dword`, `pci_read_config_word`, `pci_write_config_dword`, `pci_pcie_cap`, and `pcie_capability_write_word`.
- Uses MMIO helpers `ioremap`, `iounmap`, `readl`, and `writel`.
- Uses Linux timing helpers `jiffies`, `time_before`, `HZ`, and `msleep`.
- Uses device access through `dev->persist->pdev`.
- Uses mlx4 logging helpers `mlx4_err`.

## Integration Points

- Called by mlx4 device recovery/probe paths that need a full adapter reset before firmware/device initialization continues.
- Assumes BAR0 is available and points to the HCA register aperture.
- Preserves PCI/PCIe configuration required for the rest of the driver stack to resume normal PCI operation after device reset.
- Reset success is a prerequisite for later command, profile, table, port, MR, and QP initialization.

## Risks

- Only 256 bytes of PCI config space are saved, and the source explicitly questions whether the full 4 KiB PCIe config header should be preserved.
- Config dwords 22 and 23 are skipped on save and therefore not restored; that behavior is intentional but hardware-specific.
- If the hardware semaphore is held by flash update or another agent, reset fails rather than forcing progress.
- The reset wait is fixed at one second plus a two-second PCI vendor polling window; slow devices may fail with `-ENODEV`.
- Restoring `PCI_COMMAND` last is important because enabling memory/bus-master bits too early could expose partially restored config state.

## Test and Build Signals

- Build should resolve PCI, MMIO, delay, and mlx4 logging dependencies.
- Runtime reset tests should verify successful semaphore acquisition, reset write, PCI vendor reappearance, and restored PCIe Device/Link Control values.
- Failure-injection tests should cover allocation failure, config read/write failure, ioremap failure, semaphore timeout, and device-not-returned timeout.
- Post-reset validation should run normal mlx4 initialization to prove command interface, BAR access, and resource setup still work after restored PCI state.
