# Research: sources/linux/drivers/ata/pata_parport/ktti.c
## Purpose
This file implements the KT Technology "PHd" parallel ATA protocol. It targets a very simple, apparently 4-bit-only portable-drive adapter.

## Important APIs/Data Structures
The backend is defined by `struct pi_protocol ktti` and the functions `ktti_write_regr()`, `ktti_read_regr()`, `ktti_read_block()`, `ktti_write_block()`, `ktti_connect()`, `ktti_disconnect()`, and `ktti_log_adapter()`. The `cont_map` table encodes how command and control registers are remapped by the hardware.

## Control Flow
Connection snapshots host port state and sends the adapter into its active data path. After that, every taskfile access and data transfer uses fixed handshake sequences with no alternate fast path, reflecting the device's single-mode design; disconnect restores the original parport register values.

## Dependencies
The code depends only on the shared `pata_parport` structures and raw I/O helper macros. Like several other small backends, it supplies no `test_port`, `probe_unit`, or `test_proto` callback, so the generic core probe logic is responsible for deciding whether the adapter is present.

## Integration Points
Registration is via `module_pata_parport_driver(ktti)`, and `max_mode = 1` tells the core there is only one usable transport style. Once attached, the backend feeds into the standard PIO-only libata bridge without any extra lifecycle hooks.

## Risks
The implementation offers no explicit reset or capability-detection logic beyond basic register access, which means failures will usually appear late as I/O errors. Its narrow, handshake-heavy single-mode design also makes it a poor candidate for any generic optimization that assumes byte or EPP transport support.

## Test/Build Signals
The adapter log prints only the port and delay, which matches the backend's minimal dynamic behavior. Build integration is trivial and mostly validated by whether the protocol becomes visible to the core when the symbol is enabled.
