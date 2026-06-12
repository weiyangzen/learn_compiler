# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_io.c

## Purpose

`rtw_io.c` provides the common adapter-facing I/O abstraction for RTL8723BS core code. It hides the concrete host interface behind function pointers in `struct _io_ops`, offers register and port read/write wrappers, initializes the interface handle, and tracks repeated I/O failures.

## Important APIs and Data Structures

- `rtw_read8`, `rtw_read16`, and `rtw_read32` dispatch register reads through `adapter->iopriv.intf.io_ops`.
- `rtw_write8`, `rtw_write16`, and `rtw_write32` dispatch register writes and normalize transport return values with `RTW_STATUS_CODE`.
- `rtw_write_port` sends a memory buffer to a device port through `_write_port`.
- `rtw_init_io_priv` binds `struct io_priv` and `struct intf_hdl` to the adapter and device object, then lets the host-specific setup function populate `_io_ops`.
- `rtw_inc_and_chk_continual_io_error` and `rtw_reset_continual_io_error` manage `dvobj_priv::continual_io_error`.
- Core structures are `struct adapter`, `struct io_priv`, `struct intf_hdl`, `struct _io_ops`, and `struct dvobj_priv`.

## Control Flow

Each read/write wrapper looks up `adapter->iopriv`, then `pio_priv->intf`, copies the relevant function pointer from `pintfhdl->io_ops`, and invokes it with the interface handle and operation arguments. Write wrappers convert the raw interface status to the driver's status convention before returning.

`rtw_init_io_priv` is called during adapter setup. It rejects a missing `set_intf_ops` callback, stores the adapter pointer in both `io_priv` and `intf_hdl`, stores the interface device object from `adapter_to_dvobj`, and calls the host-interface callback to install the concrete operations.

The continual-I/O-error helper atomically increments a shared error counter and reports true once the count exceeds `MAX_CONTINUAL_IO_ERR`; the reset helper atomically clears the counter.

## Dependencies

- Includes `drv_types.h`.
- Requires host-specific code to supply `set_intf_ops` and fill `_read8`, `_read16`, `_read32`, `_write8`, `_write16`, `_write32`, and `_write_port`.
- Uses `adapter_to_dvobj`, `RTW_STATUS_CODE`, `MAX_CONTINUAL_IO_ERR`, and kernel atomics from driver/common headers.

## Integration Points

- EFUSE access in `rtw_efuse.c` uses these wrappers for hardware register operations.
- HAL, MLME-extension handlers, command handlers, power management, and transmit paths depend on these wrappers for indirect hardware access.
- SDIO-specific or other bus-specific interface code integrates by providing the `_io_ops` implementation at initialization.
- The continual error counter gives higher-level removal/reset paths a common signal for repeated bus failures.

## Risks

- The wrappers assume all relevant function pointers are initialized. Calling register I/O before `rtw_init_io_priv` or after teardown can dereference null or stale operations.
- Reads return raw values and have no explicit error channel, so transport failures may be encoded only by lower-level side effects or sentinel values.
- `rtw_write_port` returns the raw `_write_port` result rather than `RTW_STATUS_CODE`, unlike register writes; callers must know the convention.
- The continual error threshold is global per device object and must be reset on successful recovery paths to avoid false failure escalation.

## Test and Build Signals

- Compile coverage should verify `_io_ops` prototypes remain aligned with wrapper calls.
- Interface bring-up tests should confirm `rtw_init_io_priv` is called before EFUSE/HAL register access.
- Bus error tests should exercise continual error increment/reset behavior and confirm threshold handling.
- Runtime register smoke tests should read stable hardware IDs, write/read safe scratch registers when available, and validate port writes through transmit activity.
