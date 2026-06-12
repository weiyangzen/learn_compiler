# Research: sources/linux/drivers/net/ethernet/freescale/fec_mpc52xx.h

## Purpose

`fec_mpc52xx.h` is the hardware contract header for the MPC5200/MPC52xx FEC driver. It defines receive/transmit ring sizes, reset/watchdog constants, the full memory-mapped FEC register layout, interrupt/status/control bit definitions, MII frame encodings, FIFO/reset/transmit state bits, and the exported MDIO platform driver symbol used by the main MPC52xx FEC module.

## Important APIs/data structures

- `struct mpc52xx_fec` maps the MPC52xx FEC register block from offset `0x000` through the RMON/IEEE counter area and reserved gaps. The main driver uses field-addressed `in_be32`/`out_be32` access into this structure.
- Tunables: `FEC_RX_BUFFER_SIZE` includes CRC space, `FEC_RX_NUM_BD`, `FEC_TX_NUM_BD`, `FEC_RESET_DELAY`, and `FEC_WATCHDOG_TIMEOUT`.
- Interrupt definitions include event and mask bits for heartbeat, babbling Rx/Tx, graceful stop, Tx frame interrupt, MII completion, collisions, FIFO underflow/errors, and Rx FIFO errors. `FEC_IMASK_ENABLE` intentionally excludes MII.
- Control definitions cover receive control (`FEC_RCNTRL_*`), transmit control (`FEC_TCNTRL_*`), Ethernet control (`FEC_ECNTRL_*`), MII data frame fields, pause opcode/type, FIFO watermark/status/control, reset control, and transmit FSM CRC bits.
- `extern struct platform_driver mpc52xx_fec_mdio_driver` lets `fec_mpc52xx.c` register the companion MDIO driver before the MAC driver.

## Control flow

There is no executable control flow in this header. Its definitions drive these runtime flows in users:

- Hardware init/reset writes `ecntrl`, FIFO controls, pause opcode, watermark, CRC FSM, individual/group hash registers, and `mii_speed`.
- Start/stop paths program `r_cntrl`, `x_cntrl`, `ievent`, `imask`, `ecntrl`, and `r_des_active`.
- Interrupt handlers decode `ievent` using the event masks and clear handled bits.
- MDIO transfers construct `mii_data` frames using the MII field macros and wait for `FEC_IEVENT_MII`.

## Dependencies

- Includes `<linux/phy.h>` for PHY-related types used by the driver ecosystem.
- Assumes the MPC52xx FEC register block layout and big-endian register access in users.
- The MDIO driver declaration depends on `fec_mpc52xx_phy.c` exporting the symbol.

## Integration points

- Directly included by `fec_mpc52xx.c` and `fec_mpc52xx_phy.c`.
- Provides the common register and bit namespace shared by the MAC and MDIO drivers.
- The register map aligns with OF resource sizing checks in `mpc52xx_fec_probe()`.

## Risks

- `struct mpc52xx_fec` layout is ABI-critical for MMIO; changing reserved fields or ordering shifts every later register.
- `FEC_IMASK_ENABLE` excludes MII by design. Adding MII to the main MAC interrupt mask could conflict with the MDIO driver's polling/completion logic.
- Ring and buffer-size constants are embedded in BestComm task initialization and Rx buffer allocation; changing them affects DMA queue sizing and maximum accepted frame length.
- MII field masks and shifts must match the hardware format or PHY access will time out or access the wrong register.

## Test/build signals

- Compile signal is successful inclusion by both MPC52xx MAC and MDIO source files.
- Probe resource-size check against `sizeof(struct mpc52xx_fec)` is the main runtime guard for register-map compatibility.
- Hardware test signals include reset completing before `FEC_RESET_DELAY`, MDIO completion via `FEC_IEVENT_MII`, FIFO errors remaining clear, and RMON/IEEE counters readable through the mapped structure.
