# Research: sources/linux/drivers/media/common/b2c2/flexcop.c

## Purpose
This is the main common FlexCop module. It owns module parameters, core DVB adapter/demux/net setup, device reset, common allocation helpers, device initialization and teardown sequencing, and demux data injection helpers for bus-specific drivers.

## Important APIs/Data Structures
- `flexcop_device_initialize()` is the top-level common bring-up routine.
- `flexcop_device_exit()` tears down frontend, I2C, and DVB state.
- `flexcop_device_kmalloc()` and `flexcop_device_kfree()` allocate/free the common device plus bus-private storage.
- `flexcop_pass_dmx_data()` and `flexcop_pass_dmx_packets()` forward received TS data to the DVB demux.
- `flexcop_reset()` and `flexcop_reset_block_300()` program chip reset registers.
- Global `ibi_zero` provides a zeroed IBI value for register writes.

## Control Flow
Initialization zeroes `ibi_zero`, resets the chip, determines revision, initializes SRAM, resets hardware filters, disables SMC, registers DVB objects, initializes I2C, reads and applies the MAC address, attaches the frontend, and logs completion. Errors jump to `flexcop_device_exit()`. DVB setup registers an adapter, initializes `dvb_demux`, creates `dmxdev`, adds hardware and memory frontends, connects the hardware frontend, and starts DVB net. Feed callbacks call `flexcop_pid_feed_control()`.

## Dependencies
- Linux DVB core: `dvb_register_adapter`, `dvb_dmx_init`, `dvb_dmxdev_init`, `dvb_net_init`, and related release APIs.
- FlexCop helpers from hardware filter, I2C, SRAM, frontend, and misc files.
- Bus-specific `struct flexcop_device` methods: register access, MAC retrieval, stream control, owner, device pointer, and bus-private state.

## Integration Points
PCI and USB FlexCop drivers allocate a `struct flexcop_device`, fill bus-specific callbacks, call common initialization, pass incoming TS data through `flexcop_pass_dmx_*()`, and call common exit on removal.

## Risks
- Initialization ordering matters: I2C must precede EEPROM/MAC and frontend probing, while revision detection must precede SRAM setup.
- Reset writes affect all chip blocks and peripheral reset; board-specific quirks may be sensitive to timing.
- Error unwinding relies on `init_state` bits in the sub-exit routines.
- `DRIVER_AUTHOR` appears to have a missing closing angle bracket in the string, harmless but visible in module metadata.

## Test/Build Signals
- Build signal: exports must satisfy bus-specific FlexCop modules.
- Runtime signal: successful probe logs MAC address and "initialization ... complete".
- DVB signal: adapter, demux, dmxdev, frontend connection, and dvbnet registration must appear before userspace can tune or capture.
