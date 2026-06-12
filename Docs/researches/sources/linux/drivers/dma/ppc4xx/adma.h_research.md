# Research: sources/linux/drivers/dma/ppc4xx/adma.h

## Purpose
`adma.h` defines the PPC440SPe ADMA driver's internal software-facing types, conversion helpers, constants, and descriptor state bits. It is the central contract between `adma.c` and the low-level DMA/XOR descriptor headers.

## Important APIs and Data Structures
- `to_ppc440spe_adma_chan()`, `to_ppc440spe_adma_device()`, `tx_to_ppc440spe_adma_slot()`: container helpers used throughout the driver to move between dmaengine abstractions and driver-private structures.
- `struct ppc440spe_adma_device`: captures mapped register sets (`dma_regs`, `xor_regs`, `i2o_regs`), descriptor-pool addresses, IRQs, and the embedded dmaengine device.
- `struct ppc440spe_adma_chan`: tracks the software descriptor chain, free-slot pool, batching state, cleanup tasklet, and helper pages/DMA addresses used for P/Q validation flows.
- `struct ppc440spe_rxor`: per-descriptor cursor state used by DMA2/Biskup RXOR descriptor construction.
- `struct ppc440spe_adma_desc_slot`: the core software descriptor object, combining physical/virtual hardware descriptor references, transaction grouping metadata, source/destination counts, per-operation slot counts, async_tx state, flags, RXOR reverse-order tracking, and validation result storage.
- Descriptor flag definitions such as `PPC440SPE_DESC_INT`, `PPC440SPE_DESC_WXOR`, `PPC440SPE_DESC_RXOR*`, `PPC440SPE_DESC_PCHECK`, and `PPC440SPE_DESC_QCHECK` encode both execution mode and completion semantics.

## Control Flow
- This header does not execute logic directly, but it shapes control flow in `adma.c` by defining how descriptors are grouped and interpreted.
- `group_head`, `group_list`, `slot_cnt`, and `slots_per_op` enable multi-slot transactions to be submitted and cleaned up as one async_tx operation.
- `flags` and `reverse_flags` drive the major runtime branches in PQ/RXOR preparation and completion handling.
- `needs_unmap`, `xor_check_result`, and `crc32_result` determine whether cleanup performs DMA unmapping and whether validation operations feed back result bits.

## Dependencies
- Depends on Linux base types from `<linux/types.h>`.
- Includes local hardware-layout headers `dma.h` and `xor.h`, so the driver-private structures can point to `struct dma_regs`, `struct xor_regs`, `struct dma_cdb`, and `struct xor_cb`.
- Assumes dmaengine core types such as `struct dma_device`, `struct dma_chan`, and `struct dma_async_tx_descriptor` are visible to translation units that include it.

## Integration Points
- Serves as the internal API boundary used by `adma.c` to connect linux dmaengine callbacks with PPC440SPe-specific descriptors and register layouts.
- Encodes hardware engine IDs (`PPC440SPE_DMA0_ID`, `PPC440SPE_DMA1_ID`, `PPC440SPE_XOR_ID`) that map device-tree probes onto behavior branches.
- Defines queue sizing and watchdog constants that influence batching and cleanup cadence in the implementation file.

## Risks
- The descriptor structure is dense and overloaded: the same slot object represents memcpy, XOR, PQ, RXOR, validation, and interrupt-only operations. That makes flag misuse easy and debugging difficult.
- `reverse_flags[8]` hard-codes storage for RXOR operand-order metadata; future growth in supported operand grouping would require careful auditing.
- Macros and IDs are tightly coupled to `adma.c`; incompatible changes here would silently distort runtime behavior rather than fail at compile time.

## Test and Build Signals
- Build signal is indirect: successful compilation of `adma.c` depends on these type and flag definitions matching the implementation's expectations.
- `PPC440SPE_DEFAULT_POLY`, engine counts, max-byte constants, and RXOR masks feed probe/setup and sysfs-configurable RAID behavior, so they are effectively part of the driver's runtime contract.
- No direct tests live here; verification comes from the consumers in `adma.c`, especially probe-time initialization and RAID-6 self-test flows.
