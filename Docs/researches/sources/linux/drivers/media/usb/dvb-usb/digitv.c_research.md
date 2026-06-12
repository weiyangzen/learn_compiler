# Research: sources/linux/drivers/media/usb/dvb-usb/digitv.c

## Purpose
This file implements the dvb-usb driver for the Nebula Electronics uDigiTV DVB-T USB2.0 receiver. It defines the 7-byte control protocol wrapper, I2C adapter implementation, frontend/tuner attach paths for MT352 or NXT6000 designs, legacy remote key handling, USB IDs, and device properties.

## Important APIs/Data Structures
- `digitv_ctrl_msg` encodes all device control transactions using `struct digitv_state` send/receive buffers.
- `digitv_i2c_algo` maps I2C register reads/writes to `USB_READ_COFDM` and `USB_WRITE_COFDM`.
- `digitv_identify_state` treats devices with no manufacturer/product string indexes as cold.
- `digitv_frontend_attach` tries `mt352_attach` first, then `nxt6000_attach`, setting `st->is_nxt6000`.
- `digitv_tuner_attach` attaches `DVB_PLL_TDED4` and overrides tuner `set_params` for NXT6000.
- `rc_map_digitv_table` and `digitv_rc_query` implement legacy RC mapping.
- `digitv_properties` is the single property block used by `digitv_probe`.

## Control Flow
USB probe calls `dvb_usb_device_init`, which may download FX2 firmware `dvb-usb-digitv-02.fw`, initializes the I2C adapter, stream URBs, frontend, tuner, and legacy remote polling. If initialization succeeds and a warm `struct dvb_usb_device` is returned, probe writes the remote type and clears the remote buffer. I2C transfer requests are serialized by `d->i2c_mutex` and expressed as device control messages. Remote polling reads four key bytes, clears the remote state, and maps RC5 custom/data fields to keycodes.

## Dependencies
The file includes `digitv.h`, `mt352.h`, and `nxt6000.h`. It depends on dvb-usb generic bulk helpers, Cypress FX2 firmware loading, DVB PLL attach helpers, Linux I2C, Linux input key codes, and the common dvb-usb legacy remote framework.

## Integration Points
The common dvb-usb framework consumes `digitv_properties` for lifecycle, firmware, I2C, DVB adapter, stream, frontend, tuner, and remote setup. `digitv.h` defines the protocol command constants and private state buffers used here.

## Risks
The device protocol only supports up to four payload bytes per control message; larger I2C messages are unsupported. The I2C implementation warns but does not fully support more than two messages. Frontend selection depends on attach probing order and shared state. The NXT6000 tuner parameter path bypasses normal I2C and writes PLL data through a device-specific command. Remote handling assumes key bytes map to the RC table's RC5 fields.

## Test/Build Signals
Build should resolve MT352, NXT6000, and DVB PLL symbols. Runtime signals include firmware download, warm-state detection by descriptor indexes, I2C register access, successful MT352 or NXT6000 frontend attach, tuner parameter setting, bulk stream reception from endpoint `0x02`, and legacy remote events after probe's remote-type initialization.
