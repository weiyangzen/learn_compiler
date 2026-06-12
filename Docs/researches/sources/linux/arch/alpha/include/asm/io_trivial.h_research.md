# Research: sources/linux/arch/alpha/include/asm/io_trivial.h

## Purpose
This header is a reusable template for generating simple Alpha I/O accessor implementations when a chipset can treat some or all port/MMIO operations as direct linear loads and stores.

## Important APIs/data structures
- Template functions generated under `__IO_PREFIX` for `ioread8/16/32/64`, `iowrite8/16/32/64`, `readb/readw/readl/readq`, `writeb/writew/writel/writeq`, and optional `iounmap`.
- Configuration macros: `*_trivial_io_bw`, `*_trivial_io_lq`, `*_trivial_rw_bw`, `*_trivial_rw_lq`, `*_trivial_iounmap`.
- Uses Alpha BWX helpers `__kernel_ldbu`, `__kernel_ldwu`, `__kernel_stb`, `__kernel_stw` for byte/word access.

## Control flow
The file is purely macro-driven. Depending on the configuration values supplied by the including chipset header, it emits some subset of the accessors. For `trivial_rw_bw == 2`, read/write helpers are expressed in terms of the `ioread/iowrite` family rather than direct BWX loads/stores. Optional `iounmap` generation is a no-op.

## Dependencies
- Must be included from a chipset or generic wrapper that defines `__IO_PREFIX` and the trivial capability macros.
- Requires basic Alpha load/store helper intrinsics.

## Integration points
- Instantiated repeatedly by chipset headers and by the generic machine-vector path in `asm/io.h`.
- Keeps per-chipset headers small by factoring the repetitive direct-access cases out of them.

## Risks
- Because it is a multi-include template, incorrect macro setup by the includer can silently generate the wrong accessor family.
- The distinction between direct `read/write` and `ioread/iowrite` generation paths matters for ordering and address interpretation.

## Test/build signals
- Build signal is successful template expansion in the various chipset headers.
- Runtime validation is inherited from whichever chipset/backend instantiated the generated accessors.
