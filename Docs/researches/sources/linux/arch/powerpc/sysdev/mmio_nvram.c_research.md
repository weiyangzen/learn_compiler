# Research: sources/linux/arch/powerpc/sysdev/mmio_nvram.c

## Purpose
Implements a memory-mapped NVRAM backend and installs it into the PowerPC machine descriptor so generic NVRAM consumers can use firmware-described persistent storage.

## Important APIs/Data Structures
The public entry point is `mmio_nvram_init()`. Internal callbacks are `mmio_nvram_read()`, `mmio_nvram_write()`, `mmio_nvram_read_val()`, `mmio_nvram_write_val()`, and `mmio_nvram_get_size()`. Core state is the mapped base `mmio_nvram_start`, the discovered length `mmio_nvram_len`, and the global spinlock protecting access.

## Control Flow
`mmio_nvram_init()` looks up an `nvram` node by type or compatibility, translates its first address resource, validates base and size, ioremaps the region, and then publishes the read/write/value/size callbacks into `ppc_md`. The read/write callbacks bounds-check the request, take the spinlock with IRQ save, and perform MMIO copies or byte accesses before advancing the supplied file offset.

## Dependencies
Depends on OF node/resource helpers, MMIO accessors, the PowerPC machine descriptor `ppc_md`, and the generic NVRAM callback contract from `asm/nvram.h`.

## Integration Points
Once initialized, the file becomes the machine-wide NVRAM provider for callers that go through `ppc_md.nvram_*`. It therefore sits between firmware-described hardware and generic persistence users.

## Risks
The backend assumes a single global NVRAM region and never unregisters or unmaps it. All access is serialized through one spinlock, which is simple but coarse. If DT resources are wrong, callers can still compile cleanly and only fail at boot.

## Test/Build Signals
The file has no tests. Runtime signals are the boot log message showing a mapped NVRAM window and successful callback installation into `ppc_md`.
