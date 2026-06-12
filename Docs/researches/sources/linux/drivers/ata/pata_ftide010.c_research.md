# Research: sources/linux/drivers/ata/pata_ftide010.c

## Purpose
`pata_ftide010.c` drives the Faraday FTIDE010 IDE core and also contains Gemini-specific glue for systems where the controller is muxed into one or two SATA bridge channels. It programs PIO/MWDMA/UDMA timing registers directly and reissues DMA timing when master/slave switching requires shared-clock reconfiguration.

## Important APIs and data structures
- `struct ftide010` stores the device, remapped register base, optional peripheral clock, host pointer, cable types, and Gemini SATA-bridge topology flags.
- The static timing tables (`pio_*`, `mwdma_*`, `udma_*`) are the core data used by `ftide010_set_piomode()` and `ftide010_set_dmamode()`.
- `ftide010_qc_issue()` detects device changes and reloads DMA timing if the active master/slave changes on a DMA-capable command.
- `pata_ftide010_gemini_init()` inspects Gemini mux mode, marks SATA-capable ports, starts/stops external bridges, and assigns cable semantics.
- `pata_ftide010_probe()` sets up clocks, optional Gemini behavior, ATA I/O windows, and host activation.

## Control flow
1. Probe allocates `struct ftide010`, acquires the IRQ and MMIO resource, and optionally enables the peripheral clock.
2. If the device tree says this is a Gemini PATA instance, `pata_ftide010_gemini_init()` mutates the shared port ops with bridge start/stop and cable-detect hooks and computes mux-dependent cable/bridge topology.
3. The host is allocated with one port, ATA/BMDMA addresses are filled from the FTIDE010 register layout, and `ata_host_activate()` installs generic BMDMA interrupt handling.
4. PIO and DMA mode setup write directly to FTIDE010 timing and clock-mode registers.
5. DMA command issue may first rerun `ftide010_set_dmamode()` if switching between master and slave requires different shared timing state.

## Dependencies
The driver depends on libata BMDMA support, platform clocks, device tree matching, and optionally the Gemini SATA bridge helper APIs from `sata_gemini.h`.

## Integration points
This file integrates both as a plain FTIDE010 PATA controller and as a Gemini mux front end that can expose SATA links behind the PATA programming model. It also adjusts cable semantics and DMA capability for specific boards such as the `itian,sq201`.

## Risks
The biggest risk is that Gemini-specific initialization mutates the global `pata_ftide010_port_ops`, so behavior is effectively shared across instances within the module. Shared master/slave timing in `CLK_MOD` and `MWDMA_TIMING` makes device-switch reprogramming mandatory. Board-specific mux and DMA quirks also mean device tree accuracy matters.

## Test/build signals
Build signals include OF matching, optional clock enable/disable, Gemini bridge logs, and standard platform remove. There are no self-tests. Validation should cover plain FTIDE010 systems, Gemini mux permutations, and DMA timing correctness when alternating between master and slave devices.
