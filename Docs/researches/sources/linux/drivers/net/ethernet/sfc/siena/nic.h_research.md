# Research: sources/linux/drivers/net/ethernet/sfc/siena/nic.h

## Purpose
`nic.h` declares Falcon/Siena hardware-specific operations and Siena-private state. It is the main interface between common driver code and Falcon-architecture queue, event, interrupt, filter, reset, stats, and register-test implementations.

## Important APIs/Data Structures
- PHY type enum values identify legacy PHY models such as TXC43128, SFX7101, SFT9001A/B, and QT202x variants.
- Siena stat enum extends generic stat indices with detailed TX/RX MAC counters and `SIENA_STAT_COUNT`.
- `struct siena_nic_data` holds Siena-specific state: back pointer, WoL filter id, stats array, and optional SR-IOV/VFDI/local-address state.
- `siena_a0_nic_type` is the externally visible NIC type descriptor.
- Function prototypes cover Farch TX/RX/event queues, filters, interrupts, flush/reset support, stats start/stop, common init/resource sizing, RSS indirection, register tests, and event generation.

## Control Flow
This header has no executable flow. It defines the function surface that `struct efx_nic_type` instances and common code use to invoke Falcon/Siena implementations. Queue lifecycle follows probe, init, write/process, fini/remove patterns for TX, RX, and event queues.

## Dependencies
- Includes `nic_common.h` and `efx.h`, so it depends on the common NIC abstractions and broader driver APIs.
- Depends on local filter and self-test types through included headers and prototypes.
- Optional SR-IOV members are conditional on `CONFIG_SFC_SIENA_SRIOV`.

## Integration Points
- `mcdi_port.c`, `mcdi_port_common.c`, `rx_common.c`, `ptp.c`, and `nic.c` include this header for revision helpers, stat IDs, queue/filter operations, and shared prototypes.
- NIC type tables bind many declared functions into the driver vtable.
- Stats arrays in `struct siena_nic_data` align with the stat enum values defined here.

## Risks
- Stat enum ordering is an ABI-like dependency for stats descriptors and arrays; reordering would corrupt reported stats.
- Prototype changes ripple through hardware-specific implementations and NIC type initialization.
- Conditional SR-IOV fields must match code compiled under `CONFIG_SFC_SIENA_SRIOV`.

## Test/Build Signals
- Full driver build confirms declared functions match definitions.
- Ettool stats, queue bring-up, filter insertion/removal, interrupt handling, reset/flush, and register self-tests exercise the declared surface.
