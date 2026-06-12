# Research: sources/linux/arch/alpha/include/asm/core_tsunami.h

## Purpose
This header models the Tsunami/Typhoon core logic for 21264 systems. It provides register block layouts, Pchip control/error unions, hose address calculations, and linear I/O hooks.

## Important APIs/data structures
- Register structures: `tsunami_cchip`, `tsunami_dchip`, `tsunami_pchip` built from aligned `tsunami_64` CSR wrappers.
- Global pointers/macros: `TSUNAMI_cchip`, `TSUNAMI_dchip`, `TSUNAMI_pchip0`, `TSUNAMI_pchip1`, `TSUNAMI_bootcpu`.
- Control/error unions: `TPchipPERROR`, `TPchipWSBA`, `TPchipPCTL`, `TPchipPERRMASK`.
- Hose address macros and biases: `TSUNAMI_MEM`, `TSUNAMI_IO`, `TSUNAMI_CONF`, `TSUNAMI_IO_BIAS`, `TSUNAMI_MEM_BIAS`, `TSUNAMI_DAC_OFFSET`.
- Mapping/query helpers: `tsunami_ioportmap`, `tsunami_ioremap`, `tsunami_is_ioaddr`, `tsunami_is_mmio`.
- Empty placeholder `struct el_TSUNAMI_sysdata_mcheck`.

## Control flow
The runtime logic is minimal because Tsunami uses linear accesses. `tsunami_is_mmio()` classifies based on a high address bit in the hose layout, while trivial generated helpers handle actual read/write operations.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, and `asm/io_trivial.h`.

## Integration points
- Pulled in by `asm/io.h` for `CONFIG_ALPHA_TSUNAMI`.
- Supplies register definitions to low-level chipset and error-handling code.

## Risks
- The comment “21???” and empty machine-check struct indicate incomplete historical modeling in this header.
- Address classification depends on encoded hose bits, so external mapping code must stay aligned.

## Test/build signals
- Build signal is successful inclusion in Tsunami-targeted kernels.
- Runtime validation comes from functioning linear PCI I/O and correct chipset register use.
