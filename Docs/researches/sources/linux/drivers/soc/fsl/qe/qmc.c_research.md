# Research: sources/linux/drivers/soc/fsl/qe/qmc.c

## Purpose
This file implements the Freescale CPM1/QE QMC platform driver and its exported channel API. It programs SCC or UCC slow hardware into multichannel mode, binds it to a TSA serial, allocates DMA coherent buffer descriptor and interrupt tables, parses per-channel device tree children, and exposes channel handles to child drivers through phandles or child nodes.

## Important APIs and Data Structures
The exported API includes `qmc_chan_get_info`, `qmc_chan_get_ts_info`, `qmc_chan_set_ts_info`, `qmc_chan_set_param`, `qmc_chan_write_submit`, `qmc_chan_read_submit`, `qmc_chan_start`, `qmc_chan_stop`, `qmc_chan_reset`, `qmc_chan_count_phandles`, `qmc_chan_get_byphandles_index`, `qmc_chan_get_bychild`, `qmc_chan_put`, and devres-managed channel getters. `struct qmc` owns the device, version-specific data, TSA serial, SCC/UCC register windows, DPRAM, interrupt table, descriptor table, and channel lookup array. `struct qmc_chan` stores channel id, HDLC or transparent mode, TSA masks, per-direction locks, rings, callbacks, counters, and stopped/halted state. `struct qmc_data` provides CPM1 versus QE initial state constants.

## Control Flow
`qmc_probe` allocates the controller, gets the `fsl,tsa-serial` provider, maps CPM1 or QE resources, optionally loads Soft-QMC firmware, parses channel child nodes, allocates coherent BD and interrupt tables, initializes global QMC parameters, builds TSA tables, initializes every channel, initializes SCC/UCC hardware, requests the IRQ, unmasks interrupts, forces channels stopped, enables global TX/RX, then populates child devices. Channel start and stop operations update TSA entries and issue CPM/QE commands. Submit paths fill Rx or Tx BDs under spinlocks, set ownership bits after barriers, and call completion callbacks from interrupt completion walkers.

## Dependencies
The driver depends on Linux platform, OF, DMA mapping, firmware, interrupt, HDLC, and I/O helpers. It integrates with CPM and QE MURAM/command APIs, `ucc_slow_get_qe_cr_subblock`, TSA services from `tsa.h`, and Freescale SoC address helpers. Build-time compatibility is selected by `CONFIG_CPM1` and `CONFIG_QUICC_ENGINE` in the OF match table.

## Integration Points
Device tree supplies the QMC node resources, the TSA phandle, `fsl,soft-qmc` firmware name on QE, and channel children with `reg`, `fsl,tx-ts-mask`, `fsl,rx-ts-mask`, optional `fsl,operational-mode`, and `fsl,reverse-data`. Child drivers obtain channel handles through exported phandle or child APIs and drive DMA by calling the submit/start/stop/reset functions. The interrupt path feeds channel callbacks and error counters.

## Risks
Descriptor ownership relies on hardware bit semantics, memory barriers, and correct coherent allocation. TSA masks can only change while affected directions are stopped, and the 64-entry shared TSA mode requires identical RX/TX masks. Error paths around global enable/disable use register bit helpers, so wrong clear/set semantics would leave hardware active. Firmware loading accepts a filename from DT and requires a valid QE firmware header. Completion callbacks run after dropping the per-direction lock, so clients must handle reentrancy and lifetime correctly.

## Test and Build Signals
Useful build signals are successful compilation with CPM1 and QE configurations and exported symbol resolution for QMC client drivers. Runtime signals include probe logs, valid child device population, IRQ handling without invalid channel messages, successful channel phandle acquisition, and callback completion under Tx/Rx traffic. Negative tests should cover invalid channel ids, overlapping TSA entries, unsupported masks, missing resources, and unavailable Soft-QMC firmware.
