# Research: sources/linux/drivers/pcmcia/ricoh.h

## Purpose
Defines Ricoh RF5C/RL5C CardBus and PCMCIA bridge registers plus Yenta override helpers for Ricoh-specific initialization, save/restore, CLKRUN handling, and zoom-video support.

## Important APIs/data structures
Register constants cover RF5C mode/power/chip ID fields and RL5C4xx PCI configuration registers. When included from Yenta (`__YENTA_H` visible), it defines private-slot accessors, `ricoh_zoom_video()`, `ricoh_set_zv()`, `ricoh_set_clkrun()`, `ricoh_save_state()`, `ricoh_restore_state()`, and `ricoh_override()`.

## Control flow
`ricoh_override()` programs 16-bit timing/control defaults, enables prefetch on newer devices, installs zoom-video support where applicable, and optionally disables CLKRUN through `ricoh_set_clkrun()`. Suspend/resume paths save and restore Ricoh config registers, then reapply CLKRUN policy.

## Dependencies
Depends on Yenta helper functions and fields: `config_read*()`, `config_write*()`, `struct yenta_socket`, PCI vendor/device IDs, and the global `disable_clkrun` module parameter from `yenta_socket.c`.

## Integration points
`yenta_socket.c` includes this file under `CONFIG_YENTA_RICOH` and binds its callbacks into the `cardbus_type` table for Ricoh PCI IDs.

## Risks
The header contains executable static functions that rely on Yenta include ordering and private storage indices. CLKRUN changes are device/revision limited; expanding support without datasheet confirmation can affect power/interrupt behavior.

## Test/build signals
Build is enabled by `CONFIG_YENTA_RICOH`. Runtime signals include Yenta probe selecting Ricoh type, optional CLKRUN log messages, preserved config after resume, and functioning zoom-video callback on RL5C478.
