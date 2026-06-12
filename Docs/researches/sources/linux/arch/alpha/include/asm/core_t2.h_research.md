# Research: sources/linux/arch/alpha/include/asm/core_t2.h

## Purpose
This header supports the T2 core logic used on SABLE-family systems. It combines large CSR/error-frame structure definitions with one of the most specialized Alpha I/O implementations because T2 relies heavily on sparse-space encodings and HAE management.

## Important APIs/data structures
- Address-space/CSR macros for T2 config, I/O, sparse/dense memory, HAE, translation windows, and CPU/memory module bases.
- Rich machine-check/error structures: `sable_cpu_csr`, `el_t2_*` frame headers, processor/system/memory/T2/logout/corrected frame payloads.
- Port-I/O helpers: `t2_inb/inw/inl/inq`, `t2_outb/outw/outl/outq`.
- MMIO helpers: `t2_readb/readw/readl/readq`, `t2_writeb/writew/writel/writeq`, `t2_ioportmap`, `t2_ioremap`, `t2_is_ioaddr`, `t2_is_mmio`.
- `IOPORT` macro family synthesizing `t2_ioread*`/`t2_iowrite*` by dispatching between port-I/O and MMIO.

## Control flow
Port I/O always uses sparse-space encodings plus `mb()` after writes. MMIO helpers subtract `T2_DENSE_MEM`, optionally adjust HAE depending on `T2_ONE_HAE_WINDOW`, and then perform sparse-space accesses even for 32-bit/64-bit cases because dense coverage is incomplete on T2. `t2_readq`/`t2_writeq` explicitly split a quadword into two sparse 32-bit transactions. The generated `t2_ioread*` wrappers branch at runtime on `t2_is_mmio()`.

## Dependencies
- `linux/types.h`, `linux/spinlock.h`, `asm/compiler.h`, `asm/io_trivial.h`, and the shared Alpha `set_hae()` infrastructure.

## Integration points
- Included by `asm/io.h` for `CONFIG_ALPHA_T2`.
- Supplies extensive logout-frame structure definitions for T2/SABLE machine-check handling.
- Uses `alpha_mv.sys.t2.gamma_bias` conventions conceptually through shared T2/Gamma addressing.

## Risks
- This is one of the most fragile Alpha I/O headers: sparse encoding, optional HAE updates, and split quadword handling all increase bug surface.
- Build-time `T2_ONE_HAE_WINDOW` alters semantics significantly.
- The comment explicitly notes that even 32-bit access cannot safely use dense space, making incorrect shortcutting dangerous.

## Test/build signals
- Build signal is successful T2-targeted kernel compilation.
- Runtime confidence depends on working SABLE device I/O and correct machine-check frame parsing on real hardware or faithful emulation.
