# Research: sources/linux/drivers/mfd/intel-m10-bmc-pmci.c

## Purpose
This file implements the PMCI/DFL transport for Intel MAX 10 BMC devices, specifically the N6000-style interface. It creates a regmap over an indirect MMIO bridge and provides bulk flash operations for secure-update children.

## Important APIs/Data Structures
`struct m10bmc_pmci_device` embeds `struct intel_m10bmc`, stores the MMIO base, and protects flash access with `flash_mutex` and `flash_busy`. `struct indirect_ctx` backs custom regmap `reg_read` and `reg_write` callbacks. `m10bmc_pmci_flash_bulk_ops` exposes read/write/lock/unlock operations to the common BMC model.

## Control Flow
Probe maps the DFL MMIO resource, initializes the indirect-command context, clears stale commands, creates a custom regmap, initializes the flash mutex, and calls `m10bmc_dev_init()` with N6000 cells and CSR map. Indirect reads/writes program address/data registers, issue command bits, poll for ACK, then clear the command. Flash reads request the host flash mux, read FIFO blocks, release the mux, and serialize with the mutex; writes require an active write lock.

## Dependencies
It depends on the DFL bus, MMIO polling helpers, regmap custom bus callbacks, MFD core, and M10 BMC N6000 register definitions.

## Integration Points
It registers `n6000bmc-hwmon` and `n6000bmc-sec-update` children and imports the common M10 BMC core namespace.

## Risks
Timeouts on indirect commands or flash FIFO operations are primary failure modes. Flash write assumes firmware controls the mux and warns if lock state is inconsistent.

## Test/Build Signals
Runtime validation includes DFL ID match `{FME_ID, 0x12}`, successful indirect regmap creation, sysfs groups from the core, and flash read/write paths returning without timeout.
