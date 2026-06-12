# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/pci_vsc.c

## Purpose
This file implements access to the mlx5 PCI vendor-specific capability gateway. It locates the VSC capability, serializes access with a PCI config semaphore, switches gateway spaces, reads blocks through the gateway, and manipulates firmware semaphore spaces.

## Important APIs/Data Structures
Public functions are `mlx5_pci_vsc_init`, `mlx5_vsc_gw_lock`, `mlx5_vsc_gw_unlock`, `mlx5_vsc_gw_set_space`, `mlx5_vsc_gw_read_block_fast`, and `mlx5_vsc_sem_set_space`. Local bitfield macros extract and merge fields from 32-bit VSC registers. Offset constants describe control, counter, semaphore, address, and data registers plus flag/status bit positions.

## Control Flow
Initialization finds the PCI vendor capability for PFs and stores its config offset in `dev->vsc_addr`. Gateway locking takes the PCI config access lock, polls the VSC semaphore until empty, writes the counter value, and verifies ownership. Unlock writes the unlock value and releases PCI config access.

Setting a gateway space writes the requested space into the control register and optionally reads the advertised space size. Reads and writes use the address register flag handshake: writes set data then address with flag one and wait for flag zero; reads write address, wait for flag one, then read data. Block-fast reads advance by the next address returned by hardware and periodically reschedule. Semaphore setting switches to the semaphore domain, writes either a unique counter id or unlock value, then verifies the readback.

## Dependencies
The code depends on PCI config-space accessors, mlx5 core PF checks, mlx5 logging, `pci_cfg_access_lock`, `pci_channel_offline`, sleeps/rescheduling, and VSC constants from `pci_vsc.h`.

## Integration Points
`main.c` calls `mlx5_pci_vsc_init` during PCI initialization. Firmware dump, reset, or semaphore users can lock the gateway, select spaces, and read VSC-backed data. `mlx5_vsc_sem_set_space` integrates with shared firmware semaphore domains defined in `mlx5_core.h`.

## Risks
Callers must balance `mlx5_vsc_gw_lock` and `mlx5_vsc_gw_unlock`; lock failures release PCI config access internally, while successful locks leave it held. Poll loops can return `-EBUSY` if firmware does not toggle flags. Incorrect space selection or address bit validation failures return errors and can truncate block reads. This interface is PF-only and inaccessible when no VSC capability was found.

## Test/Build Signals
Test PF initialization on devices with and without VSC, lock/unlock balance, offline PCI channel behavior, invalid address rejection, block reads returning partial length on failure, and semaphore lock/unlock contention. Build coverage should include users of the header inline `mlx5_vsc_accessible`.
