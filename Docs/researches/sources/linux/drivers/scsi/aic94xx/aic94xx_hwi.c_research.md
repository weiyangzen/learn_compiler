# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_hwi.c

## Purpose
This file implements the hardware interface core for the AIC94xx driver. It initializes adapter windows, SAS addresses, PHYs, SCB/context memory, done lists, empty buffers, sequencers, interrupt handling, SCB allocation/posting, LED control, and PHY enablement.

## Important APIs/data structures
Public functions include `asd_init_hw()`, `asd_hw_isr()`, `asd_ascb_alloc_list()`, `asd_post_ascb_list()`, `asd_post_escb_list()`, `asd_chip_hardrst()`, `asd_turn_led()`, `asd_control_led()`, and `asd_enable_phys()`. It uses `struct asd_ha_struct`, `struct hw_profile`, `struct asd_seq_data`, `struct asd_ascb`, `struct asd_phy`, `struct asd_dma_tok`, done-list entries, empty SCBs, EDB arrays, and TC index bitmap/array state. Module parameters `max_devs` and `max_cmnds` extend device and command context capacity.

## Control flow
`asd_init_hw()` sets sliding windows, disables a PCI-X split completion timer, reads OCM/flash metadata, initializes context memory, obtains/propagates a SAS address, initializes PHYs/ports/SCBs/done-list/empty SCBs, hard-resets the chip, loads sequencer firmware through `asd_init_seqs()`, and starts sequencers. The ISR reads and acknowledges `CHIMINT`, schedules done-list processing on `DLAVAIL`, and dispatches communication, device-channel, EXSI, and host PCI-X error handlers that usually log and hard-reset the chip. The done-list tasklet consumes entries matching the current toggle, finds the matching aSCB by TC index, removes pending work, cancels timers, and invokes each aSCB completion callback. SCB posting swaps the head SCB into the sequencer-known DMA buffer, starts timers, splices the list into the pending queue, and advances `SCBPRO`.

## Dependencies
The file depends on PCI config access, DMA pools/coherent memory, timers, tasklets, spinlocks, libsas address/PHY types, firmware/sequencer helpers from `aic94xx_seq.h`, register access from `aic94xx_reg.h`, and debug dumps from `aic94xx_dump.h`. It also relies on structure layouts and constants from the local SAS and register-definition headers.

## Integration points
`aic94xx_init.c` calls `asd_init_hw()` during PCI probe, registers `asd_hw_isr()` as the IRQ handler, posts initial ESCBs, calls `asd_enable_phys()` during scan start, and uses LED/reset helpers during removal. Task and TMF modules allocate/post aSCBs through this file. Register accessors in `aic94xx_reg.c` provide all device reads/writes used here.

## Risks
Concurrency is central: pending queues, TC indexes, DDB bitmaps, done-list toggles, timers, tasklets, and IRQ handlers must be ordered correctly. Several error paths in `asd_init_hw()` return after partial allocation; removal/cache teardown must tolerate partially initialized state. `asd_chip_reset()` is marked unfinished and lets outstanding work time out. Context extension aligns host memory for hardware context bases; wrong sizing/alignment can corrupt command or device contexts. `asd_post_ascb_list()` assumes queue capacity is sufficient for the requested batch and returns `-SAS_QUEUE_FULL` otherwise.

## Test/build signals
Build signals include successful compilation with current timer/tasklet APIs and all register constants. Runtime validation should cover probe initialization, hard reset, sequencer start, IRQ acknowledgement, done-list completions, SCB timeout, queue-full handling, initial ESCB posting, max_devs/max_cmnds parameter bounds, PHY enable, LED toggling, and simulated COM/DEV/INIT/HOST error interrupts.
