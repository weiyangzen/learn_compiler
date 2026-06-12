# Research: sources/linux/drivers/net/ethernet/micrel/ks8851_par.c

## Purpose

`ks8851_par.c` implements the parallel-bus transport for the KS8851 common Ethernet driver, targeting the KSZ8851-16MLL compatible device exposed as a platform device. It supplies the bus-specific locking, 16-bit register access, FIFO read/write, synchronous TX path, endian-strap validation, platform probe/remove, OF match table, PM hook wiring, and module registration.

The file does not implement the full network policy. Instead, it embeds `struct ks8851_net`, fills the callback table expected by `ks8851_common.c`, sets a parallel-specific interrupt mask, maps platform MMIO resources, and delegates common setup and teardown to `ks8851_probe_common()` and `ks8851_remove_common()`.

## Important APIs and Data Structures

- `struct ks8851_net_par` is the parallel private state. It embeds `struct ks8851_net`, a `spinlock_t lock`, a data register mapping `hw_addr`, a command register mapping `hw_addr_cmd`, and a cached command-register value.
- `to_ks8851_par()` converts common state back to the parallel container.
- `ks8851_lock_par()` and `ks8851_unlock_par()` use `spin_lock_bh()` and `spin_unlock_bh()` to serialize access without sleeping.
- `ks_check_endian()` validates the KS8851-16MLL EESK endian strap by issuing a specially constructed CIDER read and expecting zero when byte-enable ordering is correct.
- `ks8851_wrreg16_par()` and `ks8851_rdreg16_par()` build command words from the register offset plus byte-enable bits and then write/read the data register.
- `ks8851_rdfifo_par()` reads RX FIFO data with `ioread16_rep()`.
- `ks8851_wrfifo_par()` writes TX frame id, length, and payload with `iowrite16()` and `iowrite16_rep()`.
- `ks8851_start_xmit_par()` is the transport-specific netdev TX callback used by common code.
- `ks8851_probe_par()` and `ks8851_remove_par()` are platform driver entry points.

## Control Flow

Probe starts in `ks8851_probe_par()`. It allocates a managed Ethernet device sized for `struct ks8851_net_par`, initializes the common callback pointers to the parallel operations, sets `rc_ier` to link-change, RX-done, and RX-process-stop interrupts, initializes the parallel spinlock, maps platform resource 0 as the data window and resource 1 as the command window, validates endian strap wiring with `ks_check_endian()`, obtains the platform IRQ, and calls `ks8851_probe_common()`.

Register access uses a two-window protocol. For a register read or write, the driver first writes a command word to `hw_addr_cmd`. The command word includes the register address and selected byte-enable bits based on `reg & 0x02`. It then accesses `hw_addr` to perform the actual 16-bit data transfer.

Transmit is synchronous in `ks8851_start_xmit_par()`. Under the parallel lock, it reads `KS_TXMIR` and checks for `skb->len + 12` bytes of available TX memory. If there is space, it starts FIFO access by setting `RXQCR_SDA`, writes the frame header and aligned payload through `ks8851_wrfifo_par()`, restores `KS_RXQCR`, triggers TX queue memory auto-enqueue with `TXQCR_METFE`, polls `KS_TXQCR` until the enqueue bit clears, and completes the skb through `ks8851_done_tx()`. If space is insufficient or polling times out, it returns `NETDEV_TX_BUSY`.

RX FIFO access is called by `ks8851_common.c` after it has read status/length and enabled FIFO access. The parallel implementation reads 16-bit repeated data from the data window into the caller's buffer, offset by one 16-bit word to align with the common RX buffer layout.

Removal calls `ks8851_remove_common()`. Platform driver registration is done with `module_platform_driver(ks8851_driver)`.

## Dependencies

- Linux platform-device, OF match, netdevice, etherdevice, ethtool, IRQ, I/O polling, and MII headers.
- `ks8851.h` for the common state structure, register definitions, callback ABI, PM ops, and `ks8851_done_tx()`.
- MMIO accessors `iowrite16()`, `ioread16()`, `ioread16_rep()`, and `iowrite16_rep()` implement all parallel bus transfers.
- `readx_poll_timeout_atomic()` is used to wait for `TXQCR_METFE` to clear after enqueue.
- Common driver functions `ks8851_probe_common()` and `ks8851_remove_common()` are required external symbols from `ks8851_common.c`.

## Integration Points

- Binds to OF compatible string `"micrel,ks8851-mll"` and platform driver name `"ks8851"`.
- Uses common PM operations through `.pm = &ks8851_pm_ops`.
- Supplies common-driver callbacks for lock/unlock, register read/write, FIFO read/write, and start_xmit.
- Uses platform resources 0 and 1 as separate data and command MMIO windows and platform IRQ 0 as the netdevice IRQ.
- Shares the common netdevice, ethtool, MII, EEPROM, RX filtering, and power-management logic through the embedded `struct ks8851_net`.

## Risks

- The parallel lock is a spinlock with bottom halves disabled. All parallel callbacks must remain non-sleeping; adding a sleeping operation under this lock would be invalid.
- The endian strap check is hardware-specific and probe-fatal. Boards with incorrect EESK strap wiring will fail before common probe.
- TX is synchronous and polls up to a large timeout. If hardware fails to clear `TXQCR_METFE`, the path returns busy after holding the bus lock for the polling period.
- `ks8851_rdfifo_par()` writes into `(u16 *)buff + 1`, matching common RX buffer expectations. That offset is subtle and coupled to `ks8851_rx_pkts()` allocation and status-header handling.
- TX payload writes use `ALIGN(txp->len, 4)` but `iowrite16_rep()` length is `len / 2`. Alignment and skb data validity must match hardware FIFO requirements.
- The platform resources must be ordered correctly. Swapping data and command windows would produce register-access failures.

## Test and Build Signals

- Build signals include successful compilation against `ks8851.h` and exported common symbols, plus availability of platform driver, OF, MMIO, and polling APIs.
- Module metadata is `MODULE_DESCRIPTION("KS8851 Network driver")`, `MODULE_LICENSE("GPL")`, and parameter `message` for verbosity.
- Runtime probe signals include successful mapping of two MMIO resources, endian check success, valid platform IRQ, and successful common probe with chip-id validation.
- Functional tests should cover interface up/down, parallel TX under adequate and inadequate TX memory, RX packet delivery through `ioread16_rep()`, link-change interrupts, RX-process-stop filter updates, and suspend/resume through the shared PM ops.
