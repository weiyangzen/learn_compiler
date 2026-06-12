# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pci-defs.h

## Purpose
This header maps the legacy Octeon PCI core’s CSRs and configuration-space shadows. It covers standard PCI config registers, BAR/window translation, DMA counters, packet-credit accounting, interrupt masks/status, and several auxiliary control/status registers for the non-PCIe host interface.

## Important APIs/data structures
- `#define CVMX_PCI_*`: register offsets for config words (`CFG00`-`CFG63` sparse set), BAR1 index entries, DMA counters/timers, packet counters/credits, interrupt control, MSI receive, read-command tuning, and windowed read/write CSRs.
- `union cvmx_pci_cfg00`-`union cvmx_pci_cfg63`: typed overlays for conventional PCI configuration space. Examples:
  - `cfg00`: vendor/device ID.
  - `cfg01`: command/status bits such as `me`, `msae`, `isae`, `see`, parity and target-abort reporting.
  - `cfg04`-`cfg09`: BAR programming fields.
  - `cfg16`: cardbus/CIS and latency related information.
  - `cfg18`-`cfg22`: capability and subsystem/expansion ROM metadata.
- `union cvmx_pci_bar1_indexx`: BAR1 translation entry with valid/swap/cacheable/address-index control.
- `union cvmx_pci_ctl_status_2`: secondary control/status fields for PCI transaction tuning and fault visibility.
- `union cvmx_pci_int_enb`, `cvmx_pci_int_sum`, `cvmx_pci_int_enb2`, `cvmx_pci_int_sum2`: large interrupt maps for PCI, DMA, packet, parity, and timeout events.
- `union cvmx_pci_dbellx`, `cvmx_pci_dma_cntx`, `cvmx_pci_dma_timex`, `cvmx_pci_instr_countx`, `cvmx_pci_pkt_creditsx`, and `cvmx_pci_pkts_sentx`: per-queue/per-channel accounting structures.

## Control flow
The file implies a conventional hardware bring-up path:
1. Discover or program basic PCI identity and capabilities through the `CFGxx` register family.
2. Establish address translation and indirect memory access using BARs, `BAR1_INDEXX`, and the `WIN_WR_*` / `WIN_RD_*` registers.
3. Configure queueing and DMA throttles through `DBELL_X`, `DMA_CNTX`, `DMA_TIMEX`, instruction counters, and packet-credit CSRs.
4. Enable interrupts via `INT_ENB`/`INT_ENB2`, then monitor `INT_SUM`/`INT_SUM2` and MSI receive state.
5. Tune read commands, timeout behavior, and transaction sideband registers such as `SCM_REG`, `TSR_REG`, and `CNT_REG`.

## Dependencies
- Uses `uint32_t` and `uint64_t`.
- Depends on `__BIG_ENDIAN_BITFIELD` for correct field layout.
- References `CVMX_ADD_IO_SEG` only once for `CVMX_PCI_READ_TIMEOUT`, implying surrounding code maps these offsets into the proper PCI CSR base elsewhere.
- Assumes external CSR accessors and platform code know which base address to apply to these offsets.

## Integration points
- Legacy PCI host or endpoint setup code consumes the `CFGxx` unions to mirror standard PCI configuration transactions.
- DMA and packet queue drivers use the per-channel counters, doorbells, and credit registers.
- Interrupt handlers integrate through the enable/status unions and MSI receive register.
- Diagnostic or low-level memory access code integrates through the indirect window read/write registers and BIST/status unions.

## Risks
- The header mirrors raw PCI config space in bitfields, so callers must respect PCI semantics when writing fields; blind write-modify-write could flip status bits with side effects.
- Interrupt state is split across two banks, increasing the chance of incomplete masking or incomplete error collection.
- Indexed register families use different element sizes, so generic helper code can easily compute the wrong offset.
- Several registers have sparse numbering (`CFG14` absent, jumps to `CFG56+`), which reflects hardware layout rather than contiguous structures and can trip assumptions.
- The mix of pure offsets and one mapped `CVMX_ADD_IO_SEG` constant indicates consumers must be careful about address-space context.

## Test/build signals
- Build signal: the header should compile in any Octeon PCI build with standard integer types and endian macros.
- Test signal: configuration-space readback of `CFG00`/`CFG01`/BAR registers provides immediate validation that field layouts match hardware expectations.
- Test signal: interrupt-path testing should verify both `INT_SUM` banks and MSI receive behavior.
- Test signal: indirect window access and BAR1 mapping are high-value runtime checks because they exercise the central translation mechanism described here.
