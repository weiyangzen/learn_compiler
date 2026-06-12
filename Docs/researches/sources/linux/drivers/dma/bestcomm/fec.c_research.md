# Research: sources/linux/drivers/dma/bestcomm/fec.c

## Purpose
This file provides BestComm task setup helpers for Freescale Ethernet Controller receive and transmit DMA. It layers FEC-specific FIFO, buffer descriptor, and initiator configuration on top of the generic BestComm core.

## Important APIs/data structures
- `struct bcom_fec_rx_var` / `struct bcom_fec_rx_inc`: overlays for receive-task SRAM variables and increments.
- `struct bcom_fec_tx_var` / `struct bcom_fec_tx_inc`: transmit-task overlays.
- `struct bcom_fec_priv`: per-task private data storing FIFO address and RX max buffer size.
- `bcom_fec_rx_init()`, `bcom_fec_rx_reset()`, `bcom_fec_rx_release()`: receive task lifecycle.
- `bcom_fec_tx_init()`, `bcom_fec_tx_reset()`, `bcom_fec_tx_release()`: transmit task lifecycle.
- `self_modified_drd()`: helper that walks loaded transmit microcode to find a descriptor address the microcode self-modifies.

## Control flow
- `bcom_fec_rx_init()` allocates a BestComm task with FEC BD size and private storage, fills `bcom_fec_priv`, and immediately resets/configures the task.
- `bcom_fec_rx_reset()` disables the task, resolves var/inc areas, loads `bcom_fec_rx_task[]`, fills enable/FIFO/BD/buffer-size variables, programs official increment values, clears BD memory and indices, sets task pragma/autostart, programs the FEC RX initiator priority register, and clears the task interrupt pending bit.
- `bcom_fec_tx_init()` similarly allocates a task, but sets `BCOM_FLAGS_ENABLE_TASK` before resetting the TX image.
- `bcom_fec_tx_reset()` loads `bcom_fec_tx_task[]`, computes the physical address of the self-modified DRD by scanning the loaded descriptor block, writes FIFO and BD state, sets increment values, resets BDs and indices, configures task pragma/autostart, sets FEC TX initiator priority, and clears the pending interrupt bit.
- Release helpers just delegate to `bcom_task_free()`.

## Dependencies
- Generic BestComm public/private APIs and register helpers.
- Linked FEC task images `bcom_fec_rx_task[]` and `bcom_fec_tx_task[]`.
- MPC52xx SDMA register layout for task control register offsets and initiator priority registers.

## Integration points
- Exported GPL symbols are intended for FEC/Ethernet drivers that need ready-made BestComm task instances.
- Uses the shared global engine state `bcom_eng`.
- Couples TX setup to the exact descriptor layout of `bcom_fec_tx_task[]` via `self_modified_drd()`.

## Risks
- `self_modified_drd()` is explicitly described as an ugly hack; it depends on the third DRD from the end of the microcode remaining the desired patch point.
- The code assumes the “official” increment values override any image defaults safely.
- Incorrect FIFO physical address or max buffer size from callers would directly misconfigure the task image.
- Shared engine resources and global initiator registers mean concurrent task families must coexist correctly.

## Test/build signals
- Each init path immediately resets and validates image loading, so failure to load microcode is surfaced early.
- Module metadata identifies the file as the BestComm FEC tasks driver.
- Separate exported RX/TX init/reset/release symbols provide clear integration seams for client drivers.
