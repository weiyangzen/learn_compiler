# Research: sources/linux/drivers/tty/serial/sh-sci-common.h

## Purpose

`sh-sci-common.h` is the shared interface for Renesas/SuperH SCI-family serial drivers. It defines the common port model, register-map descriptors, clock identifiers, interrupt indices, callbacks, OF binding data, and exported helper prototypes used by `sh-sci.c` and related RSCI support. The header is not an implementation file; its role is to keep SCI, SCIF, HSCIF, and RSCI variants on one common serial-core contract.

## Important APIs/Data Structures

- `enum SCI_PORT_TYPE` defines private RSCI port IDs that are marked with bit 7 so they can map to `PORT_GENERIC` externally while preserving internal type detail.
- `enum SCI_CLKS` enumerates functional, external, baud-rate-generator, and divided clock inputs. `SCI_NUM_CLKS` sizes clock arrays in `struct sci_port`.
- IRQ indices such as `SCIx_ERI_IRQ`, `SCIx_RXI_IRQ`, `SCIx_TXI_IRQ`, `SCIx_BRI_IRQ`, `SCIx_DRI_IRQ`, and `SCIx_TEI_IRQ` define the layout of `sci_port.irqs`; `SCIx_MUX_IRQ` is the special muxed interrupt handler slot.
- `SCI_SR()` and `SCI_SR_RANGE()` encode supported sampling rates as a bitmask.
- `struct plat_sci_reg` describes a register by offset and access width.
- `struct sci_common_regs`, `struct sci_port_params_bits`, and `struct sci_port_params` describe per-IP register layouts, shared status/control registers, FIFO size, overrun handling, sampling-rate capabilities, error masks, and status-clear semantics.
- `struct sci_port_ops` is the hardware-operation vtable for register access, status clearing, TX/RX, polling, FIFO trigger control, shutdown, console save/restore, and suspend-state sizing.
- `struct sci_of_data` bundles OF-compatible match data: params, `uart_ops`, SCI ops, register type, and port type.
- `struct sci_port` wraps `struct uart_port` and adds platform config, clocks, IRQ names, DMA channels/state, reset control, GPIO modem control, FIFO timeout tuning, HSCIF timeout bits, and state flags such as `has_rtscts`, `autorts`, and `tx_occurred`.

## Control Flow

The header has no executable control flow beyond the `to_sci_port()` container macro and `min_sr()`/`max_sr()` helpers. Runtime flow is defined by users of the interface: a concrete driver fills `sci_port.params`, `sci_port.ops`, `sci_port.port.ops`, clock arrays, IRQ arrays, and platform configuration; serial-core callbacks then call the exported helpers declared here.

## Dependencies

The header directly includes `linux/serial_core.h` for `struct uart_port`, `struct uart_ops`, and serial-core constants. It references, through structure fields, Linux clock, DMA engine, reset, workqueue, hrtimer, timer, scatterlist, GPIO modem-control, and platform-data concepts that must be visible to the C files including it.

## Integration Points

The exported helper prototypes are `sci_release_port()`, `sci_request_port()`, `sci_config_port()`, `sci_verify_port()`, `sci_pm()`, `sci_port_disable()`, `sci_port_enable()`, `sci_startup()`, `sci_shutdown()`, and `sci_scbrr_calc()`. With `CONFIG_SERIAL_SH_SCI_EARLYCON`, it also declares `scix_early_console_setup()`. These form the boundary between shared SCI implementation and variant-specific setup code. The namespace used by implementations is `SH_SCI` for exported symbols.

## Risks

The header centralizes array sizes and enum ordering, so changes to `SCI_NUM_CLKS`, `SCIx_NR_IRQS`, or `SCI_NR_REGS` must remain synchronized with all array initializers and loops in users. `struct sci_port` contains conditional DMA members under `CONFIG_SERIAL_SH_SCI_DMA`, so code that accesses DMA state must stay inside matching preprocessor guards. Private RSCI type IDs intentionally do not equal public serial-core port IDs; code must use the right mapping when exposing `uart_port.type`. Register descriptors include width and offset but no runtime validation beyond users' accessors, so a wrong `sci_port_params` entry can become an invalid hardware access.

## Test/Build Signals

This header is validated by compiling users such as `sh-sci.c` with combinations of `CONFIG_SERIAL_SH_SCI`, `CONFIG_SERIAL_SH_SCI_DMA`, `CONFIG_SERIAL_SH_SCI_EARLYCON`, `CONFIG_SERIAL_RSCI`, and console/poll options. Useful build signals are absence of structure-size or missing-member failures under both DMA and non-DMA builds, successful namespace exports for shared helpers, and OF early-console builds finding `scix_early_console_setup()`.
