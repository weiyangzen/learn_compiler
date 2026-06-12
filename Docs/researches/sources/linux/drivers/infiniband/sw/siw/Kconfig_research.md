# Research: sources/linux/drivers/infiniband/sw/siw/Kconfig

## Purpose
`siw/Kconfig` defines the build-time configuration option for the SIW software RDMA over TCP/IP iWARP driver. It documents the driver as a software iWARP implementation using the Linux TCP/IP stack and RDMA verbs APIs.

## Important APIs/Data Structures
- `config RDMA_SIW` is a tristate option named "Software RDMA over TCP/IP (iWARP) driver".
- Dependencies are `INET`, `INFINIBAND`, and `INFINIBAND_VIRT_DMA`.
- It selects `CRC32` and `NET_CRC32C`.

## Control Flow
There is no runtime control flow. Kconfig controls whether SIW is disabled, built in, or built as a module, and ensures required networking, RDMA, virtual DMA, and checksum support are present.

## Dependencies
The option depends on IP networking and RDMA core support. Selected CRC options support MPA/DDP/iWARP checksumming needed by SIW.

## Integration Points
The selected symbol drives `siw/Makefile`, which builds `siw.o` from SIW source files. The help text describes integration with kernel and user RDMA verbs and a userspace provider library.

## Risks
Incorrect dependencies could allow SIW to build without required networking or DMA abstractions. Missing CRC selections would cause link or runtime protocol failures. The help text references libsiw expectations, so packaging and userspace support matter outside the kernel build.

## Test/Build Signals
Build signals include `CONFIG_RDMA_SIW=n/m/y` matrix coverage and dependency resolution through Kconfig. Runtime validation requires loading the module and exercising iWARP RDMA over TCP/IP with a matching userspace provider.
