# Research: sources/linux/arch/alpha/include/asm/core_cia.h

## Purpose
This header describes the CIA/PYXIS/ALCOR core-logic chipset family for EV5-based Alpha systems. It defines chipset register maps, machine-check data, and the chipset-specific memory-mapped I/O accessors used when Alpha is built for CIA-class hardware.

## Important APIs/data structures
- Large register/memory-map constant set covering IOC CSRs, diagnostic/performance/error registers, PCI windows, sparse/dense memory spaces, GRU/PYXIS interrupt registers, and DAC offset constants.
- `struct el_CIA_sysdata_mcheck`: CIA machine-check logout payload.
- Inline I/O accessors: `cia_ioread8/16/32/64`, `cia_iowrite8/16/32/64`, `cia_ioportmap`, `cia_ioremap`, `cia_is_ioaddr`, `cia_is_mmio`.
- BWX variants for newer byte/word extension capable hardware: `cia_bwx_*` accessors and mapping helpers.
- `io_trivial.h` instantiations selecting either sparse/dense or BWX-backed trivial I/O families.

## Control flow
The inline accessors dispatch by address range: if the address lies in dense memory they use dense conventions, otherwise they transform an I/O-space address into sparse-space format. Byte and word accesses compute sparse-space addresses with lane-selection offsets and use Alpha extract/insert helpers (`__kernel_extbl/extwl`, `__kernel_insbl/inswl`). Longword/quadword accesses go through dense or remapped linear locations. Mapping helpers simply bias addresses into chipset-specific virtual regions.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.
- Global constants like `IDENT_ADDR` and machine-vector selections from the broader Alpha I/O stack.

## Integration points
- Included by `asm/io.h` for `CONFIG_ALPHA_CIA` builds.
- Uses `alpha_mv.sys.cia.gru_int_req_bits` in generic-machine-vector configurations.
- Supplies machine-check structure definitions used by error-handling code.

## Risks
- Sparse-space access encoding is intricate and hardware-specific; small arithmetic mistakes would corrupt device transactions.
- Multiple hardware subfamilies are covered in one file, increasing conditional complexity and configuration risk.
- `cia_is_mmio`/BWX split means callers must use the right mapping family for the hardware.

## Test/build signals
- Build-time signal is successful inclusion through `asm/io.h` in CIA-targeted kernels.
- Runtime confidence depends on PCI/device I/O working correctly and machine-check handlers interpreting the logout frame accurately.
