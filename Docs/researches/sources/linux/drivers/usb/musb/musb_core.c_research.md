# Research: sources/linux/drivers/usb/musb/musb_core.c

## Purpose
This file is the generic Mentor Inventra MUSB HDRC core. It provides platform-independent controller initialization, register and FIFO access defaults, host/peripheral mode transitions, OTG state handling, global and endpoint interrupt dispatch, dynamic/static endpoint FIFO setup, DMA callback bridging, sysfs attributes, runtime/system PM context save/restore, and platform driver registration for `musb-hdrc`.

## Important APIs and Data Structures
Important exported APIs include `musb_get_mode()`, `musb_set_host()`, `musb_set_peripheral()`, `musb_start()`, `musb_stop()`, `musb_interrupt()`, `musb_dma_completion()`, `musb_mailbox()`, and `musb_queue_resume_work()`. Core state is held in `struct musb`, `struct musb_hw_ep`, and context structures declared in `musb_core.h`. The file also owns global register access function pointers, DMA controller function pointers, module parameters `fifo_mode` and `use_dma`, sysfs attributes `mode`, `vbus`, and `srp`, and predefined FIFO configuration tables.

## Control Flow
Probe maps the core resource and calls `musb_init_controller()`. Initialization allocates `struct musb`, installs default IO callbacks, calls platform `init`, replaces IO/DMA/FIFO/toggle callbacks from platform ops, enables runtime PM, initializes the USB PHY and optional DMA controller, disables interrupts, sets up delayed work, configures endpoints from dynamic FIFO tables or hardware, requests the IRQ, sets the initial OTG state, initializes host and/or gadget role support, sets the platform mode, and creates debugfs entries. Glue IRQ handlers pre-read platform interrupt registers into `musb->int_usb`, `int_tx`, and `int_rx`; `musb_interrupt()` then handles global USB events in documented order, dispatches endpoint 0, then TX and RX endpoint handlers. Remove and PM paths reverse setup and preserve/restore controller registers.

## Dependencies
The file depends on platform data from glue drivers, MUSB register definitions, host and gadget helper APIs, tracepoints, Linux USB/OTG/PHY frameworks, DMA mapping and optional DMA controller backends, runtime PM, workqueues, timers, sysfs, and debugfs through `musb_debug.h`.

## Integration Points
Platform glue files provide `struct musb_platform_ops`, resources, IRQs, and platform data by creating a `musb-hdrc` child. Host and gadget implementations plug into the endpoint dispatch calls. DMA backends call `musb_dma_completion()` to re-enter host/gadget endpoint handlers. Debugfs and sysfs expose operational state and test hooks. `musb_mailbox()` optionally receives PHY notifier status through a registered platform callback.

## Risks
The core relies on glue code to install a valid ISR and correct register-access semantics before touching hardware. DMA is mandatory unless `CONFIG_MUSB_PIO_ONLY` or a platform supplies `dma_init`/`dma_exit`, so mismatched configs fail probe. Endpoint FIFO sizing can overrun controller RAM if platform tables are wrong. OTG state handling has many hardware-specific quirks, delayed rechecks, and runtime PM interactions. Register context restore is broad and can conflict with platform wrappers if ordering is wrong.

## Test and Build Signals
Build signals include successful `musb-hdrc` compilation with selected host/gadget/debugfs/DMA objects and no missing platform ops for enabled DMA. Runtime signals include successful `musb_init_controller()`, endpoint configuration logs with a bulk endpoint, IRQ handling for connect/reset/suspend/resume and endpoint traffic, functioning `mode`, `vbus`, and `srp` sysfs attributes, debugfs creation, DMA completion callbacks advancing transfers, and suspend/resume preserving active sessions where required.
