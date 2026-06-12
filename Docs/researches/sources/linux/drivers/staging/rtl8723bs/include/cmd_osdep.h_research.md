# Research: sources/linux/drivers/staging/rtl8723bs/include/cmd_osdep.h

## Purpose
This header declares OS-dependent command and event queue lifecycle functions used by the Realtek command subsystem. It bridges generic driver command objects to the platform queue implementation.

## Important APIs and Data Structures
The declared APIs are `rtw_init_cmd_priv()`, `rtw_init_evt_priv()`, `_rtw_free_evt_priv()`, `_rtw_free_cmd_priv()`, `_rtw_enqueue_cmd()`, and `_rtw_dequeue_cmd()`. The prototypes reference `struct cmd_priv`, `struct evt_priv`, `struct __queue`, and `struct cmd_obj`, which are brought into scope through `drv_types.h` include ordering.

## Control Flow
There is no implementation in this header. The intended flow is command/event private initialization during adapter setup, enqueue of command objects onto an internal queue, dequeue by the command thread, and cleanup on teardown.

## Dependencies
The header depends on command/event structure definitions from the broader driver type stack. In the listed subset, `drv_types.h` includes this header after `rtw_cmd.h`, making the prototypes available to code that manipulates adapter command and event state.

## Integration Points
`struct adapter` in `drv_types.h` embeds `cmdpriv` and `evtpriv`, and RTL8723BS HAL code uses command/event mechanisms indirectly for H2C/C2H, power, and transmit coordination. `sdio_ops.c` pushes C2H work to event work items when firmware events arrive, relying on the command/event infrastructure declared around this header.

## Risks
Because this header only declares functions, signature drift between declarations and implementation will break build. Queue ownership and object lifetime are not visible here; callers must follow the command subsystem's allocation and locking contracts. The header has no include of its own dependencies, so it relies on being included after the relevant type declarations.

## Test and Build Signals
Build signals include successful compilation of `drv_types.h` and no incomplete-type errors at declaration sites. Runtime signals include command/event private initialization, C2H work enqueue/dequeue, and clean command/event teardown during adapter removal.
