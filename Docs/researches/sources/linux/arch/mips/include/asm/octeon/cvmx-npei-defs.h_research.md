# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-npei-defs.h

## Purpose
This header is a dense register map for the Octeon NPEI block, the newer host-interface complex that bridges packet input/output queues, DMA engines, windowed memory access, MSI handling, and PCIe-facing control/state. It does not implement behavior itself; instead it defines the CSR addresses and typed bitfield overlays that other low-level code uses to program and inspect NPEI hardware.

## Important APIs/data structures
- `#define CVMX_NPEI_*`: constant or indexed CSR address macros for major sub-blocks including BAR1 translation, DMA (`DMAX_*`, `DMA_*`), interrupts (`INT_*`), MSI (`MSI_*`), packet ingress/egress (`PKT_*`, `PKTX_*`), windowed access (`WIN_*`, `WINDOW_CTL`), and debug/state registers.
- `union cvmx_npei_bar1_indexx`: 32-bit BAR1 translation entry with `addr_v`, `end_swp`, `ca`, and `addr_idx` fields.
- `union cvmx_npei_ctl_status`: top-level mode/status register carrying `host_mode`, `pkt_bp`, arbitration enable, link reset, ring enable, config retry count, and tag counts per port.
- `union cvmx_npei_ctl_status2`: PCIe transaction tuning fields such as `mrrs`, `mps`, write fault flags, and per-channel BAR1 sizing/disable bits.
- `union cvmx_npei_dma_control` and the `cvmx_npei_dmax_*` unions: define DMA queue enablement, transfer sizing, notification, and next-address state.
- `union cvmx_npei_int_*` and `cvmx_npei_msi_*`: large interrupt/status/enable maps for core faults, MSI receive state, and write-1-to-clear/set enable banks.
- `union cvmx_npei_pkt*` and `cvmx_npei_pktx_*`: packet instruction and scatter-list ring programming structures for queue base addresses, FIFO sizing, doorbells, counters, watermarking, and reset/backpressure controls.

## Control flow
The header encodes a hardware programming model rather than C control flow. Typical use implied by the register groups is:
1. Program address translation and window access through `BAR1_INDEXX`, `MEM_ACCESS_*`, and `WIN_*`.
2. Bring the interface into the desired mode with `CTL_STATUS`, `CTL_STATUS2`, and per-port control registers.
3. Configure DMA queues via `DMAX_IBUFF_SADDR`, `DMAX_COUNTS`, `DMAX_NADDR`, and global `DMA_CONTROL`.
4. Configure packet instruction/scatter-list rings using `PKTX_*` and global packet control registers such as `PKT_INSTR_ENB`, `PKT_OUT_ENB`, `PKT_INPUT_CONTROL`, and `PKT_OUTPUT_WMARK`.
5. Enable and monitor interrupts/MSI through `INT_ENB*`, `INT_A_ENB*`, `MSI_ENB*`, and read back `INT_SUM*`, `INT_INFO`, `MSI_RCV*`, and state/debug CSRs for fault handling.

## Dependencies
- Relies on fixed-width integer types (`uint32_t`, `uint64_t`).
- Relies on `__BIG_ENDIAN_BITFIELD` to select correct field ordering.
- Assumes surrounding Octeon CSR access helpers exist elsewhere; this file only defines offsets and unions.
- The structure naming and register grouping align with Cavium/Octeon SDK CSR conventions used by other `cvmx-*` headers.

## Integration points
- Consumers typically combine these macros with CSR read/write helpers to drive PCIe/NPEI initialization and runtime interrupt service.
- The packet ring registers integrate with higher-level packet I/O code that prepares instruction queues and scatter lists.
- Window, BAR1, and memory-subindex entries integrate with host memory mapping or peer device access setup.
- Interrupt and MSI definitions integrate with platform interrupt dispatch and error recovery logic.
- Debug and BIST unions support diagnostics, bring-up, and failure triage.

## Risks
- This file is large and manually generated-looking; duplicated concepts across ports and banks increase the chance of using the wrong register family or wrong indexed macro.
- Bitfield layout is endian-sensitive, so incorrect `__BIG_ENDIAN_BITFIELD` configuration would silently corrupt programming.
- Several unions have model-specific variants (`cn52xxp1`, `cn56xxp1`, etc.), which implies that software must pick the correct interpretation for the running SoC revision.
- Names such as `*_STATE*`, `*_INFO`, and `*_SUM*` expose many fault bits but provide no semantic comments here, so misuse depends on external hardware knowledge.
- Packet and DMA ring base/size/doorbell registers are easy to mis-sequence; a wrong order can create hangs, malformed DMA, or lost interrupts.

## Test/build signals
- Build signal: the header is self-contained as a definition file and should compile anywhere the Octeon environment already provides integer types and endianness macros.
- Build signal: absence of inline functions means syntax regressions are mostly limited to macro expansion and union declarations.
- Test signal: useful runtime validation would read back `CTL_STATUS`, `INT_SUM*`, `DMA_CNTS`, `PKTX_CNTS`, and `BIST_STATUS*` after initialization to confirm the programmed mode and the absence of fault bits.
- Test signal: packet-path validation should exercise instruction-ring doorbells, scatter-list programming, and MSI/interrupt delivery because those are the main integration surfaces exposed here.
