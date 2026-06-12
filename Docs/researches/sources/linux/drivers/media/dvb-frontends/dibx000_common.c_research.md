# Research: sources/linux/drivers/media/dvb-frontends/dibx000_common.c

## Purpose

`dibx000_common.c` implements shared I2C-master support for DiBcom demodulators. It creates software `i2c_adapter`s for tuner and GPIO-routed buses, serializes register access, handles gated transfers, selects hardware I2C interfaces, sets bus speed, resets the master gate, and tears adapters down.

## Important APIs/Data Structures

The implementation operates on `struct dibx000_i2c_master` from `dibx000_common.h`. That structure stores device revision, selected interface, four exposed adapters, host adapter/address, base register, transfer messages, small read/write buffers, and a mutex.

Exported APIs are `dibx000_i2c_set_speed()`, `dibx000_get_i2c_adapter()`, `dibx000_reset_i2c_master()`, `dibx000_init_i2c_master()`, and `dibx000_exit_i2c_master()`.

Internal helpers include register word read/write, chunked master I2C read/write through hardware FIFOs, interface selection, gate open/close command generation, and adapter initialization. Static `i2c_algorithm` instances back GPIO12, GPIO34, gated GPIO67, and gated tuner adapters.

## Control Flow

Initialization sets the mutex, stores host bus data, chooses base register `1024` for DiB7000P/DiB8000 and `768` otherwise, then registers four child `i2c_adapter`s with appropriate algorithms. It writes a gate-close command to leave the hardware master in a known state.

Master transfers select the requested hardware interface, split reads/writes into up to eight-byte chunks, program data/address registers, start transactions, wait for completion, and return either the number of I2C messages handled or failure. Gated transfers build a combined host transfer of gate-open message, caller messages, and gate-close message under the shared buffer lock.

Exit removes all child adapters. Reset closes the gate, forces the next interface selection by invalidating `selected_interface`, and selects the tuner interface.

## Dependencies

The file depends on Linux I2C, mutex, module, and string/memory helpers plus `dibx000_common.h`. It is used by DiBcom frontend implementations such as DiB9000 and is parameterized by device revision constants declared in the shared header.

## Integration Points

Frontend drivers embed `struct dibx000_i2c_master`, call `dibx000_init_i2c_master()` after identifying the chip, expose selected adapters through `dibx000_get_i2c_adapter()`, and call `dibx000_exit_i2c_master()` during frontend release. External tuner drivers can bind to the returned child adapters as normal Linux I2C buses.

## Risks

The transfer buffers are small by design: master FIFO chunks are eight bytes, and gated transfers reject more than 32 I2C messages. Several transfer paths return `0` on internal transfer failure, which is a short-transfer signal rather than a negative errno. Speed setting divides `60000 / speed`, so callers must avoid zero speed. Hardware base-register and gate-bit differences depend on accurate `device_rev`.

## Test/Build Signals

Build signals are exported symbols resolving for DiB frontend modules and child adapter algorithms compiling against the kernel I2C API. Runtime signals include successful registration of four child adapters, successful tuner/GPIO I2C transactions, correct gate close/open behavior observed by downstream devices, speed changes taking effect, and no adapter leaks after frontend release.
