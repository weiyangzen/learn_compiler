# Research: sources/linux/drivers/fpga/altera-ps-spi.c

## Purpose
- Implements an FPGA manager for Altera passive-serial configuration over SPI.
- Supports Cyclone V, Stratix V-compatible timing, and Arria 10 timing variants using binary RBF firmware.

## Important APIs/Data Structures
- `struct altera_ps_data` captures per-family timing and device-type data.
- `struct altera_ps_conf` stores `nconfig`, `nstat`, optional `confd`, the SPI device, image flags, and manager name.
- `altera_ps_ops` provides FPGA manager state, write initialization, streaming write, and completion callbacks.
- `rev_buf()` bit-reverses data when the bitstream is not already LSB-first.

## Control Flow
- Probe allocates state, obtains timing data from OF/SPI match data, requests GPIOs, warns if `confd` is absent, builds a unique manager name, and registers the FPGA manager.
- Write initialization rejects partial reconfiguration, pulses `nconfig`, waits for `nstat` reset indication, releases reset, and polls until configuration status is ready.
- The write path sends firmware in 4 KiB chunks over SPI, bit-reversing each chunk unless `FPGA_MGR_BITSTREAM_LSB_FIRST` is set.
- Completion checks `nstat`, optionally validates `CONF_DONE`, and sends a dummy SPI byte to provide final DCLK edges into user mode.

## Dependencies
- Depends on SPI, GPIO descriptors, FPGA manager core, bit-reversal helpers, delay helpers, and OF/SPI device ID matching.
- Kconfig selects `BITREVERSE` and depends on `SPI`.

## Integration Points
- Exposes passive-serial FPGA configuration as a standard FPGA manager to firmware-loading clients and FPGA regions.
- Compatible strings include `altr,fpga-passive-serial` and `altr,fpga-arria10-passive-serial`.

## Risks
- The write path modifies the firmware buffer in place during bit reversal, so callers must tolerate buffer mutation.
- GPIO polarity names and raw `CONF_DONE` handling must match board wiring.
- Timing constants are family-specific; marginal boards can fail if delays are too short.

## Test/Build Signals
- Build requires `CONFIG_FPGA_MGR_ALTERA_PS_SPI`.
- Runtime signals include GPIO acquisition, manager registration, successful status/CONF_DONE transitions, and clean SPI writes across chunk boundaries.
