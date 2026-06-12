# Research: sources/linux/drivers/mtd/nand/raw/gpmi-nand/gpmi-nand.c

## Purpose
This is the i.MX GPMI NAND controller driver. It manages GPMI/BCH registers, DMA command chains, NAND timing setup, BCH geometry selection, hardware ECC read/write paths, raw page/OOB translation, bad-block marker swapping or transcription, boot-ROM compatibility, runtime PM, and MTD registration.

## Important APIs/Data Structures
- `struct gpmi_nand_data`: central driver state from `gpmi-nand.h`, including devdata, resources, BCH geometry, timings, NAND controller/chip, DMA transfers, buffers, and completions.
- `gpmi_devdata_*`: per-SoC capability tables for clock names, BCH strength, timing delay limits, and EDO support.
- Geometry functions: `common_nfc_set_geometry()`, `legacy_set_geometry()`, `set_geometry_by_ecc_info()`, `set_geometry_for_large_oob()`, and `bch_set_geometry()`.
- Timing functions: `gpmi_nfc_compute_timings()`, `gpmi_nfc_apply_timings()`, and `gpmi_setup_interface()`.
- ECC/page hooks: `gpmi_ecc_read_page()`, `gpmi_ecc_write_page()`, raw page/OOB helpers, subpage read helper, `gpmi_count_bitflips()`, and `block_mark_swapping()`.
- DMA chain builders: `gpmi_chain_command()`, `gpmi_chain_wait_ready()`, `gpmi_chain_data_read()`, `gpmi_chain_data_write()`, and `gpmi_nfc_exec_op()`.

## Control Flow
Probe allocates `gpmi_nand_data`, selects SoC devdata from OF match data, maps GPMI/BCH registers, requests the BCH IRQ, acquires the DMA channel and clocks, enables runtime PM, initializes GPMI hardware, then calls `gpmi_nand_init()`. Initialization sets the flash node, bad-block marker policy, temporary DMA buffers, controller ops, runs `nand_scan()`, performs boot-ROM compatibility setup, manually creates the BBT, and registers the MTD device. Attach computes final BCH geometry, reallocates DMA buffers, installs ECC callbacks, sets OOB layout, and enables subpage reads where valid. Runtime `exec_op` translates NAND operations into MXS DMA PIO/data descriptors, applies pending timings, optionally programs BCH layout registers, waits for DMA and BCH completions, unmaps scatterlists, copies bounce-buffer data back, and releases runtime PM. Remove unregisters MTD, cleans NAND, frees DMA buffers/channels, and disables PM.

## Dependencies
- Raw NAND operation and ECC APIs, MTD registration/OOB layout APIs, DMA engine and MXS DMA PIO helpers, clocks, platform resources, IRQs, runtime/system PM, pinctrl PM, and OF matching.
- Local register headers `gpmi-regs.h` and `bch-regs.h`, plus shared declarations in `gpmi-nand.h`.

## Integration Points
- OF compatibles include `fsl,imx23-gpmi-nand`, `fsl,imx28-gpmi-nand`, `fsl,imx6q-gpmi-nand`, `fsl,imx6sx-gpmi-nand`, `fsl,imx7d-gpmi-nand`, and `fsl,imx8qxp-gpmi-nand`.
- Requires named resources `gpmi-nand`, `bch`, BCH IRQ `bch`, DMA channel `rx-tx`, and SoC-specific clock names.
- Integrates with NAND core through `attach_chip`, `setup_interface`, and `exec_op`, and skips automatic BBT scan so it can run boot-specific setup before `nand_create_bbt()`.
- Cooperates with boot ROM expectations through MX23 bad-block-mark transcription and block-mark swapping on other variants.

## Risks
- DMA descriptor chaining supports only one data instruction per operation and caps internal transfer records at `GPMI_MAX_TRANSFERS`.
- BCH geometry is complex and depends on OOB size, ECC requirements, SoC limits, and `fsl,use-minimum-ecc` / `fsl,no-blockmark-swap` properties; wrong geometry can make data unreadable across boot stages.
- Raw page/OOB helpers must bit-pack and unpack interleaved ECC data correctly, including non-byte-aligned parity.
- MX23 transcription erases and rewrites the boot search area when no stamp is found, making that path high-risk.
- Runtime PM, clocks, DMA completion, and BCH IRQ completion are tightly coupled; timeouts dump controller state but leave operation recovery to higher layers.

## Test/Build Signals
- Build should cover the local register headers, SoC devdata tables, MXS DMA helper availability, and PM macro use.
- Probe logs should show successful resource acquisition and `driver registered`.
- Hardware tests should cover all supported compatibles, timing negotiation, BCH ECC correction and erased-page handling, raw and ECC page/OOB I/O, bad-block marking, MX23 transcription, subpage read on MX6-class controllers, suspend/resume, runtime PM, and DMA/BCH timeout handling.
