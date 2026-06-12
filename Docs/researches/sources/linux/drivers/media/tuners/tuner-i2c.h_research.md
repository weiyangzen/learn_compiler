# Research: sources/linux/drivers/media/tuners/tuner-i2c.h

## Purpose
Provides shared I2C transfer helpers, logging macros, and hybrid tuner instance management macros for multiple tuner drivers.

## Important APIs/Data Structures
`struct tuner_i2c_props` stores I2C address, adapter, shared instance count, and device name. Helpers are `tuner_i2c_xfer_send()`, `tuner_i2c_xfer_recv()`, and `tuner_i2c_xfer_send_recv()`, each wrapping `i2c_transfer()` and returning byte counts on success. Macros include `tuner_warn/info/err/dbg` and `hybrid_tuner_request_state()`, `hybrid_tuner_release_state()`, and `hybrid_tuner_report_instance_count()`.

## Control Flow
Transfer helpers create one or two `struct i2c_msg` objects and translate successful message counts into requested byte lengths. Hybrid request scans a caller-owned global list for matching adapter ID and address; if found, it increments the count, otherwise it allocates state, initializes I2C props, links into the list, and returns count 1. Release decrements count, unlinks and frees on zero.

## Dependencies
Uses Linux I2C, slab allocation, list traversal supplied by included kernel headers, and a caller-visible `debug` variable for `tuner_dbg`.

## Integration Points
Used by TEA576x, tuner-simple, and Xceive drivers in this subset. The macros require the state type to contain `hybrid_tuner_instance_list` and `i2c_props` members and require callers to hold appropriate list mutexes.

## Risks
Macros hide allocation and `goto __fail` behavior, so misuse is hard to audit. Debug logging depends on a local `debug` symbol in the including C file. Adapter matching by numeric ID plus address assumes stable adapter identity.

## Test/Build Signals
Build failures expose missing required members or missing `debug` symbol. Runtime validation should check shared attach/release counts, I2C short transfer handling, and clean final free when the last frontend releases.
