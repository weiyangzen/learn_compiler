# Research: sources/linux/arch/alpha/include/asm/core_mcpcia.h

## Purpose
This header supports the MCPCIA chipset used by the Rawhide family. It defines register maps, address windows, machine-check structures, and sparse-space I/O helpers for Alpha kernels targeting MCPCIA hardware.

## Important APIs/data structures
- Extensive address/register macros for multiple hoses identified via `MCPCIA_MID` / `MCPCIA_HOSE2MID`.
- `struct el_MCPCIA_uncorrected_frame_mcheck`: combines generic and EV5 machine-check data.
- MMIO classifier `__mcpcia_is_mmio()` and `MCPCIA_FROB_MMIO` macro for HAE/sparse remapping behavior.
- Inline accessors `mcpcia_ioread8/16/32/64`, `mcpcia_iowrite8/16/32/64`, `mcpcia_ioportmap`, `mcpcia_ioremap`, `mcpcia_is_ioaddr`, `mcpcia_is_mmio`.
- `io_trivial.h` instantiation for generated wrappers.

## Control flow
Byte/word accesses split the incoming encoded address into an offset and hose selector, optionally rewrite dense-MMIO addresses into sparse form with `MCPCIA_FROB_MMIO`, and then use sparse-space lane extraction/insertion. Long/quad accesses special-case non-MMIO addresses by converting them into sparse longword form. Mapping helpers apply canonical bus-0 biases into the Alpha virtual regions.

## Dependencies
- `linux/types.h`, `asm/compiler.h`, `asm/mce.h`, `asm/io_trivial.h`, and the common Alpha I/O layer.
- Optional HAE handling through `set_hae()` when not using one-window mode.

## Integration points
- Included by `asm/io.h` under `CONFIG_ALPHA_MCPCIA`.
- Supplies error-frame data for machine-check handlers and hose/window constants for PCI support.

## Risks
- The address rewriting path differs depending on `MCPCIA_ONE_HAE_WINDOW`; bugs can be build-configuration specific.
- Sparse-space conversions for sub-32-bit access are subtle and hardware-dependent.
- The “hack” comments around bus-0 assumptions indicate some mappings are intentionally simplified.

## Test/build signals
- Build signal is successful integration into MCPCIA-targeted Alpha kernels.
- Runtime signals include working Rawhide PCI I/O and correct MCPCIA machine-check interpretation.
