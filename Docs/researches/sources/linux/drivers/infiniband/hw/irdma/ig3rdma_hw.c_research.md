# Research: sources/linux/drivers/infiniband/hw/irdma/ig3rdma_hw.c

## Purpose
`ig3rdma_hw.c` provides generation 3/4 hardware adaptation for IDPF-backed RDMA. Unlike older fixed-offset paths, it installs IRQ operations and capability/stat maps while using helper logic to resolve register addresses across an RDMA MMIO region and additional IO regions.

## Important APIs/Data Structures
- `ig3rdma_init_hw()` initializes generation 3 hardware attributes, feature flags, stats map, and IRQ ops.
- `ig3rdma_get_reg_addr()` resolves a hardware register offset to an MMIO address within `struct irdma_hw` regions.
- `ig3rdma_irq_ops` provides enable/disable callbacks; CEQ/AEQ configuration is not supplied here.
- `ig3rdma_hw_stat_map` maps common stat indexes through gen3-specific offsets.

## Control Flow
Interrupt enable/disable computes a dynamic-control register stride based on PF versus VF mode. PF uses a wider register stride, while VF decrements the vector index and uses contiguous dynamic-control registers. `ig3rdma_init_hw()` sets feature flags for 64-byte CQEs, CQE timestamping, SRQ, RTS AE, and CQ resize, then installs page-size, IRD/ORD, stat, SRQ, inline, and push-page limits.

Register lookup first checks the primary RDMA region and then scans configured IO regions. If no region contains the requested offset, it warns once and returns `NULL`.

## Dependencies
The file includes `osdep.h`, `type.h`, `protos.h`, and `ig3rdma_hw.h`. It depends on `struct irdma_hw` carrying `rdma_reg`, `io_regs`, and `num_io_regions`, which are configured in `ig3rdma_if.c`.

## Integration Points
`ig3rdma_if.c` configures the MMIO regions and virtchnl state before common control initialization. Shared code that needs register pointers can use `ig3rdma_get_reg_addr()` through declarations in `irdma.h`/`ig3rdma_hw.h`. `hw.c` consumes the installed IRQ ops, stats map, and hardware capabilities.

## Risks
Incorrect PF/VF stride or index handling can enable or disable the wrong interrupt. Register lookup returning `NULL` for a required offset will break later MMIO access. Capabilities differ materially from gen2, so shared paths must respect feature flags and limits rather than assuming older queue formats.

## Test/Build Signals
Build signals include missing `struct irdma_mmio_region` fields or feature constants. Runtime signals include successful IDPF core probe, valid register lookup for CQP/interrupt paths, PF/VF interrupt delivery, and expected gen3 feature exposure such as SRQ and 64-byte CQE support.
