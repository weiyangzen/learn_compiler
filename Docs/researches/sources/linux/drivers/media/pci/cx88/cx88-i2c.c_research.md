# Research: sources/linux/drivers/media/pci/cx88/cx88-i2c.c

## Purpose
`cx88-i2c.c` implements the primary software bit-banged I2C adapter for Conexant cx2388x/cx88 boards. It exposes the chip's `MO_I2C` register as SCL/SDA lines, registers an `i2c_adapter` on the cx88 core, optionally scans the bus, and performs a small board-specific tuner initialization for selected Hauppauge hybrid boards.

## Important APIs/Data Structures
- `cx88_i2c_init(struct cx88_core *core, struct pci_dev *pci)` is the only exported entry point in this file.
- `struct i2c_algo_bit_data cx8800_i2c_algo_template` binds Linux bit-I2C callbacks to the cx88 register operations.
- `core->i2c_adap`, `core->i2c_algo`, `core->i2c_client`, `core->i2c_state`, and `core->i2c_rc` are initialized here and later used by tuner, IR, audio, and DVB helper code.
- Module parameters `i2c_debug`, `i2c_scan`, and `i2c_udelay` control debug output, probe-time bus scan, and bit-bang timing.

## Control Flow
Initialization clamps `i2c_udelay` to at least 5 usec, copies the bit-I2C template into `core->i2c_algo`, names and parents the adapter, sets adapter data to the V4L2 device, primes SCL/SDA high, and calls `i2c_bit_add_bus()`. On success, HVR1300/HVR3000/HVR4000 boards receive a four-byte I2C transfer to enable the analog demodulator, and `i2c_scan=1` triggers zero-length reads across the 7-bit address range. Failure is stored in `core->i2c_rc` and reported.

## Dependencies
This file depends on `cx88.h` for `struct cx88_core`, register access macros, board IDs, and `MO_I2C`; Linux I2C bit-algorithm APIs; PCI device parenting; and V4L2 common adapter data conventions.

## Integration Points
The adapter registered here is the root bus for board EEPROMs, tuners, WM8775, tvaudio helpers, I2C IR receivers, DVB frontends, and board-specific ancillary chips. `cx88.h` exposes `cx88_i2c_init()`, while `call_hw()`/`call_all()` in the shared header only call V4L2 subdevices if `core->i2c_rc` indicates a usable bus.

## Risks
The adapter directly manipulates cached `core->i2c_state`, so concurrent or unexpected register users could corrupt bus line state. Lowering delay is guarded but still user-tunable, and unstable timing can break marginal devices. `i2c_scan` uses probing reads that can have side effects on fragile I2C devices. The Hauppauge tuner write has no error check, so analog demod enable failures may surface later as tuner/audio faults.

## Test/Build Signals
Build coverage comes from `CONFIG_VIDEO_CX88` objects that include this file through the cx88 driver. Runtime signals are `i2c register ok`, `i2c register FAILED`, optional `i2c scan: found device` messages, and successful creation of downstream I2C subdevices. Hardware validation should include tuner control, EEPROM read, IR receiver discovery, and affected Hauppauge analog-demod operation.
