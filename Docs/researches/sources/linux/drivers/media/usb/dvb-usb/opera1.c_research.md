# Research: sources/linux/drivers/media/usb/dvb-usb/opera1.c

## Purpose
`opera1.c` implements the DVB USB driver for the Opera1 DVB-S USB2 device, including Cypress firmware, optional FPGA firmware loading, STV0299 demodulator setup, PLL tuner attach, PID filtering, remote control, and MAC reading.

## Important APIs/Data Structures
`struct opera1_state` stores the last remote key. Important routines include `opera1_xilinx_rw()`, `opera1_usb_i2c_msgxfer()`, `opera1_i2c_xfer()`, `opera1_set_voltage()`, `opera1_stv0299_set_symbol_rate()`, `opera1_frontend_attach()`, `opera1_streaming_ctrl()`, `opera1_pid_filter()`, `opera1_rc_query()`, and `opera1_xilinx_load_firmware()`.

## Control Flow
`opera1_probe()` loads FPGA firmware for warm Opera1 IDs when needed, then initializes the DVB USB device. The property table provides Cypress FX2 firmware, I2C algorithm, STV0299 frontend attachment, Opera1 PLL tuner attachment, power control, hardware PID filtering, legacy remote polling, and bulk TS endpoint `0x82`. I2C messages are translated into vendor requests based on encoded pseudo-addresses.

## Dependencies
It depends on `dvb-usb.h`, `stv0299.h`, `dvb_pll_attach()`, USB firmware support, rc key mappings, and two firmware files: `dvb-usb-opera-01.fw` and `dvb-usb-opera1-fpga-01.fw`.

## Integration Points
The driver integrates with the DVB USB generic framework, Linux I2C through `opera1_i2c_algo`, STV0299 frontend operations, DVB PLL tuner support, and legacy remote-control polling.

## Risks
The protocol has several board-specific pseudo-I2C addresses and magic values. PID filter control writes a large range of filter registers. FPGA loading checks a single test value before programming, so firmware state detection is hardware-specific.

## Test/Build Signals
Build requires STV0299 and PLL support. Runtime signals include FPGA firmware load success, STV0299 attach, PLL attach, voltage control, remote key decode, MAC read, PID filter programming, and bulk streaming.
