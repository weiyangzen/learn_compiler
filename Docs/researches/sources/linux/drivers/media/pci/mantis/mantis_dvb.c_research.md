# Research: sources/linux/drivers/media/pci/mantis/mantis_dvb.c

## Purpose
`mantis_dvb.c` integrates Mantis hardware with the Linux DVB core: adapter registration, demux setup, frontend attachment, DVB network support, and feed-driven DMA control.

## Important APIs/Data Structures
Exports include `mantis_dvb_init`, `mantis_dvb_exit`, `mantis_frontend_power`, and `mantis_frontend_soft_reset`. It configures `dvb_adapter`, `dvb_demux`, `dmxdev`, hardware/memory demux frontends, `dvb_net`, and `mantis->fe`. The `adapter_nr` module option is declared with `DVB_DEFINE_MOD_OPT_ADAPTER_NR`.

## Control Flow
Init registers the DVB adapter, initializes demux and dmxdev, adds hardware and memory frontends, connects the hardware frontend, initializes DVB net, sets up DMA work, calls the board `frontend_init`, and registers the frontend. Feed start increments `mantis->feeds` and starts DMA on the first feed; feed stop decrements and stops DMA when the count reaches zero. Exit powers down/resets the frontend, unregisters/detaches it, cancels work, and releases DVB objects.

## Dependencies
It depends on DVB core APIs, local DMA, CA, IOC, and board config callbacks.

## Integration Points
Board files provide `frontend_init`; `mantis_dma.c` moves TS data into the demux; `mantis_ioc.c` supplies GPIO power/reset control.

## Risks
Feed counting must remain balanced or DMA can stay running or stop too early. Frontend init failures require careful cleanup through several DVB layers.

## Test/Build Signals
Build validates DVB symbols. Runtime signals include adapter/frontend nodes appearing, successful channel scan/tuning, DMA only active while feeds exist, and clean unload.
