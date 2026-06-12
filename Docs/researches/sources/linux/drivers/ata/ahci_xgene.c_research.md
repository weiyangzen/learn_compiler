# Research: sources/linux/drivers/ata/ahci_xgene.c

## Purpose
`ahci_xgene.c` is the AppliedMicro X-Gene AHCI platform driver. It extends generic AHCI with several hardware-erratum workarounds: custom PHY/core CSR initialization, special IDENTIFY/softreset/PMP handling, link-reset retry logic, broken edge-trigger interrupt handling on v2 hardware, and a mux-selection path for shared SATA/ENET hardware.

## Important APIs/Data Structures
- `enum xgene_ahci_version`: distinguishes v1 and v2 controller behavior.
- `struct xgene_ahci_context`: stores the generic host pointer, core/diag/AXI/mux CSR mappings, last issued command per channel, last device class per channel, and device pointer.
- Init helpers: `xgene_ahci_init_memram()`, `xgene_ahci_set_phy_cfg()`, `xgene_ahci_hw_init()`, `xgene_ahci_mux_select()`.
- Data-path/reset quirks: `xgene_ahci_qc_issue()`, `xgene_ahci_read_id()`, `xgene_ahci_softreset()`, `xgene_ahci_pmp_softreset()`, `xgene_ahci_hardreset()`.
- Interrupt path: `xgene_ahci_handle_broken_edge_irq()` and `xgene_ahci_irq_intr()`.

## Control Flow
Probe gets generic AHCI resources, allocates `xgene_ahci_context`, maps the extra CSR regions, optionally maps a mux CSR region, resolves controller version from OF or ACPI, selects the SATA side of the mux, and checks whether the controller RAM was already initialized. If not, it toggles clocks for an erratum-required full transition, enables resources, and runs `xgene_ahci_hw_init()` to release diagnostic RAM shutdown, configure PHY/port registers for both channels, clear masks, and enable coherency.

After that, probe applies version-specific behavior. V1 forces `AHCI_HFLAG_NO_NCQ`. V2 enables FBS and replaces the IRQ handler with the custom broken-edge workaround. It then activates the host with the version-specific port-info table.

At runtime the main complexity is around errata. `xgene_ahci_qc_issue()` restarts the engine after certain commands. Softreset and PMP softreset explicitly program `PxFBS.DEV`. Hardreset saves and restores several port CSR values because controller hardreset clears them. The v2 IRQ path clears `HOST_IRQ_STAT` first, then scans per-port `PORT_IRQ_STAT` if the edge latch may have missed a port event.

## Dependencies
- Generic AHCI platform helpers and common AHCI definitions.
- Linux OF and ACPI matching.
- Generic PHY references are included through `ahci_platform_get_resources()` but the file mainly programs controller-local PHY registers directly.

## Integration Points
- `hpriv->plat_data` carries the X-Gene context and is consumed by most erratum handlers.
- `hpriv->irq_handler` is overridden on v2, while v1 keeps the generic path.
- Uses two different `ata_port_info` tables and op sets to separate v1 and v2 behavior.

## Risks
- The file is highly errata-driven; several flows intentionally violate the simpler generic AHCI assumptions.
- Saved command/class state in `xgene_ahci_context` influences later reset and PMP behavior, so stale state could create nonlocal bugs.
- Version detection under ACPI contains fallback heuristics; wrong versioning changes both interrupt behavior and FBS/NCQ policy.
- The “skip clock and PHY initialization” fast path depends on diagnostic RAM state reflecting a fully initialized controller from earlier firmware or boot stages.

## Test/Build Signals
- Registration signals are `module_platform_driver(xgene_ahci_driver)`, OF matches, and ACPI matches.
- The file explicitly states that PM support is not currently available.
- Runtime validation includes successful mux selection, correct RAM release, stable IDENTIFY and softreset behavior around PMP errata, and reliable interrupt delivery on v2 hardware with the custom IRQ handler.
