# Research: sources/linux/drivers/media/usb/ttusb-budget/dvb-ttusb-budget.c

## Purpose
USB DVB driver for Technotrend/Hauppauge Nova-USB budget adapters. It manages firmware boot, USB command/isochronous data transport, I2C frontend access, DVB adapter/demux/net registration, PID filters, DiSEqC/LNB control, and board-specific frontend attachment.

## Important APIs/Data Structures
- `struct ttusb` is the central state object: USB device/interface, DVB adapter/demux/dmxdev/net/frontend, I2C adapter, mutexes, URBs, channel/filter maps, firmware state, and frontend-specific fields.
- Command path helpers include `ttusb_cmd`, `ttusb_i2c_msg`, `master_xfer`, `ttusb_boot_dsp`, and `ttusb_init_controller`.
- Streaming/filter helpers include `ttusb_set_channel`, `ttusb_set_filter`, `ttusb_process_frame`, `ttusb_iso_irq`, `ttusb_start_feed`, and `ttusb_stop_feed`.
- Frontend integration includes multiple config structs and tuner callbacks, with `frontend_init` selecting attach paths.

## Control Flow
Probe allocates `struct ttusb`, sets up USB/interface state, boots controller firmware, registers I2C and DVB adapter components, initializes frontend hardware, allocates isochronous URBs, and stores interface data. DVB demux feed start calls create firmware channels/filters and starts isochronous transfer if needed. URB completions parse multiplexed frames into TS or section data and feed the DVB demux. Stop feed tears down filters/channels and stops transfers when no feeds remain. Disconnect unregisters DVB/I2C resources and frees URBs.

## Dependencies
Depends on Linux USB, firmware loading, mutex/wait primitives, I2C core, DVB frontend/demux/dmxdev/net APIs, and many DVB frontend drivers included via local headers.

## Integration Points
Registers `ttusb_driver` with the USB core, a DVB adapter with demux and network interfaces, an I2C adapter for tuner/demodulator control, and firmware file `ttusb-budget/dspbootcode.bin`. It exposes module parameter `debug` and frontend SEC callbacks for voltage, tone, and DiSEqC.

## Risks
The code combines firmware commands, USB isochronous completion, demux feed lifetime, and frontend I2C access; lock ordering and feed counts are critical. Frame parsing must distinguish TS, section, stuffing, and invalid packets. Firmware or frontend attach failure leaves many partially initialized resources to unwind correctly.

## Test/Build Signals
Build should produce `dvb-ttusb-budget.ko` and include `MODULE_FIRMWARE("ttusb-budget/dspbootcode.bin")`. Runtime signals include firmware boot success, DVB adapter/frontend registration, channel scan ability, TS/section demux delivery, DiSEqC/LNB commands for satellite variants, and clean disconnect while feeds are active.
