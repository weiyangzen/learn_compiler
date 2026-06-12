# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_io.h

## Purpose
Defines the interface-agnostic I/O operation table and adapter I/O wrappers used to read/write device registers, memory, ports, interrupts, and SDIO/USB-like transport endpoints.

## Important APIs/Data Structures
`struct _io_ops` contains function pointers for 8/16/32-bit reads and writes, N-byte writes, async writes, memory read/write, interrupt read, port read/write, SCSI-like write, and port cancellation. `struct intf_hdl` binds an adapter, device object, and ops table. `struct io_priv` stores adapter and interface handle. APIs include continual I/O error accounting, `rtw_read8/16/32`, `rtw_write8/16/32`, `rtw_write_port`, and `rtw_init_io_priv`.

## Control Flow
Interface setup fills `_io_ops` through a bus-specific setter. Higher layers use `rtw_read*`/`rtw_write*` wrappers, which dispatch through the active interface operations and update error state when needed. TX uses `rtw_write_port` for bulk packet submission.

## Dependencies
Depends on `struct adapter`, `struct dvobj_priv`, and bus-specific implementations such as SDIO ops.

## Integration Points
Underpins HAL register access, SDIO operations, PHY/BB/RF register programming, interrupt reads, and TX/RX port I/O. `sdio_ops.h` supplies the SDIO implementation.

## Risks
Function pointer tables must be initialized before use. Continual I/O error thresholds can trigger device failure behavior. Async and cancel operations must match bus capabilities.

## Test/Build Signals
Runtime signals include successful register reads/writes during init, no continual I/O error escalation, and working write-port TX path.
