# Research: sources/linux/arch/alpha/include/asm/core_irongate.h

## Purpose
This header models the AMD-751 Irongate core logic used on Nautilus-class Alpha systems. It defines CSR layouts, address-space constants, machine-check frame content, and the linear-I/O access strategy for Irongate builds.

## Important APIs/data structures
- `Irongate0` and `Irongate1`: typed views of the host bridge and AGP bridge PCI configuration registers.
- `IGCSR(dev, fun, reg)`, `IRONGATE0`, `IRONGATE1`: macros for config-space addressing.
- Address-space constants: `IRONGATE_MEM`, `IRONGATE_IACK_SC`, `IRONGATE_IO`, `IRONGATE_CONF`, `IRONGATE_BIAS`.
- `struct el_IRONGATE_sysdata_mcheck`: EV6-style machine-check logout payload.
- Mapping/query helpers: `irongate_ioportmap`, `irongate_ioremap`, `irongate_iounmap`, `irongate_is_ioaddr`, `irongate_is_mmio`.
- `io_trivial.h` instantiation with fully linear byte/word/long/quad accesses.

## Control flow
There is no complex runtime logic in the accessors: Irongate uses linear spaces, so `irongate_ioportmap()` and `irongate_ioremap()` bias addresses into chipset-specific regions, and `irongate_is_mmio()` classifies ranges by whether the address falls outside the pure I/O window but still inside mapped memory/config space. Actual load/store operations come from the generated trivial I/O helpers.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.
- External `IronECC` pointer and `irongate_ioremap/iounmap` implementations.

## Integration points
- Pulled in by `asm/io.h` under `CONFIG_ALPHA_IRONGATE`.
- Gives chipset support code typed access to config/AGP registers.
- Supplies machine-check frame structure definitions to error-handling code.

## Risks
- `irongate_is_mmio()` classifies config space as non-I/O as well; callers need to respect the chipset’s mapping rules.
- Register structs are layout-sensitive and must match hardware docs exactly.

## Test/build signals
- Successful build in Irongate/Nautilus configurations is the main compile-time signal.
- Runtime validation comes from PCI/AGP bridge behavior and correct machine-check decoding.
