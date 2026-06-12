# Research: sources/linux/arch/arm/plat-orion/pcie.c

## Purpose
This file implements the low-level Orion PCIe controller operations: controller identification, link status, reset, DRAM window/BAR programming, and config-space reads and writes.

## Important APIs/data structures
- State/query helpers:
  - `orion_pcie_dev_id`
  - `orion_pcie_rev`
  - `orion_pcie_link_up`
  - `orion_pcie_x4_mode`
  - `orion_pcie_get_local_bus_nr`
  - `orion_pcie_set_local_bus_nr`
- Bring-up helpers:
  - `orion_pcie_reset`
  - `orion_pcie_setup`
  - internal `orion_pcie_setup_wins`
- Config-space accessors:
  - `orion_pcie_rd_conf`
  - `orion_pcie_rd_conf_tlp`
  - `orion_pcie_rd_conf_wa`
  - `orion_pcie_wr_conf`
- Important external data structure: `const struct mbus_dram_target_info *dram = mv_mbus_dram_info();`

## Control flow
- Reset flow:
  1. set the soft-reset bit in `PCIE_DEBUG_CTRL`
  2. poll link status with a short retry loop
  3. clear the reset bit
- Setup flow:
  1. `orion_pcie_setup_wins` clears existing BAR and window registers
  2. it programs one decode window per DRAM chip-select and computes total DRAM size
  3. it rounds total size up to a power of two
  4. it sets BAR1 to cover all DRAM banks
  5. `orion_pcie_setup` enables IO, memory, and bus-master bits, then unmasks PCIe interrupt lines A-D
- Config access flow:
  1. form a config address from bus, device, function, and register
  2. write the address register
  3. read or write the data register
  4. extract subword fields for 1- and 2-byte operations
- `orion_pcie_rd_conf_tlp` adds a controller-specific fallback by reading a header-log register for some nonlocal or multifunction accesses.

## Dependencies
- Depends on PCI core types/constants, ARM machine PCI support, Linux MBUS data, MMIO helpers, and delay helpers.
- Includes both `plat/pcie.h` and `plat/addr-map.h`.
- Uses `mv_mbus_dram_info()` to discover DRAM chip-select layout.

## Integration points
- Implements the public API declared in `include/plat/pcie.h`.
- Bridges platform PCI host-controller code to controller register programming.
- DRAM/MBUS integration is central: controller windows are programmed to mirror the memory controller's chip-select layout.
- The workaround read path and TLP-based read path expose hardware quirks without moving them into generic PCI code.

## Risks
- Window and BAR programming depend on precise hardware register layouts and chip-select counts; mistakes can break DMA visibility or config accesses in non-obvious ways.
- DRAM size rounding to the next power of two is necessary for BAR sizing but can hide edge cases if the memory layout is unusual.
- The TLP-header workaround path means different read APIs may return data from different hardware sources for the same logical transaction.
- Reset timing is fixed by a small polling loop and may be brittle across variants or degraded hardware.

## Test/build signals
- Build confidence requires successful compilation against PCI and MBUS support.
- Runtime validation should cover:
  - link-up detection before and after reset
  - BAR/window register programming against known DRAM layouts
  - config-space reads and writes for byte, halfword, and word sizes
  - interrupt-line enablement after setup
- Failures are likely to appear as early PCI enumeration issues, missing devices, or broken DMA reachability.
