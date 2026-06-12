# Research: sources/linux/drivers/media/pci/pt3/pt3.c

## Purpose
This is the PT3 board and DVB lifecycle implementation. It probes the PCIe card, registers the custom I2C adapter, allocates four DVB adapters/demuxes, attaches demod/tuner modules, runs hidden ROM frontend initialization sequences, starts/stops DMA-backed streaming threads, and implements suspend/resume.

## Important APIs/Data Structures
- `pt3_probe()` and `pt3_remove()` are PCI driver entry points.
- `adap_conf[]` describes four frontend chains: satellite/terrestrial demod addresses, tuner devices, configs, and initial frequencies.
- `pt3_fe_init()` performs board-wide demod/tuner initialization.
- `pt3_start_feed()` and `pt3_stop_feed()` manage demux users and streaming.
- `pt3_set_voltage()` and `pt3_set_lna()` manage shared LNB/LNA power with board-level counters.

## Control Flow
Probe validates PCI revision and FPGA interface version, maps register BARs, allocates an I2C command buffer, registers the I2C adapter, allocates adapters/DMA buffers, attaches frontends, and initializes all frontend hardware. First feed on an adapter starts a kthread and DMA; the thread initializes canaries, discards initial access units, repeatedly calls `pt3_proc_dma()`, and sleeps. Last feed stops DMA and the thread. Suspend stops active DMA, suspends frontends, frees DMA buffers, and disables power; resume reinitializes frontends, restores shared power, reallocates DMA buffers, and restarts active DMA.

## Dependencies
The file depends on PCI managed resources, DMA helpers from `pt3_dma.c`, I2C helpers from `pt3_i2c.c`, DVB demux/frontend APIs, and TC90522/QM1D1C0042/MXL301RF subdrivers.

## Integration Points
`pt3.h` supplies shared structures and prototypes. The local Makefile links this file with `pt3_i2c.o` and `pt3_dma.o`. Userspace sees one or four DVB adapters depending on the `one_adapter` module parameter.

## Risks
Shared LNA/LNB counters must stay balanced across frontend operations. The driver relies on hidden ROM I2C sequences for demod and tuner initialization, limiting debuggability. On resume, DMA buffer allocation failures are logged but the loop continues. Cleanup must account for `one_adapter` so shared adapters are unregistered once.

## Test/Build Signals
Runtime success logs "successfully init'ed PT..." with firmware and interface versions. Failure signals include unsupported interface warnings, failed FE creation, frontend init failure, DMA buffer allocation failures, and streaming stop warnings.
