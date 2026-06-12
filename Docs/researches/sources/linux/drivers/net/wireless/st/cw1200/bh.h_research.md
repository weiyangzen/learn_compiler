# Research: sources/linux/drivers/net/wireless/st/cw1200/bh.h

## Purpose
This header declares the CW1200 bottom-half interface used by core probe, bus IRQ handlers, WSM/TX code, and power management.

## Important APIs/data structures
The API surface includes `cw1200_register_bh`, `cw1200_unregister_bh`, `cw1200_irq_handler`, `cw1200_bh_wakeup`, `cw1200_bh_suspend`, `cw1200_bh_resume`, `cw1200_enable_powersave`, and `wsm_release_tx_buffer`. It forward-declares `struct cw1200_common`.

## Control flow
The header itself has no executable flow, but it defines ownership boundaries. Register/unregister manage the service workqueue. IRQ and wakeup mark RX/TX work for the loop. Suspend/resume synchronize PM state with the loop. `cw1200_enable_powersave` is documented as callable only from the BH thread.

## Dependencies
Consumers must include a complete `struct cw1200_common` definition before dereferencing state. The implementation depends on `bh.c`, `hwio.c`, WSM routines, and the bus layer.

## Integration points
`cw1200_sdio.c` and `cw1200_spi.c` call `cw1200_irq_handler` from transport IRQ context. `main.c` calls register/unregister. `pm.c` uses suspend/resume. WSM/TX confirmation flow uses `wsm_release_tx_buffer`.

## Risks
The comment on `cw1200_enable_powersave` is important: calling it outside the BH context could race sleep state changes. `__cw1200_irq_enable` is declared in `hwbus.h`, not here, so IRQ-level callers must include both headers as needed.

## Test/build signals
Compilation should confirm all prototypes match implementations. Runtime validation comes from successful probe, interrupt delivery, TX wakeups, and PM suspend/resume without dangling workqueue access.
