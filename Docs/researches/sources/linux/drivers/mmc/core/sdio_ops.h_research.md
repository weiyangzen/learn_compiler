# Research: sources/linux/drivers/mmc/core/sdio_ops.h

## Purpose
`sdio_ops.h` declares low-level SDIO command helpers and a small predicate used by the MMC core to identify SDIO I/O commands that may keep the card busy.

## Important APIs/data structures
Declarations include `mmc_send_io_op_cond()`, `mmc_io_rw_direct()`, `mmc_io_rw_extended()`, `sdio_reset()`, and `sdio_irq_work()`. The inline `sdio_is_io_busy()` inspects an opcode/argument pair to classify CMD52/CMD53 operations, excluding abort and suspend CCCR addresses from the busy set.

## Control flow
There is no external control flow beyond the inline predicate. The predicate extracts the SDIO address from `arg >> 9` and checks command opcode/address combinations.

## Dependencies
It includes `<linux/types.h>` and `<linux/mmc/sdio.h>`, and forward-declares `struct mmc_host`, `struct mmc_card`, and `struct work_struct`.

## Integration points
The declarations are used by SDIO attach, I/O, CIS, and IRQ code. `sdio_irq_work()` is referenced from host/core workqueue setup, while `sdio_is_io_busy()` can be used by request handling to avoid treating abort/suspend direct writes like ordinary busy I/O.

## Risks
The busy predicate is protocol-specific; adding new SDIO commands or changing abort/suspend handling requires updating it. The prototypes use raw buffers and sizes, so callers must ensure valid lifetimes and claimed-host context as required by higher layers.

## Test/build signals
Compile all SDIO core files against this header. Runtime coverage comes from CMD52/CMD53 traffic, reset/reinit, and SDIO IRQ scheduling.
