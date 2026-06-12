# Research: sources/linux/drivers/infiniband/sw/rdmavt/Kconfig

## Purpose
This Kconfig file exposes the RDMA verbs transport library as a selectable tristate component. rdmavt is a common software verbs provider used by RDMA network drivers.

## Important APIs/Data Structures
The key symbol is `CONFIG_INFINIBAND_RDMAVT`. It depends on `INFINIBAND_VIRT_DMA`, `X86_64`, and `PCI`.

## Control Flow
There is no runtime flow. At configuration time the symbol controls whether the rdmavt library is omitted, built in, or built as a module.

## Dependencies
The dependencies match library assumptions around RDMA virtual DMA support, x86_64, and PCI-backed users. Downstream drivers that use rdmavt must select or depend on this symbol.

## Integration Points
The parent `sw/Makefile` and rdmavt `Makefile` use this symbol to build `rdmavt.o` and its component files.

## Risks
Too-narrow dependencies hide the library from valid platforms; too-broad dependencies can expose builds where required DMA or architecture support is absent.

## Test/Build Signals
Configuration tests should verify visibility only with dependencies met. Build tests should confirm `rdmavt.o` links when the symbol is enabled.
