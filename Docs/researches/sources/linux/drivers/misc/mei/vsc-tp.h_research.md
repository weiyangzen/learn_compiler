# Research: sources/linux/drivers/misc/mei/vsc-tp.h

## Purpose
`vsc-tp.h` declares the public interface between the VSC transport implementation, the VSC firmware loader, and the MEI VSC platform driver. It hides `struct vsc_tp` internals while exposing command IDs and transport operations.

## Important APIs/data structures
The header defines runtime command IDs `VSC_TP_CMD_WRITE` and `VSC_TP_CMD_READ`, plus response/control command IDs `VSC_TP_CMD_ACK`, `VSC_TP_CMD_NACK`, and `VSC_TP_CMD_BUSY`. It forward-declares `struct vsc_tp` and defines callback type `vsc_tp_event_cb_t`. Functions include ROM transfer, runtime transfer, event callback registration, interrupt control, reset, read-availability check, and firmware initialization.

## Control flow
There is no implementation flow in the header. Typical use is: `vsc-tp.c` probes and owns a `struct vsc_tp`; `platform-vsc.c` receives that pointer, registers an event callback, calls interrupt helpers and `vsc_tp_xfer()` for MEI messages; `vsc-fw-loader.c` calls `vsc_tp_init()` and `vsc_tp_rom_xfer()` during reset/start.

## Dependencies
Only `<linux/types.h>` is included directly. Function declarations reference `struct device`, relying on consumers to include appropriate Linux device headers before use where needed.

## Integration points
This is the shared ABI for the local VSC transport namespace. All implementation symbols are exported from `vsc-tp.c` or `vsc-fw-loader.c` under `VSC_TP`, and `platform-vsc.c` imports that namespace.

## Risks
The callback documentation claims interrupt-context invocation, but the transport implementation schedules work before invoking the callback. Consumers should avoid depending on stricter interrupt-context assumptions and should still keep callbacks nonblocking enough for workqueue use. The opaque transport type prevents direct misuse but means all lifecycle ordering must be enforced by the transport driver.

## Test/build signals
Build signal is successful compilation of both VSC transport and MEI VSC files against this header. Runtime signal is correct sequencing of reset, init, interrupt enablement, callback registration, and read/write transfer.
