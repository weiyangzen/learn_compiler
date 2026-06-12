# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pexp-defs.h

## Purpose
This header is a macro-only register map for the older PCIe expansion front ends, split into `NPEI` and `SLI` register families. It exposes the raw CSR addresses needed to control DMA, MSI, packet I/O, windowing, counters, debug state, and interrupt routing for these packet/PCIe bridge blocks.

## Important APIs/data structures
- `CVMX_PEXP_NPEI_*` macros cover the NPEI side: BAR tables, control/status, DMA channels, interrupts, MSI receive/enable state, packet input/output FIFOs, packet counters, state snapshots, and window controls.
- `CVMX_PEXP_SLI_*` macros cover the SLI side with an almost parallel register taxonomy: control/status, DMA timing/counts, MSI, packet ingress/egress queues, per-port PKIND mapping, bridge control, and state dumps.
- There are no unions or functions in this file; the interface is entirely address constants/macros.

## Control flow
The file provides no local control flow. In consuming code, the usual flow is:
1. Choose the bridge family (`NPEI` or `SLI`) for the target chip.
2. Program window and control registers.
3. Set up DMA and packet queue base addresses and FIFO sizes.
4. Enable interrupt and MSI routing.
5. Poll counters, state, and debug registers while moving PCIe traffic or packets through the bridge.

## Dependencies
- Depends on `CVMX_ADD_IO_SEG` and the surrounding Octeon CSR access conventions.
- Uses indexed address-generation formulas heavily; callers must supply valid queue/channel/port offsets.
- Since there are no typed unions here, interpretation of register fields happens elsewhere or in external documentation.

## Integration points
- Used by legacy Octeon PCIe/packet bridge code that predates the cleaner PEM/PESC typed register layers.
- Integrates with DMA engines, MSI handling, packet input/output setup, and bridge window management.
- The packet-related register sets connect conceptually to PIP/PKO style pipelines, but at the older NPEI/SLI bridge boundary rather than the core PIP/PKO blocks.

## Risks
- The interface is raw and untyped, so consumers must manually mask/shift fields; that raises the chance of bit-definition drift.
- `NPEI` and `SLI` names are similar but not interchangeable. Mixing address families would target the wrong hardware region.
- Many registers are indexed by channel or queue counts with hardware-specific limits; out-of-range offsets would compute invalid addresses.
- Because the file lacks field structs, maintainers need external references to know write semantics such as W1C versus plain RW.

## Test/build signals
- Build signal: this header is low-risk syntactically because it is macro-only.
- Runtime signal: DMA progress, MSI receipt, packet queue movement, and readable state counters are the meaningful validation signals.
- Maintenance signal: if a consumer needs lots of ad hoc masks around these addresses, that code path is likely relying on undocumented assumptions outside this header.
