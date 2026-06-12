# Research: sources/linux/drivers/dma/bestcomm/gen_bd.c

## Purpose
This file implements generic BestComm buffer-descriptor task helpers for peripherals that look like FIFO endpoints, plus PSC-specific convenience wrappers that map PSC numbers onto the right initiator and IPR values.

## Important APIs/data structures
- `struct bcom_gen_bd_rx_var` / `struct bcom_gen_bd_rx_inc`: receive-task SRAM overlays.
- `struct bcom_gen_bd_tx_var` / `struct bcom_gen_bd_tx_inc`: transmit-task SRAM overlays.
- `struct bcom_gen_bd_priv`: per-task private state containing FIFO address, initiator, IPR, and max receive size.
- `bcom_gen_bd_rx_init()`, `bcom_gen_bd_rx_reset()`, `bcom_gen_bd_rx_release()`: generic RX helper APIs.
- `bcom_gen_bd_tx_init()`, `bcom_gen_bd_tx_reset()`, `bcom_gen_bd_tx_release()`: generic TX helper APIs.
- `bcom_psc_params[]`: lookup table mapping PSC indices to BestComm initiator/IPR constants.
- `bcom_psc_gen_bd_rx_init()` / `bcom_psc_gen_bd_tx_init()`: PSC-specific wrappers.

## Control flow
- RX/TX init helpers allocate a generic BestComm task plus private storage, stash FIFO/initiator/IPR metadata, and immediately reset/configure the task.
- `bcom_gen_bd_rx_reset()` disables the task, loads `bcom_gen_bd_rx_task[]`, writes runtime SRAM variables for control register, FIFO, BD ring bounds, current BD, and max buffer size, sets increment values, clears BD memory and indices, configures RX pragma/autostart, writes the chosen initiator priority register, sets the task initiator in microcode, and clears the pending interrupt bit.
- `bcom_gen_bd_tx_reset()` follows the same pattern using `bcom_gen_bd_tx_task[]` and TX-specific increment settings.
- PSC wrapper functions validate the PSC number and then delegate to the generic init helpers using the corresponding entries in `bcom_psc_params[]`.

## Dependencies
- BestComm core APIs and private layout helpers.
- MPC52xx and PSC architecture headers for PSC count and register conventions.
- Linked microcode images `bcom_gen_bd_rx_task[]` and `bcom_gen_bd_tx_task[]`.

## Integration points
- Generic helpers are usable by any FIFO-like peripheral that can supply FIFO physical address, initiator ID, and IPR value.
- PSC wrappers specialize the generic helper for MPC52xx PSC serial ports.
- Uses `bcom_set_initiator()` in addition to programming the engine IPR register, which ties it to the generic BestComm core’s descriptor-rewrite workaround.

## Risks
- Caller-provided initiator/IPR values directly control engine routing; incorrect values will misroute DMA requests.
- PSC TX wrapper does not bounds-check `psc_num`, unlike the RX wrapper, so invalid PSC numbers can index `bcom_psc_params[]` out of bounds.
- Like other task helpers, correctness depends on the microcode image layout matching the helper-side var/inc overlays.

## Test/build signals
- Exported GPL symbols provide both generic and PSC-specific entry points.
- Reset paths clear BDs and interrupts explicitly, giving deterministic startup behavior for bring-up.
- Module metadata identifies this as the BestComm General Buffer Descriptor tasks driver.
