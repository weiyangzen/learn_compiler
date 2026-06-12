# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_port.c

## Purpose
Implements the DPAA FMan port platform driver and the exported FMan port API used by MAC/Ethernet code to configure Rx and Tx ports, program BMI/QMI/HWP registers, manage queue IDs, external buffer pools, hashing handoff, timestamp/hash offsets, and runtime enable/disable.

## Important APIs/data structures
Key exported APIs are `fman_port_config()`, `fman_port_init()`, `fman_port_cfg_buf_prefix_content()`, `fman_port_enable()`, `fman_port_disable()`, `fman_port_bind()`, `fman_port_get_qman_channel_id()`, `fman_port_get_hash_result_offset()`, and `fman_port_get_tstamp()`. Internal structures model register blocks (`fman_port_rx_bmi_regs`, `fman_port_tx_bmi_regs`, `fman_port_qmi_regs`, `fman_port_hwp_regs`), runtime state (`struct fman_port`), and configuration (`struct fman_port_cfg`, `struct fman_port_bpools`, `struct fman_port_rsrc`).

## Control flow
Probe allocates `struct fman_port`, finds the parent FMan, reads `cell-index`, infers Rx/Tx and 1G/10G type from compatible strings and properties, maps registers, and stores driver data. Consumers call `fman_port_config()` to allocate defaults and bind register pointers, then optionally set buffer-prefix content, then call `fman_port_init()`. Init builds buffer offsets via `fman_sp_build_buffer_struct()`, programs Rx pools, sends resource parameters to FMan, initializes BMI/QMI/HWP, and enables keygen hashing when PCD queues are configured. Runtime enable/disable toggles QMI/BMI bits and polls busy status.

## Dependencies
Depends on FMan core helpers from `fman.h`, shared buffer-prefix helpers from `fman_sp.h`, keygen setup from `fman_keygen.h`, platform device and device tree APIs, big-endian MMIO accessors, and module/platform-driver infrastructure.

## Integration points
`mac.c` binds to ports through `fman_port_bind()` and passes port handles to DPAA Ethernet. The FMan core receives port resource sizing through `fman_set_port_params()`. Keygen integration uses `keygen_port_hashing_init()` and `fman_port_use_kg_hash()`. Timestamp/hash offsets are consumed by packet path code that reads data copied into FMan buffer prefixes.

## Risks
Initialization order is strict: many functions reject calls after `cfg` is freed, while enable/disable require init completion. Device tree mistakes in `cell-index`, compatible string, register range, or missing QMan channel make probe fail. Buffer pool ordering and size calculations can reject Rx setup. Busy polling in disable only logs forced-down state, so hardware may still be unhealthy.

## Test/build signals
Build coverage requires FMan port compatibles and `fman_port_driver` registration. Runtime signals include successful platform probe, `fman_port_config()`/`fman_port_init()` returning 0, absence of FIFO/buffer-margin errors, and stable enable/disable without BMI/QMI busy debug messages.
