# Research: sources/linux/drivers/scsi/elx/include/efc_common.h

## Purpose
Provides common libefc support shared across the ELX Fibre Channel sources: a DMA buffer descriptor and logging macros that route libefc messages through the PCI device associated with `struct efc`.

## Important APIs/Data Structures
- `struct efc_dma` wraps coherent DMA allocation state: virtual pointer, allocation pointer, physical DMA address, total size, used length, and owning `pci_dev`.
- `efc_log_crit`, `efc_log_err`, `efc_log_warn`, `efc_log_info`, and `efc_log_debug` map libefc logging calls to `dev_*(&efc->pci->dev, ...)`.

## Control Flow
There is no executable control flow. The struct is filled by allocation code such as node/domain/nport service-parameter DMA setup, and the macros are invoked across the state machines and mailbox callbacks.

## Dependencies
Includes `<linux/pci.h>` and assumes the passed `efc` object has a valid `pci` member. It is included by `efc.h` and `efclib.h`, making it foundational for every listed libefc source file.

## Integration Points
`struct efc_dma` is embedded in `struct efc_nport`, `struct efc_domain`, `struct efc_node`, `struct efc_hw_rq_buffer`, and discovery IO structures in `efclib.h`. The logging macros are used heavily in `efc_cmds.c`, `efc_domain.c`, `efc_node.c`, `efc_device.c`, `efc_els.c`, and `efc_fabric.c`.

## Risks
The logging macros dereference `efc->pci` unconditionally, so early initialization, teardown, or tests with mock `efc` objects must provide a valid PCI device. `struct efc_dma` stores both `virt` and `alloc`, but most listed code only uses `virt`, `phys`, `size`, and `len`; inconsistent ownership semantics could lead to incorrect free paths if new users rely on `alloc`.

## Test/Build Signals
Build coverage should confirm every inclusion site has `struct efc` visible with a `pci` member. Runtime validation should include DMA allocation/free paths and log emission during failure cases such as ELS IO allocation failure or mailbox command failure.
