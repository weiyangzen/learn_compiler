# Research: sources/linux/drivers/mtd/nand/raw/tegra_nand.c

## Purpose

`tegra_nand.c` implements the NVIDIA Tegra20 raw NAND controller. It combines a small `exec_op` path for command-style operations with DMA-based page/OOB transfers and controller-side RS or BCH ECC correction.

## Important APIs/Data Structures

- `struct tegra_nand_controller` stores the base NAND controller, device, registers, IRQ, clock, command and DMA completions, last-read-error state, current CS, and active chip pointer.
- `struct tegra_nand_chip` embeds a `nand_chip`, optional write-protect GPIO, cached ECC OOB region, base/ecc config registers, BCH config, and a single CS entry.
- OOB layout callbacks expose only ECC regions and no free OOB. RS and BCH compute bytes per step differently and reserve the first four spare bytes.
- `tegra_nand_op_parser` supports basic command/address/second-command/wait sequences plus up to 4-byte PIO data in/out operations.
- Page callbacks use `tegra_nand_page_xfer()` for raw, OOB, and hardware-ECC page transfers.

## Control Flow

Probe allocates the controller, initializes the NAND controller, maps registers, gets reset and clock, initializes the Tegra OPP table, enables runtime PM, resets hardware, programs hardware status defaults and interrupt masks, requests the IRQ, clears DMA-done state, then initializes exactly one NAND child.

Child initialization requires exactly one NAND child and one `reg` value, allocates `tegra_nand_chip`, gets optional WP GPIO, assigns the flash node, forces `NAND_NO_SUBPAGE_WRITE | NAND_USES_DMA`, scans one chip, caches the ECC OOB region, and registers the MTD device.

Generic `exec_op` operations run through the parser and `tegra_nand_cmd()`, which fills command/address registers, handles small PIO data through `RESP`, starts `COMMAND_GO`, and waits for command completion.

Page transfers map the main buffer to DMA area A and OOB/tag buffer to DMA area B, set command/address/registers, start DMA and command execution, wait for both completions, and unmap buffers. Hardware ECC wrappers enable the cached ECC config around page transfer. Reads inspect `DEC_STAT_BUF` when the IRQ reported correction/failure.

## Dependencies

- Raw NAND, MTD, OF, platform, reset, clock, GPIO descriptor, DMA mapping, IRQ completions, and runtime PM.
- Tegra core OPP helper `devm_tegra_core_dev_init_opp_table_common()`.
- OF compatible `nvidia,tegra20-nand`.
- NAND ECC requirement properties for selecting RS/BCH strength.

## Integration Points

- `attach_chip` forces on-host ECC, 512-byte steps, and no subpage writes. It chooses RS for pages below 2 KiB by default and BCH for larger pages.
- ECC strength selection accounts for boot-medium restrictions and `NAND_ECC_MAXIMIZE_STRENGTH`.
- `setup_interface` converts SDR timings to controller timing registers based on the NAND clock.
- Runtime PM only gates the clock; active power management is intentionally not implemented.

## Risks

- Only one NAND child and one CS are supported.
- OOB free space is not exposed, and the first four spare bytes are skipped for controller metadata.
- ECC stats are approximate for correctable errors because the hardware reports a maximum correction count and corrected sector bitmap, not exact per-sector counts.
- Erased-page handling for all failed sectors requires a second OOB read and checks each failed chunk manually.
- Timeouts abort both command and DMA state and dump registers; changes to IRQ or completion logic can leave hardware wedged.
- BCH is rejected for page sizes below 2 KiB.

## Test/Build Signals

- Build requires Tegra platform support, raw NAND/MTD, reset/clock/runtime PM, GPIO, and DMA mapping.
- Tests should cover command parser operations, raw page DMA, OOB-only transfer, RS and BCH ECC attach choices, boot-medium strength restrictions, erased-page correction fallback, timing setup, command/DMA timeout abort, and runtime suspend/resume clock gating.
- Runtime logs include register dumps on command/DMA timeout, FIFO underrun/overrun errors, unsupported ECC/page-size messages, and selected ECC algorithm/strength info.
