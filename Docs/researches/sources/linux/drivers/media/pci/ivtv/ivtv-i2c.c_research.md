# Research: sources/linux/drivers/media/pci/ivtv/ivtv-i2c.c

## Purpose
`ivtv-i2c.c` provides the ivtv I2C adapter implementation and subdevice registration path. It supports both a custom polling-based CX23415/6 I2C master and the older `i2c-algo-bit` adapter, maps `IVTV_HW_*` hardware bits to I2C addresses and device names, instantiates tuners/audio/video/IR subdevices, provides legacy IR probing, finds registered V4L2 subdevices by group ID, and tears down the adapter on removal.

## Important APIs/Data Structures
- `hw_addrs[]` and `hw_devicenames[]` map `enum ivtv_hw_bits` indices to I2C addresses and client type names.
- `ivtv_i2c_register(struct ivtv *itv, unsigned idx)` creates a V4L2 I2C subdevice for one hardware bit.
- `ivtv_i2c_new_ir_legacy()` probes older Hauppauge IR receiver addresses after other devices are registered.
- `ivtv_find_hw(struct ivtv *itv, u32 hw)` returns the registered subdevice with a matching `grp_id`.
- `init_ivtv_i2c()` selects the custom or bit-bang algorithm, initializes adapter/client templates, sets SCL/SDA high, and registers the adapter.
- `exit_ivtv_i2c()` deletes the adapter.
- Custom I2C transfer helpers (`ivtv_start`, `ivtv_stop`, `ivtv_sendbyte`, `ivtv_readbyte`, `ivtv_write`, `ivtv_read`, `ivtv_xfer`) implement master transfers with retries and bus recovery.

## Control Flow
Probe initializes the adapter through `init_ivtv_i2c()`. Later `ivtv_load_and_init_modules()` iterates hardware bits from the selected card and calls `ivtv_i2c_register()`. Tuner registration probes radio, demod, and TV address lists from the card descriptor. IR registration builds `IR_i2c_init_data` and allows only one IR receiver. CX25840 gets platform data for PVR-150 workarounds; UPD chips are scanned at address lists; other chips are registered at fixed addresses. If no IR hardware was found, legacy probing may instantiate `ir_video`. Transfer requests from I2C clients go through `ivtv_xfer()`, which serializes on `i2c_bus_lock`, performs write/read sequences, and supports repeated-start write-then-read.

## Dependencies
The file depends on `ivtv-driver.h`, `ivtv-cards.h`, `ivtv-gpio.h`, `ivtv-i2c.h`, the cx25840 interface, Linux I2C adapter/client APIs, V4L2 I2C subdevice helpers, IR keyboard I2C data, and MMIO register macros. It depends on `enum ivtv_hw_bits` staying aligned with the address/name arrays.

## Integration Points
- `ivtv-driver.c` initializes/exits I2C, reopens I2C in certain EEPROM IR-blaster cases, registers card hardware, and finds `sd_video`, `sd_audio`, and `sd_muxer`.
- `ivtv-cards.c/h` provide `hw_all`, `card_i2c`, and hardware bit definitions.
- `ivtv-gpio.c` provides reset callbacks included in tuner setup paths.
- V4L2 subdevice calls throughout the driver rely on subdevices instantiated here and tagged with `grp_id`.
- Remote-control support integrates through `ir_video` and `ir_z8f0811_haup` clients.

## Risks
The hardware bit arrays must stay exactly aligned with `IVTV_HW_BIT_*`; misalignment registers wrong devices at wrong addresses. The custom I2C algorithm is timing-sensitive and uses MMIO polling rather than normal delays. Legacy IR probing can collide with other address allocations, which is why it runs after main devices. Adapter reinitialization for IR support must not leak or strand clients. Error handling returns `-1` in several registration paths rather than normalized errno values.

## Test/Build Signals
Build validates array sizes, adapter structures, and subdevice helper use. Runtime signals include successful I2C adapter registration, subdevice registration logs, correct tuner/audio/video chip discovery, IR receiver registration, no bus-stuck messages from custom transfers, successful EEPROM reads, and clean `i2c_del_adapter()` on removal. Hardware tests should compare old and new I2C modes via the `newi2c` module parameter.
