# Research: sources/linux/drivers/net/ethernet/smsc/smsc911x.c

## Purpose
This file implements the platform driver for SMSC LAN911x/LAN921x/LAN922x/LAN9250 Ethernet controllers. It handles MMIO register access, power resources, MAC/PHY setup, MDIO bus operations, NAPI receive polling, FIFO transmit, interrupts, multicast filtering, ethtool register/EEPROM access, runtime/system power management, and platform/OF/ACPI binding.

## Important APIs/Data Structures
- `struct smsc911x_data` is the private netdev state: MMIO base, chip ID/revision, generation/workaround selector, copied platform config, MAC and device spinlocks, MDIO bus, PHY state, NAPI object, multicast update state, register-operation table, regulators, reset GPIO, and clock.
- `struct smsc911x_ops` abstracts standard versus shifted register layouts with `reg_read`, `reg_write`, `rx_readfifo`, and `tx_writefifo`.
- Netdev entry points are `smsc911x_open`, `smsc911x_stop`, `smsc911x_hard_start_xmit`, `smsc911x_get_stats`, `smsc911x_set_multicast_list`, `smsc911x_set_mac_address`, and optional polling controller.
- Ettool operations expose driver info, message level, register dump, EEPROM get/set, timestamp info, and PHY link settings.
- Platform driver hooks are `smsc911x_drv_probe`, `smsc911x_drv_remove`, `smsc911x_suspend`, and `smsc911x_resume`.

## Control Flow
Probe obtains the memory and IRQ resources, allocates an Ethernet device, maps the register block, requests regulators/reset GPIO/clock, parses device properties or platform data, selects standard or shifted register operations, enables runtime PM, initializes the chip, creates the MDIO bus, registers the netdev, and chooses a MAC address from configuration, EEPROM/hardware, or a random fallback.

Initialization waits for `PMT_CTRL_READY_`, verifies byte ordering with `BYTE_TEST`, optionally applies `WORD_SWAP`, identifies the chip generation from `ID_REV`, optionally preserves a bootloader-programmed MAC address, performs PHY and MAC resets, adds NAPI, and installs netdev/ethtool operations.

Opening the interface connects the PHY if needed, performs a soft reset, programs FIFO/AFC/VLAN/GPIO/MAC address state, disables and configures interrupts, requests the IRQ, verifies the interrupt line with a software interrupt, starts the PHY, enables NAPI, enables RX/TX interrupt sources, enables MAC TX/RX, turns on TX, and starts the netdev queue. TX writes command words plus skb payload into `TX_DATA_FIFO`; RX interrupts schedule NAPI, and `smsc911x_poll()` drains RX status/data FIFOs, discards errored packets, constructs skbs, and re-enables RX interrupts when complete.

Stop disables master interrupts, stops the queue and NAPI, accounts dropped/status counters, frees IRQ, stops/disconnects the PHY, drops carrier, and releases runtime PM. Removal unregisters the netdev and MDIO bus, releases MMIO mapping/resource ownership, disables/free resources, frees the netdev, and disables runtime PM.

## Dependencies
- Linux platform driver, netdevice, NAPI, PHYLIB/MDIO, ethtool, runtime PM, regulator, clock, GPIO descriptor, OF/ACPI property APIs, and MMIO accessors.
- Local register definitions from `smsc911x.h`.
- Platform configuration from `struct smsc911x_platform_config` and device properties such as `reg-io-width`, `reg-shift`, IRQ polarity/type flags, forced PHY mode, and saved MAC address.

## Integration Points
- Binds as platform driver `smsc911x`, OF compatible `smsc,lan9115`, ACPI ID `ARMH9118`, and platform alias `platform:smsc911x`.
- Registers an MDIO bus named `smsc911x-mdio` and connects the first PHY through PHYLIB, limiting speed to 100 Mbps and enabling asymmetric pause support.
- Runtime PM wraps register/MDIO access and interface open/close; regulators `vdd33a` and `vddvario`, optional reset GPIO, and optional clock gate hardware availability.
- Ettool integrates with user diagnostics and EEPROM mutation. Network stack integration is through normal `net_device_ops`, NAPI, multicast hash filtering, and PHY ioctl support.

## Risks
- MAC CSR accesses require `mac_lock`, while raw register accesses are serialized by `dev_lock`; violating those locking domains can race indirect MAC/MDIO operations.
- Older chip generations cannot update multicast/MAC state while RX is active; the driver has an RX-stop interrupt workaround that can regress if interrupt or pending-state handling changes.
- Soft reset depends on PHY power state and generation-specific energy-detect handling. Missing those steps can make reset fail on LAN9210/LAN922x/LAN9250-family hardware.
- FIFO TX does not keep the skb after writing it; queue stop/wake depends on FIFO free-space thresholds and TX status interrupts being configured correctly.
- EEPROM writes are byte-at-a-time and enabled through GPIO configuration; mistakes can corrupt persistent device data.

## Test/Build Signals
- Build coverage should include platform, OF, ACPI, PM, and optional netpoll configurations.
- Probe success signals include `BYTE_TEST` reading `0x87654321`, recognized `ID_REV`, registered MDIO bus, registered netdev, and a valid printed MAC address.
- Interface-up signals include software interrupt self-test pass, PHY attach/start, NAPI receive activity, TX FIFO status accounting, and ethtool register dumps without MAC-busy timeouts.
- Suspend/resume should show the device entering PMT wake/energy-detect mode and waking by `BYTE_TEST` write with `PMT_CTRL_READY_` restored.
