# Research: sources/linux/drivers/media/usb/dvb-usb-v2/mxl111sf-i2c.c

## Purpose
This file implements the MxL111SF I2C adapter, using software bit-bang I2C for V6 chips and hardware/USB-command I2C for newer revisions.

## Important APIs/Data Structures
The exported entry point is `mxl111sf_i2c_xfer()`. Software helpers include start/stop, ACK/NACK, byte send/receive, and `mxl111sf_i2c_sw_xfer_msg()`. Hardware helpers include `mxl111sf_i2c_send_data()`, `mxl111sf_i2c_get_data()`, status/fifo checks, `mxl111sf_i2c_readagain()`, and `mxl111sf_i2c_hw_xfer_msg()`. Protocol constants define USB I2C command bytes and internal I2C control/data/status registers.

## Control Flow
`mxl111sf_i2c_xfer()` locks `d->i2c_mutex`, chooses hardware I2C when `chip_rev > MXL111SF_V6`, processes each `i2c_msg`, and returns `num` or `-EREMOTEIO`. The software path toggles SCL/SDA through MXL registers. The hardware path builds 26-byte USB command buffers, initializes the I2C mux, writes slave address/control/data, handles reads in 8-byte blocks with fifo retry, issues NACK/STOP, and disables the mux.

## Dependencies
It depends on `mxl111sf-i2c.h`, `mxl111sf.h`, `mxl111sf_ctrl_msg()`, `mxl111sf_read_reg()`, `mxl111sf_write_reg()`, and Linux I2C adapter locking conventions.

## Integration Points
`mxl111sf.c` installs this as the DVB USB device I2C algorithm. Frontend, tuner, EEPROM, GPIO expander, and external demod/tuner client probes all route through this adapter.

## Risks
Hardware I2C has complex state cleanup and several status paths that log but continue. The software path notes a FIXME that stop is issued on every write transaction. Transfer-size assumptions are encoded in 26/24-byte buffers and 8-byte hardware blocks.

## Test/Build Signals
Build signals are successful linkage with MXL core USB control APIs. Runtime tests should cover V6 and V8 devices, simple writes, register write+read transactions, EEPROM reads, external frontend/tuner attach, and error behavior on NACK.
