# Research: sources/linux/arch/alpha/include/asm/core_marvel.h

## Purpose
This header defines the EV7/Marvel IO7 register topology, IRQ encoding, hose/port addressing scheme, and the linear I/O hooks used on Marvel systems.

## Important APIs/data structures
- EV7 CSR wrappers: `ev7_csr`, `ev7_csrs`, plus CSR address macros like `EV7_CSR_PHYS/KERN`.
- IO7 register structures: `io7_ioport_csrs`, `io7_port7_csrs`.
- Encodings/unions: `union IO7_POx_WBASE` for DMA window configuration and `union IO7_IID` for interrupt identifiers.
- Runtime topology objects under `__KERNEL__`: `struct io7_port` and `struct io7`.
- Addressing macros: `IO7_HOSE`, `IO7_MEM_PHYS/KERN`, `IO7_IO_PHYS/KERN`, `IO7_CSR_*`, `IO7_DAC_OFFSET`, and `MARVEL_IACK_SC`.
- I/O hooks: `marvel_ioread8`, `marvel_iowrite8`, inline 16-bit helpers, `marvel_ioremap`, `marvel_iounmap`, `marvel_ioportmap`, `marvel_is_ioaddr`, `marvel_is_mmio`.

## Control flow
Most of the file is declarative. The executable pieces are simple linear-space helpers: 16-bit reads/writes use BWX load/store helpers, while mapping/classification functions derive hose-space semantics from high address bits. The generated `io_trivial.h` helpers provide the remaining trivial accessors based on these hooks.

## Dependencies
- `linux/types.h`, `linux/spinlock.h`, `asm/compiler.h`, and `asm/io_trivial.h`.
- External implementations for 8-bit I/O, mapping, and MMIO classification.

## Integration points
- Included by `asm/io.h` for `CONFIG_ALPHA_MARVEL`.
- Supports Marvel interrupt routing and hose management code through `struct io7` and IRQ-encoding macros.
- Exposes chipset register layouts needed by low-level platform code.

## Risks
- Marvel address encoding packs processing element, port, and region semantics into high bits; misuse can target the wrong IO7 block.
- Some accessors are external, so this header alone does not guarantee consistent behavior without matching implementation code.
- IRQ scaling is large (`MARVEL_NR_IRQS`), so array sizing and vector decoding must stay aligned.

## Test/build signals
- Compile-time signals include successful use of the large register structures and hose macros in Marvel platform code.
- Runtime signals include correct PCI/AGP hose I/O and IRQ routing on EV7/Marvel systems.
