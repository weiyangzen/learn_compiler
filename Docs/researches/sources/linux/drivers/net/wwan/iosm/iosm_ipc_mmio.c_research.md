# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_mmio.c

## Purpose
This file abstracts the modem scratchpad MMIO area. It validates CP boot state, reads execution and IPC status, copies chip info, configures AP shared-memory context, and advertises CP capabilities.

## Important APIs/Data Structures
Exports include `ipc_mmio_init`, `ipc_mmio_update_cp_capability`, `ipc_mmio_get_exec_stage`, `ipc_mmio_copy_chip_info`, `ipc_mmio_get_ipc_state`, `ipc_mmio_get_rom_exit_code`, `ipc_mmio_config`, `ipc_mmio_set_psi_addr_and_size`, `ipc_mmio_set_contex_info_addr`, and `ipc_mmio_get_cp_version`.

## Control Flow
Initialization allocates `struct iosm_mmio`, stores the MMIO base, polls for a valid execution stage, validates chip-info size, and fills static offsets. Later, boot code writes PSI DMA address and size, IPC init writes AP memory window and protocol context address, and runtime setup reads CP version/capability bits to select MUX Lite or Aggregation plus UL credit support.

## Dependencies
It uses Linux I/O accessors, non-atomic 64-bit I/O, delay APIs, device logging, and MUX capability enums.

## Integration Points
PCIe passes the scratchpad mapping to IMEM, IMEM and flash read phase/status, protocol stores context info address here, and MUX setup reads capabilities here.

## Risks
Offsets are hardware/firmware ABI. Invalid chip-info size aborts init. Missing endian or 64-bit accessor correctness can break DMA address publication.

## Test/Build Signals
Runtime signals include valid execution stage within timeout, expected 60-byte chip info, correct CP version, MUX capability selection, and CP accepting context/PSI addresses.
