# Research: sources/linux/arch/alpha/include/asm/core_titan.h

## Purpose
This header defines Titan/Privateer chipset register layouts, address windows, and linear I/O mapping hooks for EV6-based Alpha systems with Titan core logic and optional AGP support.

## Important APIs/data structures
- Register block structures: `titan_cchip`, `titan_dchip`, `titan_pachip_port`, `titan_pachip`.
- Global state declarations: `TITAN_agp`, `TITAN_bootcpu`.
- Bitfield unions: `TPAchipWSBA`, `TPAchipPCTL`, `TPAchipSERR`, `TPAchipPERR`, `TPAchipAGPERR`.
- Addressing constants for base, hose, I/O, memory, config, TIG space, and `TITAN_DAC_OFFSET`.
- Machine-check payloads: `struct el_TITAN_sysdata_mcheck`, `struct el_PRIVATEER_envdata_mcheck`.
- Mapping helpers: `titan_ioportmap`, `titan_ioremap`, `titan_iounmap`, `titan_is_ioaddr`, `titan_is_mmio`.
- `io_trivial.h` instantiation for linear accesses.

## Control flow
The header is mostly declarative. Runtime logic is limited to `titan_is_ioaddr()`, which checks whether an address lies in Titan-mapped space, while the rest of the access behavior is delegated to trivial linear load/store helpers and external mapping/classification implementations.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.
- External implementations of mapping and MMIO classification.

## Integration points
- Included by `asm/io.h` for `CONFIG_ALPHA_TITAN`.
- Supplies typed views for low-level Titan/AGP/error-management code.
- Connects platform error-handling code with system/environmental machine-check payload definitions.

## Risks
- Large bitfield unions mirror hardware register semantics exactly; any layout mismatch would break control/error decoding.
- Some constants are commented as needing confirmation, signaling historically uncertain hardware knowledge.

## Test/build signals
- Build signal is successful platform-code compilation against these register definitions.
- Runtime signals include correct PCI/AGP operation and usable Titan/Privateer machine-check diagnostics.
