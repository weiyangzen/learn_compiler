# Research: sources/linux/include/soc/fsl/qe/qmc.h

## Purpose
Declares the QUICC Multichannel Controller (QMC) channel management API. It abstracts channel lookup, timeslot assignment, mode configuration, DMA-backed read/write submission, and start/stop/reset operations.

## Important APIs/Data Structures
APIs include phandle counting and lookup (`qmc_chan_count_phandles()`, indexed and managed get helpers, child-node get helpers, `qmc_chan_put()`), information queries (`qmc_chan_get_info()`, `qmc_chan_get_ts_info()`), timeslot and parameter setters, read/write submit functions with completion callbacks, and channel start/stop/reset. Data structures include opaque `qmc_chan`, `qmc_chan_info`, `qmc_chan_ts_info`, and `qmc_chan_param`. Enums and flags describe transparent vs HDLC mode, HDLC RX completion flags, and read/write direction masks.

## Control Flow
Client drivers acquire a QMC channel from device tree, query available and active timeslots, configure mode-specific parameters, submit DMA buffers for reads and writes, start selected directions, receive completion callbacks, then stop/reset and release the channel during teardown.

## Dependencies
Includes `<linux/bits.h>` and `<linux/types.h>`, and relies on device-tree nodes, devices, DMA addresses, and QMC provider implementation elsewhere.

## Integration Points
Used by drivers that layer protocols over QMC timeslots, especially HDLC or transparent channels on QE telecom hardware. Managed get helpers tie channel lifetime to device lifetime.

## Risks
Completion callbacks run asynchronously and must safely manage buffer lifetime. HDLC RX flags are meaningful only in HDLC mode; transparent mode ignores them. Timeslot masks must be constrained to the provider-reported available masks, and direction masks must match the operation being started/stopped/reset.

## Test/Build Signals
Build signals include QMC clients compiling. Runtime signals include phandle lookup success, correct channel info and timeslot masks, accepted parameter changes, DMA completions with expected lengths/flags, and clean start/stop/reset behavior.
