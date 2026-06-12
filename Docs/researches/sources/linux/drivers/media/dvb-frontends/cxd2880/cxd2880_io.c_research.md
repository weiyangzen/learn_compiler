# Research: sources/linux/drivers/media/dvb-frontends/cxd2880/cxd2880_io.c

## Purpose
Implements generic register I/O helpers on top of the callback-based `cxd2880_io` abstraction.

## Important APIs/Data Structures
`cxd2880_io_common_write_one_reg()` adapts single-register writes to the multi-byte `write_regs` callback. `cxd2880_io_set_reg_bits()` performs read-modify-write masked updates. `cxd2880_io_write_multi_regs()` applies arrays of `struct cxd2880_reg_value`.

## Control Flow
All helpers reject a `NULL` `io`. Masked writes return immediately for zero mask, skip the read when mask is `0xff`, otherwise read the current value, merge masked bits, and call `write_reg()`. Multi-register writes iterate in order and stop on first error.

## Dependencies
Depends on `cxd2880_io.h`, which supplies target enums, callback table, and register-value structs.

## Integration Points
Higher layers use these helpers for configuration persistence, banked register setup, GPIO/TS setup, and scripted hardware sequences.

## Risks
The callback table must be fully initialized; `cxd2880_io_set_reg_bits()` assumes `read_regs` and `write_reg` are valid. Multi-register writes are not transactional, so partial sequences can leave hardware in an intermediate state on error.

## Test/Build Signals
Build validates callback signatures. Tests should mock `cxd2880_io` callbacks for full-mask, partial-mask, zero-mask, and multi-register error propagation.
