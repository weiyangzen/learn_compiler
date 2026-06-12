# Research: sources/linux/drivers/net/can/m_can/m_can.h

## Purpose
`m_can.h` is the shared contract between the Bosch M_CAN class driver and its bus-specific transports. It declares controller enums, Message RAM layout structures, transport callback operations, the class device state object, and exported class lifecycle/power APIs.

## Important APIs/data structures
Important enums are `m_can_lec_type` for last error code decoding and `m_can_mram_cfg` for Message RAM sections. `struct mram_cfg` stores offset/count pairs for each RAM section. `struct m_can_ops` abstracts register access, FIFO access, optional interrupt clearing, and optional transport init/deinit. `struct m_can_tx_op` supports queued peripheral TX work. `struct m_can_classdev` embeds SocketCAN state and all runtime fields needed by the common driver: netdevice, clocks, reset, NAPI/offload, hrtimer, interrupt coalescing values, TX FIFO indices, Message RAM config, and optional wake pinctrl state.

## Control flow
Transports allocate a `struct m_can_classdev` via `m_can_class_allocate_dev()`, fill fields such as `ops`, `net->irq`, `can.clock.freq`, `is_peripheral`, and power-management flags, then call `m_can_class_register()`. The common driver later calls transport callbacks whenever it needs register or Message RAM access. During removal, transports call `m_can_class_unregister()` and `m_can_class_free_dev()`. Suspend/resume wrappers delegate to `m_can_class_suspend()` and `m_can_class_resume()`.

## Dependencies
The header includes CAN core/dev/rx-offload, clock/reset/PHY/pinctrl/runtime-PM, hrtimer, interrupt, I/O, and netdevice kernel headers. That broad include set reflects the class object being shared directly with transports rather than hidden behind an opaque allocation.

## Integration points
The header is included by `m_can.c`, `m_can_pci.c`, `m_can_platform.c`, `tcan4x5x-core.c`, and indirectly by `tcan4x5x.h`. It is the main ABI inside this driver directory; changes to `struct m_can_classdev` or `struct m_can_ops` affect all transports.

## Risks
Because transports embed `struct m_can_classdev` as their first or contained member and recover private state with `container_of`, layout assumptions must remain synchronized. Callback semantics are not strongly typed for register offsets beyond `int`, so a transport can accidentally map M_CAN registers and Message RAM differently. Some cached fields, such as `active_interrupts` and `tx_fifo_putidx`, exist to avoid slow peripheral reads and must match hardware state.

## Test/build signals
Header changes should be validated by compiling all M_CAN transports. Behavioral signals include successful allocation/registration through every transport and no missing exported symbol users for the declared lifecycle and clock/MRAM helpers.
