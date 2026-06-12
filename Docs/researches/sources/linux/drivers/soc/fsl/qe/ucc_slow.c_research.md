# Research: sources/linux/drivers/soc/fsl/qe/ucc_slow.c

## Purpose
This file implements the UCC Slow helper layer for QUICC Engine serial-style clients. It allocates slow UCC parameter RAM and BD rings, programs GUMR and function-code registers, configures muxing and clocks, issues QE init/stop/restart commands, and exposes runtime enable/disable helpers.

## Important APIs and Data Structures
Exports include `ucc_slow_get_qe_cr_subblock`, `ucc_slow_graceful_stop_tx`, `ucc_slow_stop_tx`, `ucc_slow_restart_tx`, `ucc_slow_enable`, `ucc_slow_disable`, `ucc_slow_init`, and `ucc_slow_free`. The caller supplies `struct ucc_slow_info`; the allocated `struct ucc_slow_private` holds mapped registers, parameter RAM, BD rings, queue state, and runtime flags.

## Control Flow
`ucc_slow_init` validates configuration, allocates private state, maps registers, allocates UCC slow PRAM and assigns it to the UCC with `QE_ASSIGN_PAGE_TO_DEVICE`, sets UCC type to slow, writes MRBLR and BD base offsets, initializes TX/RX BD rings with wrap bits, assembles GUMR high and low values, programs function code bytes, configures mux grant/breakpoint/TSA and optional NMSI clocks, sets and clears interrupt registers, issues the selected QE init command, and returns the handle. Stop and restart wrappers issue QE commands against the slow subblock.

## Dependencies
The implementation depends on QE MURAM, QE command API, UCC common mux helpers, big-endian MMIO, and definitions from `ucc_slow.h`, `ucc.h`, and QE headers.

## Integration Points
Slow UCC protocol drivers use this file for UART-like and other lower-rate QE protocols. QMC uses `ucc_slow_get_qe_cr_subblock` when operating on QE UCC QMC hardware. The mux helpers connect the UCC either to TSA or to direct NMSI clocks.

## Risks
Partial initialization paths must free three possible MURAM allocations and an ioremap. RX buffer alignment depends on `rfw`; invalid combinations fail. If a caller requests neither TX nor RX initialization, the selected command path assumes at least one direction is true. Hardware command return values from `qe_issue_cmd` are not always checked.

## Test and Build Signals
Build tests should include slow UCC clients and symbol exports. Runtime checks should cover allocation failure unwinding, BD ring wrap setup, valid and invalid UCC ids, NMSI clock validation, and TX/RX command behavior.
