# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_phy.c

## Purpose
`aq_phy.c` implements MDIO/PHY helpers for Atlantic hardware. It serializes MDIO access through firmware semaphores, reads and writes MMD registers, discovers the PHY address, validates PHY identity, and disables PHY PTP blocks on devices marked with the bad-PTP quirk.

## Important APIs/Data Structures
- `aq_mdio_busy_wait()` polls the hardware MDIO busy bit.
- `aq_mdio_read_word()` and `aq_mdio_write_word()` perform Clause 45-style address and data commands through Atlantic MDIO interface registers.
- `aq_phy_read_reg()` and `aq_phy_write_reg()` acquire/release the MDIO firmware semaphore and wrap raw MDIO word access.
- `aq_phy_init_phy_id()` scans PHY IDs up to `HW_ATL_PHY_ID_MAX`.
- `aq_phy_init()` reads PMA/PMD identifier registers and validates that the PHY responds.
- `aq_phy_disable_ptp()` clears the PTP disable mask in a fixed set of vendor registers.

## Control Flow
MDIO reads first write the target register address, execute an address operation, wait for the MDIO engine to idle, execute a read operation, wait again, and read the result register. Writes follow the same address phase, then write data and execute a write operation. Public PHY read/write helpers guard those operations with `hw_atl_sem_mdio_get()` polling and release the semaphore through `hw_atl_reg_glb_cpu_sem_set()`.

PHY initialization scans possible PHY addresses when `phy_id` is unset, then reads PMA/PMD ID registers 2 and 3. A full `0xffffffff` result resets `phy_id` to the sentinel and fails.

## Dependencies
This file depends on `aq_phy.h`, which provides MDIO constants, low-level hardware accessors from `hw_atl_llh*`, and `aq_hw_s`. It uses Linux `readx_poll_timeout_atomic()` and MDIO MMD constants.

## Integration Points
`aq_nic_init()` calls `aq_phy_init()` for Atlantic twisted-pair hardware and calls `aq_phy_disable_ptp()` when hardware capabilities include `AQ_NIC_QUIRK_BAD_PTP`. B0 PTP external timestamp support uses `aq_phy_read_reg()` and `aq_phy_write_reg()` to access PCS registers for GPIO timestamping.

## Risks
- `aq_phy_read_reg()` returns `0xffff` on semaphore timeout, which can be indistinguishable from a real all-ones register value in some contexts.
- MDIO semaphore acquisition uses atomic polling with a 100 ms timeout; firmware stalls can delay initialization paths.
- `aq_phy_disable_ptp()` depends on hard-coded vendor registers and bit semantics.

## Test/Build Signals
Useful tests include PHY discovery on known valid hardware, behavior when no PHY responds, semaphore timeout handling, and PTP-disable quirk verification on AQC111/AQC112-like devices. Build signals include availability of low-level `hw_atl_*mdio*` accessors and MDIO MMD constants.
