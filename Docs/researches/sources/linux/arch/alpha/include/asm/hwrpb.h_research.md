# Research: sources/linux/arch/alpha/include/asm/hwrpb.h

## Purpose
`hwrpb.h` defines the Alpha Hardware Restart Parameter Block and closely related firmware data structures used throughout boot, platform discovery, and low-level runtime code.

## Important APIs/data structures
- `INIT_HWRPB`: architected firmware pointer at `0x10000000`.
- CPU/system type constants (`EV*`, `ST_*`).
- Core firmware structs: `pcb_struct`, `percpu_struct`, `procdesc_struct`, `vf_map_struct`, `crb_struct`, `memclust_struct`, `memdesc_struct`, `dsr_struct`, `hwrpb_struct`.
- Global `extern struct hwrpb_struct *hwrpb` under `__KERNEL__`.
- `hwrpb_update_checksum(struct hwrpb_struct *h)`: recomputes the checksum field by summing words up to `chksum`.

## Control flow
Most content is declarative firmware ABI. The only executable helper, `hwrpb_update_checksum()`, iterates over the HWRPB as `unsigned long` words from the start through the field preceding `chksum`, accumulates the sum, and stores it into `h->chksum`.

## Dependencies
- None beyond basic types and kernel users that interpret these firmware-defined layouts.

## Integration points
- Used directly by Alpha boot loaders, SRM callback initialization, memory discovery, GCT traversal, PAL setup, and platform-specific runtime code.
- The CRB, memory descriptor, and per-CPU sections tie firmware callback and topology information into the kernel.

## Risks
- These structures are firmware ABI and extremely layout-sensitive.
- Many other Alpha files assume specific field offsets and semantics, so incompatible changes here would cascade broadly.
- `hwrpb_update_checksum()` assumes the checksum algorithm/coverage specified by firmware documentation.

## Test/build signals
- Build signal is widespread successful compilation of Alpha boot and platform code.
- Runtime signals include valid firmware detection, correct memory/CPU discovery, and successful SRM callback use.
