# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-core.c

## Purpose
`ddbridge-core.c` is the central Digital Devices DDBridge runtime. It owns module parameters, DMA buffer allocation, transport stream input/output start and stop, DVB adapter and demux registration, frontend attachment, port probing, sysfs character-device support, IRQ dispatch helpers, flash reads, and board initialization. `ddbridge-main.c` handles the PCI shell, then calls into this file to make the card usable.

## Important APIs/Data Structures
The file operates on `struct ddb`, `struct ddb_link`, `struct ddb_port`, `struct ddb_input`, `struct ddb_output`, `struct ddb_dma`, and `struct ddb_dvb` from `ddbridge.h`. Exported entry points include `ddb_irq_set`, `ddb_buffers_alloc`, `ddb_buffers_free`, `ddb_ports_init`, `ddb_ports_attach`, `ddb_ports_detach`, `ddb_ports_release`, `ddb_device_create`, `ddb_device_destroy`, `ddb_init`, `ddb_unmap`, `ddb_init_ddbridge`, `ddb_exit_ddbridge`, and `ddbridge_flashread`. It also defines DVB feed callbacks, file operations for CI transport stream devices, sysfs attributes, and IRQ handlers used by the PCI layer.

## Control Flow
Initialization clamps DMA parameters in `ddb_init_ddbridge`, registers the `ddbridge` class and workqueue, then `ddb_init` performs board reset/temp monitor setup, I2C initialization, port probing, DMA allocation, DVB/CI/frontend attachment, sysfs device creation, and optional fan GPIO enablement. Port probing detects tuner or CI modules through I2C signatures and board type, then `dvb_input_attach` selects the correct demod/tuner attach path. Runtime feed start increments DVB users and starts chained DMA; feed stop stops DMA after the last user. IRQ handlers acknowledge hardware status, schedule input/output work, and the work functions either pass TS packets to DVB demux or maintain redirected input/output DMA chains.

## Dependencies
This file depends on Linux PCI, DMA, workqueue, I2C, sysfs device, and DVB core APIs. It calls helper modules from the same driver (`ddbridge-i2c`, `ddbridge-ci`, `ddbridge-max`, `ddbridge-io`) and many frontend/tuner drivers such as `drxk`, `stv0367`, `cxd2841er`, `stv090x`, `stv0910`, `stv6110x`, `stv6111`, `tda18212`, `tda18271c2dd`, `lnbh24`, `lnbh25`, `cxd2099`, and the dummy frontend.

## Integration Points
`ddbridge-main.c` calls `ddb_init`, `ddb_irq_handler*`, cleanup functions, and module init/exit helpers. `ddbridge-i2c.c` registers I2C adapters consumed by port probing and frontend attachment. `ddbridge-max.c` and `ddbridge-mci.c` attach MAX/MCI frontends. The DVB subsystem consumes registered adapters, demuxes, net devices, frontends, and CI devices. Userspace sees `/dev/ddbridge/cardN`, DVB devices, and sysfs attributes for ports, IRQ counters, fan, temp, LED, serial number, redirect, gap, hardware IDs, and frontend mode.

## Risks
The file has broad hardware-specific control flow with many staged cleanup paths; failures in mid-attach can leak or double-release if attached-stage values drift. DMA redirect state is shared across ports and protected by a global mutex, so incorrect busy checks can corrupt buffer ownership. `alt_dma` paths require explicit sync and are easy to break. Port probing depends on I2C side effects and board quirks. Several sysfs parsers use small fixed name-index assumptions. `ddb_open` uses `iminor` into a fixed global array and only supports one userspace opener.

## Test/Build Signals
Build coverage requires the media PCI ddbridge configuration and the selected frontend modules. Useful runtime signals are kernel logs for detected board, `HW`/`REGMAP`, port names, adapter registration failures, I2C probe failures, and `fail1`/`fail2`/`fail3` cleanup labels. Functional validation needs DVB frontend registration, TS feed start/stop, CI read/write or redirect paths, IRQ counters increasing, DMA buffers allocated, and sysfs attributes reading sane values.
