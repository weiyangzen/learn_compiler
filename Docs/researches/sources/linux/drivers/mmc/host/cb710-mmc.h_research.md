# Research: sources/linux/drivers/mmc/host/cb710-mmc.h

## Purpose

`cb710-mmc.h` is the private header for the ENE CB710 MMC/SD function driver. It declares the per-reader private state, small conversion helpers between CB710 slots and MMC hosts, and the port/register/bit definitions used by `cb710-mmc.c`.

## Important APIs and Data Structures

- `struct cb710_mmc_reader` contains `finish_req_bh_work`, the active `mmc_request`, `irq_lock`, and `last_power_mode`.
- `cb710_slot_to_mmc()` returns the `mmc_host` stored as platform drvdata on the slot platform device.
- `cb710_mmc_to_slot()` walks from `mmc_host` device to platform device and then to `struct cb710_slot`.
- Register definitions include data, configuration, IRQ enable, status, command type, command argument, transfer size, and response ports.
- Bit definitions cover 4-bit bus enable, read PIO size, IRQ global/card insertion bits, status/error events, FIFO/busy/card-detect/write-protect bits, command/response type encoding, data direction, app command, and busy response.

## Control Flow

This header does not execute control flow directly. It enables the C file's flow by mapping all command, status, transfer, and response operations onto named CB710 ports. The inline helpers are used throughout request, IRQ, and probe/remove code to move between the CB710 parent slot abstraction and the MMC core host abstraction.

## Dependencies

- `linux/cb710.h` for `struct cb710_slot`, `cb710_pdev_to_slot()`, and related parent-core concepts.
- `linux/workqueue.h` for the bottom-half completion work in `struct cb710_mmc_reader`.
- The C implementation also depends on Linux MMC and platform-device helpers compatible with the inline conversion functions.

## Integration Points

- Included only by the CB710 MMC implementation in this work item.
- The register and bit names are the ABI between the CB710 MMC function driver and the CB710 slot port accessors.
- The conversion helpers assume platform drvdata is set to `struct mmc_host *` during probe.
- `CB710_MMC_IE_CISTATUS_MASK` combines card insertion status and global IRQ enable bits for card-change handling.

## Risks

- The source comment says the register list "might be all wrong", so definitions are based on empirical behavior rather than public hardware documentation.
- Incorrect bit masks can affect both polling and IRQ paths because status and IRQ registers are tightly coupled.
- The inline object-walking helpers rely on driver model layout; changes in parent slot device structure would break them.
- Command encoding masks in this header must stay synchronized with `cb710_encode_cmd_flags()` in the C file.

## Test and Build Signals

- Build validation comes from compiling `cb710-mmc.c` with this header and the CB710 core.
- Runtime failures in command type encoding, status acknowledgement, card detect, or write protect usually point back to these port constants.
- Tests should indirectly exercise every register group: config during power/bus setup, IRQ enable during card-change handling, status during waits/errors, command/argument during requests, transfer size during data setup, data port during PIO, and response ports during response decoding.
