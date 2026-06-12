# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_io.h

## Purpose
Defines the CXD2880 register I/O abstraction used by the tuner-demod core independently of the underlying bus.

## Important APIs/Data Structures
`enum cxd2880_io_tgt` selects system or demod register targets. `struct cxd2880_reg_value` describes an address/value pair. `struct cxd2880_io` contains callback pointers for read, multi-write, and single-write operations plus bus-specific state such as `if_object`, I2C-style addresses, `slave_select`, and `user`.

## Control Flow
No executable flow is present. Bus adapters initialize the callback table, and core logic calls through it for all register access.

## Dependencies
Includes `cxd2880_common.h` for types and errno support in helper declarations.

## Integration Points
This abstraction links `cxd2880_devio_spi.c` to `cxd2880_tnrdmd.c`, DVB-T/T2 tuning, and monitor files. It also declares shared helpers implemented in `cxd2880_io.c`.

## Risks
Callback misuse is a central failure mode: missing `write_reg`, stale `if_object`, or wrong target mapping can break all hardware access. The abstraction does not enforce locking itself.

## Test/Build Signals
Compile all CXD2880 objects to verify callback and helper signatures. Runtime signs include correct bank select/read/write sequences over the configured bus.
