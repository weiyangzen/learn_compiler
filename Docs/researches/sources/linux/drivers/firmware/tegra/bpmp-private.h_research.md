# Research: sources/linux/drivers/firmware/tegra/bpmp-private.h

## Purpose
This private header defines the SoC transport operations used by the Tegra BPMP core driver and declares the concrete operation tables for supported Tegra transport variants.

## Important APIs and Data Structures
`struct tegra_bpmp_ops` is the central dispatch table. It includes lifecycle hooks (`init`, `deinit`, `resume`), channel readiness/acknowledgement hooks, request/response channel-free checks, post hooks, and a `ring_doorbell` callback. The header declares `tegra186_bpmp_ops` and `tegra210_bpmp_ops`.

## Control Flow
The BPMP core stores a pointer to one of these ops tables in the SoC descriptor selected by device-tree match data. Core transfer and MRQ handling functions call through the table rather than knowing whether the transport is IVC/mailbox based or Tegra210 arb-semaphore based.

## Dependencies
The header depends on `soc/tegra/bpmp.h` for `struct tegra_bpmp` and `struct tegra_bpmp_channel`. Its declarations are implemented by `bpmp-tegra186.c` and `bpmp-tegra210.c` and consumed by `bpmp.c`.

## Integration Points
This is the integration boundary between generic BPMP MRQ logic and SoC-specific channel signaling. Adding a new BPMP transport means providing a new `tegra_bpmp_ops` instance and wiring it into the match table/build rules.

## Risks
The ops contract assumes that readiness and post/ack operations manipulate the channel maps consistently with the core's locking and completion model. A transport implementation with different semantics can deadlock transfers or lose notifications if it violates these expectations.

## Test and Build Signals
Build signals are successful compilation of both SoC operation providers and the core. Runtime validation should exercise every callback through `tegra_bpmp_transfer()`, `tegra_bpmp_transfer_atomic()`, incoming MRQ handling, suspend/resume, and channel cleanup.
