# Research: sources/linux/drivers/mmc/core/slot-gpio.h

## Purpose
`slot-gpio.h` is the small internal header for allocating MMC slot GPIO helper state.

## Important APIs/data structures
It forward-declares `struct mmc_host` and declares `mmc_gpio_alloc(struct mmc_host *host)`. The private `struct mmc_gpio` is intentionally hidden in `slot-gpio.c`.

## Control flow
The header has no implementation. It supports an initialization step where the MMC core or host setup path allocates slot GPIO bookkeeping before public GPIO helper calls store descriptors or IRQ state.

## Dependencies
There are no includes beyond the guard. The implementation depends on GPIO, IRQ, and MMC host APIs.

## Integration points
`slot-gpio.c` includes this header. Host setup code can use the allocation function before requesting card-detect/read-only GPIOs through the public `<linux/mmc/slot-gpio.h>` API.

## Risks
Callers that use GPIO helper APIs without successful `mmc_gpio_alloc()` may encounter missing `host->slot.handler_priv` state. Keeping only allocation in this private header preserves encapsulation of the helper context.

## Test/build signals
Compile `slot-gpio.c` and any host/core file that calls `mmc_gpio_alloc()`. Runtime checks should verify that request/get helpers work only after allocation.
