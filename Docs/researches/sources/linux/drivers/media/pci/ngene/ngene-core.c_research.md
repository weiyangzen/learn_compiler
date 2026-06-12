# Research: sources/linux/drivers/media/pci/ngene/ngene-core.c

## Purpose
This is the nGene bridge core. It manages PCI device setup, firmware loading, shared memory command exchange, interrupt handling, DMA ring buffer allocation, stream control, channel registration, CI attachment, shutdown workaround, and removal.

## Important APIs/Data Structures
- `ngene_probe()`, `ngene_remove()`, and `ngene_shutdown()` are called by the PCI driver in `ngene-cards.c`.
- `ngene_command()` serializes firmware commands through `cmd_mutex` and `ngene_command_mutex()`.
- `set_transfer()` starts or stops stream capture/output for a channel.
- `struct SRingBufferDescriptor` and `struct SBufferHeader` rings describe DMA buffers shared with firmware.
- `irq_handler()` handles command completion, events, and per-channel filled-buffer notifications.

## Control Flow
Probe enables PCI, allocates the `struct ngene`, maps buffers/MMIO, starts the device, attaches optional CXD2099 CI, configures firmware buffers, and initializes channels. `ngene_start()` requests IRQs, initializes locks/wait queues, loads firmware through `ngene_command_load_firmware()`, optionally switches to MSI, and registers I2C adapters. Interrupts either complete firmware commands, queue UART/event work, or mark stream buffers in service and queue demux work. Stream start builds a `CMD_CONTROL` command with mode-specific buffer descriptors and setup bytes, clears buffers, and transitions channel state.

## Dependencies
The file depends on PCI, DMA coherent allocation, firmware loading, workqueues, DVB core/demux/adapter APIs, I2C adapter setup from `ngene-i2c.c`, card profiles from `ngene-cards.c`, and DVB data helpers from `ngene-dvb.c`.

## Integration Points
`ngene-cards.c` supplies `dev->card_info` and registers the PCI driver. `ngene-i2c.c` implements adapters initialized here. `ngene-dvb.c` supplies TS exchange callbacks and demux initialization helpers. CI support uses `ngene_port_has_cxd2099()` and `ngene_dvbdev_ci`.

## Risks
Firmware command timeouts dump state and return `-1`; callers often map that to generic I/O failure. Buffer allocation has many partial allocation paths, so cleanup ordering is critical. The IRQ handler returns `IRQ_HANDLED` unconditionally at the end, even when local `rc` was not used, which may hide spurious IRQ accounting. Channel error handling can release resources after partially completed frontend registration.

## Test/Build Signals
Runtime success includes firmware load messages for `ngene_15.fw` through `ngene_18.fw`, device version logs, I2C adapter registration, and channel/frontend registration. Build requires firmware command structures from `ngene.h` and the four-object module linkage in the Makefile.
