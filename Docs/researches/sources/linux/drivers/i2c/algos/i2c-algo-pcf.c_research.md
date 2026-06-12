# Research: sources/linux/drivers/i2c/algos/i2c-algo-pcf.c

## Purpose
This file implements the generic algorithm for PCF8584-based I2C adapters. It provides initialization, address handling, byte send/read loops, arbitration-loss handling, and adapter registration.

## Important APIs/Data Structures
The main data structure is `struct i2c_algo_pcf_data`, delivered through `i2c_adapter.algo_data`. It supplies `setpcf`, `getpcf`, `getown`, `getclock`, `waitforpin`, optional transfer hooks, and arbitration-loss delay. The exported API is `i2c_pcf_add_bus()`.

## Control Flow
`pcf_init_8584()` performs the PCF8584 initialization and detection sequence by programming own address and clock registers, then idling the chip. `pcf_xfer()` optionally calls `xfer_begin`, waits for bus-not-busy, sends each address, emits START on the first message, waits for PIN, checks LRB for ACK, then calls `pcf_sendbytes()` or `pcf_readbytes()`. Intermediate messages use repeated START; final messages issue STOP.

## Dependencies
The file depends on the public PCF algorithm header and the local `i2c-algo-pcf.h` bit definitions. It uses core I2C adapter registration and kernel delay helpers.

## Integration Points
Adapter-specific drivers provide low-level PCF register access and invoke `i2c_pcf_add_bus()`. The algorithm advertises I2C, SMBus emulation, and protocol mangling support.

## Risks
Timeouts are short fixed loops around PIN and bus-busy waits, so slow hardware callbacks can fail. Arbitration loss resets and re-enables the chip, and callers are told not to do normal cleanup after LAB. Read handling performs a dummy read and depends on correct ACK/NACK sequencing.

## Test/Build Signals
`CONFIG_I2C_ALGOPCF` should build the object. Runtime signals include successful PCF8584 detection, adapter registration, correct NAK behavior through LRB, and explicit testing of arbitration loss, timeout, repeated-start, and final-stop paths.
